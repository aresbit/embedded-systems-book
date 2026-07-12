# 第32章: CAN协议深度解析

## 32.1 CAN帧格式与仲裁机制

控制器局域网（CAN）协议定义了标准化的帧格式和独特的仲裁机制，这是CAN总线能够在分布式嵌入式系统中获得广泛应用的基石。

### CAN帧格式

CAN协议定义了四种帧类型：

1. **数据帧（Data Frame）**：用于在节点之间传输数据。
2. **远程帧（Remote Frame）**：用于请求发送具有相同标识符的数据帧。
3. **错误帧（Error Frame）**：在检测到总线错误时发送。
4. **过载帧（Overload Frame）**：用于在帧之间提供额外的延迟。

**标准格式数据帧（CAN 2.0A）**包含以下字段：

| 字段 | 长度（位） | 描述 |
|------|-----------|------|
| SOF (Start of Frame) | 1 | 帧起始，显性位 |
| Identifier | 11 | 标识符，决定优先级 |
| RTR (Remote Transmission Request) | 1 | 远程帧请求位 |
| IDE (Identifier Extension) | 1 | 标识符扩展位 |
| r0 (Reserved) | 1 | 保留位 |
| DLC (Data Length Code) | 4 | 数据长度（0-8字节） |
| Data Field | 0-64 | 数据字段 |
| CRC | 15 | 循环冗余校验 |
| CRC Delimiter | 1 | CRC定界符（隐性位） |
| ACK Slot | 1 | 确认槽 |
| ACK Delimiter | 1 | 确认定界符（隐性位） |
| EOF (End of Frame) | 7 | 帧结束（7个隐性位） |

**扩展格式数据帧（CAN 2.0B）** 使用29位标识符，在11位基本标识符后通过设置IDE位为隐性，后跟18位扩展标识符。

### 仲裁机制

CAN使用CSMA/CA（载波侦听多路访问/冲突避免）机制，通过逐位仲裁解决总线访问冲突。仲裁过程基于以下原理：

1. 总线使用"线与"（Wired-AND）逻辑：显性位（逻辑0）覆盖隐性位（逻辑1）。
2. 每个节点在发送时同时监测总线状态。
3. 如果节点发送隐性位但监测到显性位，说明有更高优先级的节点在发送，该节点立即退出仲裁，转为接收模式。
4. 仲裁在标识符字段期间完成，不会丢失已发送的数据。

仲裁的数学特性：

- 标识符越小，优先级越高（因为前导零更多）
- 仲裁过程在最坏情况下需要$$T_{arbitration} = 12 \times T_{bit}$$（标准格式）或$$32 \times T_{bit}$$（扩展格式）
- 如果两个节点发送完全相同的标识符，仲裁在数据字段继续，但这种情况不会发生（因为标识符分配通常保证唯一性）

```c
/*
 * can_driver.c
 * CAN控制器驱动 - 消息过滤与帧收发
 * 支持标准帧和扩展帧
 */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* ================================================================
 * CAN硬件寄存器定义 (典型CAN控制器，如SJA1000或MCP2515)
 * ================================================================ */

/* 控制寄存器 */
#define CAN_REG_CONTROL      0x00
#define CAN_REG_STATUS       0x01
#define CAN_REG_INT_FLAGS    0x02
#define CAN_REG_INT_ENABLE   0x03

/* 位时序寄存器 */
#define CAN_REG_BTR0         0x04  /* 总线时序寄存器0 */
#define CAN_REG_BTR1         0x05  /* 总线时序寄存器1 */

/* 接收/发送缓冲 */
#define CAN_REG_TX_BUF       0x10  /* 发送缓冲区起始 */
#define CAN_REG_RX_BUF       0x20  /* 接收缓冲区起始 */

/* 接收过滤器 */
#define CAN_REG_ACR0         0x06  /* 验收代码寄存器0 */
#define CAN_REG_ACR1         0x07
#define CAN_REG_ACR2         0x08
#define CAN_REG_ACR3         0x09
#define CAN_REG_AMR0         0x0A  /* 验收屏蔽寄存器0 */
#define CAN_REG_AMR1         0x0B
#define CAN_REG_AMR2         0x0C
#define CAN_REG_AMR3         0x0D

/* 控制寄存器位 */
#define CAN_CTRL_INIT        0x01  /* 初始化模式 */
#define CAN_CTRL_IE          0x02  /* 中断使能 */
#define CAN_CTRL_SRR         0x04  /* 自接收请求 */
#define CAN_CTRL_RST         0x80  /* 复位 */

/* 状态寄存器位 */
#define CAN_STATUS_RX_BUF    0x01  /* 接收缓冲区有数据 */
#define CAN_STATUS_TX_BUF    0x02  /* 发送缓冲区空闲 */
#define CAN_STATUS_TX_OK     0x04  /* 发送成功 */
#define CAN_STATUS_RX_OK     0x08  /* 接收成功 */
#define CAN_STATUS_BUS_OFF   0x10  /* 总线关闭 */
#define CAN_STATUS_ERR_PASS  0x20  /* 错误被动 */

/* CAN帧结构 */
typedef struct {
    uint32_t id;              /* 标识符 */
    uint8_t dlc;              /* 数据长度 */
    uint8_t data[8];          /* 数据 */
    bool is_extended;         /* 扩展帧标志 */
    bool is_remote;           /* 远程帧标志 */
    uint32_t timestamp;       /* 时间戳 */
} can_frame_t;

/* CAN驱动状态 */
typedef enum {
    CAN_STATE_UNINIT,         /* 未初始化 */
    CAN_STATE_INIT,           /* 初始化中 */
    CAN_STATE_ACTIVE,         /* 错误主动 */
    CAN_STATE_PASSIVE,        /* 错误被动 */
    CAN_STATE_BUS_OFF         /* 总线关闭 */
} can_state_t;

/* CAN错误计数器 */
typedef struct {
    uint8_t tx_error_count;   /* 发送错误计数 */
    uint8_t rx_error_count;   /* 接收错误计数 */
    uint32_t total_tx_errors;
    uint32_t total_rx_errors;
    uint32_t bus_off_count;   /* 总线关闭次数 */
} can_error_counters_t;

/* CAN消息过滤器 */
typedef struct {
    uint32_t code;            /* 验收代码 */
    uint32_t mask;            /* 验收屏蔽 */
    bool enabled;
} can_filter_t;

#define MAX_CAN_FILTERS 8

/* CAN驱动实例 */
typedef struct {
    can_state_t state;
    can_error_counters_t errors;
    can_filter_t filters[MAX_CAN_FILTERS];
    uint8_t filter_count;

    /* 接收FIFO */
    can_frame_t rx_fifo[16];
    volatile uint8_t rx_head;
    volatile uint8_t rx_tail;

    /* 发送FIFO */
    can_frame_t tx_fifo[16];
    volatile uint8_t tx_head;
    volatile uint8_t tx_tail;

    /* 位时序配置 */
    uint32_t baudrate;
    uint8_t sjw;    /* 同步跳转宽度 */
    uint8_t tseg1;  /* 时间段1 */
    uint8_t tseg2;  /* 时间段2 */
    uint8_t prescaler;

    /* 统计 */
    uint32_t frames_sent;
    uint32_t frames_received;
    uint32_t frames_lost;
} can_driver_t;

/* 前向声明 */
static void can_hw_write_reg(uint8_t reg, uint8_t value);
static uint8_t can_hw_read_reg(uint8_t reg);
static void can_hw_write_reg_buf(uint8_t start_reg, const uint8_t *data, uint8_t len);
static void can_hw_read_reg_buf(uint8_t start_reg, uint8_t *data, uint8_t len);

/* ================================================================
 * CAN驱动初始化
 * ================================================================ */

/* 计算位时序参数 */
static bool can_calculate_bit_timing(uint32_t baudrate, uint32_t clk_freq,
                                     uint8_t *sjw, uint8_t *tseg1,
                                     uint8_t *tseg2, uint8_t *prescaler) {
    /*
     * CAN位时间: $$T_{bit} = (1 + TSEG1 + TSEG2) \times Prescaler \times T_{clk}$$
     *
     * 其中:
     * - Synchronization Segment (SYNC_SEG): 固定1个时间量子(TQ)
     * - Time Segment 1 (TSEG1): 1-16 TQ (包含传播段和相位缓冲段1)
     * - Time Segment 2 (TSEG2): 1-8 TQ (相位缓冲段2)
     * - Synchronization Jump Width (SJW): 1-4 TQ
     *
     * 采样点 = (1 + TSEG1) / (1 + TSEG1 + TSEG2)
     * 推荐采样点: 75%-87.5%
     */

    uint32_t best_error = UINT32_MAX;
    uint8_t best_prescaler = 1;
    uint8_t best_tseg1 = 0;
    uint8_t best_tseg2 = 0;

    /* 遍历可能的预分频器和TSEG值 */
    for (uint8_t p = 1; p <= 64; p++) {
        uint32_t tq_freq = clk_freq / p;
        uint32_t total_tq = tq_freq / baudrate;

        if (total_tq < 4 || total_tq > 25) continue;  /* 总TQ范围 */

        for (uint8_t t1 = 2; t1 <= 16; t1++) {
            for (uint8_t t2 = 1; t2 <= 8; t2++) {
                if (1 + t1 + t2 != total_tq) continue;

                /* 检查采样点 */
                uint32_t sample_point = (1 + t1) * 1000 / total_tq;
                if (sample_point < 750 || sample_point > 875) continue;

                uint32_t actual_baud = tq_freq / total_tq;
                uint32_t error = (actual_baud > baudrate) ?
                    actual_baud - baudrate : baudrate - actual_baud;

                if (error < best_error) {
                    best_error = error;
                    best_prescaler = p;
                    best_tseg1 = t1;
                    best_tseg2 = t2;
                }
            }
        }
    }

    if (best_error == UINT32_MAX) {
        return false;  /* 无法找到合适的时序配置 */
    }

    *prescaler = best_prescaler;
    *tseg1 = best_tseg1;
    *tseg2 = best_tseg2;
    *sjw = (best_tseg2 < 4) ? best_tseg2 : 4;  /* SJW <= TSEG2 */

    return true;
}

/* 初始化CAN驱动 */
bool can_init(can_driver_t *can, uint32_t baudrate, uint32_t clk_freq) {
    memset(can, 0, sizeof(*can));

    /* 计算位时序 */
    if (!can_calculate_bit_timing(baudrate, clk_freq,
                                   &can->sjw, &can->tseg1,
                                   &can->tseg2, &can->prescaler)) {
        return false;
    }

    can->baudrate = baudrate;

    /* 进入初始化模式 */
    can_hw_write_reg(CAN_REG_CONTROL, CAN_CTRL_INIT);

    /* 等待进入初始化模式 */
    uint32_t timeout = 10000;
    while (!(can_hw_read_reg(CAN_REG_STATUS) & 0x01) && --timeout) {
        /* 等待 */
    }
    if (timeout == 0) return false;

    /* 配置位时序 */
    uint8_t btr0 = ((can->sjw - 1) << 6) | ((can->prescaler - 1) & 0x3F);
    uint8_t btr1 = ((can->tseg2 - 1) << 4) | ((can->tseg1 - 1) & 0x0F);
    can_hw_write_reg(CAN_REG_BTR0, btr0);
    can_hw_write_reg(CAN_REG_BTR1, btr1);

    /* 配置接收过滤器（默认接收所有消息） */
    can_hw_write_reg(CAN_REG_ACR0, 0x00);
    can_hw_write_reg(CAN_REG_ACR1, 0x00);
    can_hw_write_reg(CAN_REG_ACR2, 0x00);
    can_hw_write_reg(CAN_REG_ACR3, 0x00);
    can_hw_write_reg(CAN_REG_AMR0, 0xFF);  /* 屏蔽所有位 */
    can_hw_write_reg(CAN_REG_AMR1, 0xFF);
    can_hw_write_reg(CAN_REG_AMR2, 0xFF);
    can_hw_write_reg(CAN_REG_AMR3, 0xFF);

    /* 退出初始化模式，进入正常模式 */
    can_hw_write_reg(CAN_REG_CONTROL, CAN_CTRL_IE);

    /* 等待退出初始化 */
    timeout = 10000;
    while ((can_hw_read_reg(CAN_REG_STATUS) & 0x01) && --timeout) {
        /* 等待 */
    }
    if (timeout == 0) return false;

    can->state = CAN_STATE_ACTIVE;
    return true;
}

/* ================================================================
 * 消息过滤
 * ================================================================ */

/* 添加接收过滤器 */
bool can_add_filter(can_driver_t *can, uint32_t code, uint32_t mask,
                    bool is_extended) {
    if (can->filter_count >= MAX_CAN_FILTERS) {
        return false;
    }

    can_filter_t *filter = &can->filters[can->filter_count];
    filter->code = code;
    filter->mask = mask;
    filter->enabled = true;
    can->filter_count++;

    /* 更新硬件过滤器 */
    /* 对于标准帧，使用11位标识符映射到硬件寄存器 */
    if (!is_extended) {
        /* 标准帧: 11位标识符放在高11位 */
        can_hw_write_reg(CAN_REG_ACR0, (uint8_t)((code >> 3) & 0xFF));
        can_hw_write_reg(CAN_REG_ACR1, (uint8_t)((code << 5) & 0xE0));
        can_hw_write_reg(CAN_REG_AMR0, (uint8_t)((mask >> 3) & 0xFF));
        can_hw_write_reg(CAN_REG_AMR1, (uint8_t)((mask << 5) & 0xE0));
    } else {
        /* 扩展帧: 29位标识符 */
        can_hw_write_reg(CAN_REG_ACR0, (uint8_t)((code >> 21) & 0xFF));
        can_hw_write_reg(CAN_REG_ACR1, (uint8_t)((code >> 13) & 0xFF));
        can_hw_write_reg(CAN_REG_ACR2, (uint8_t)((code >> 5) & 0xFF));
        can_hw_write_reg(CAN_REG_ACR3, (uint8_t)((code << 3) & 0xF8));
        can_hw_write_reg(CAN_REG_AMR0, (uint8_t)((mask >> 21) & 0xFF));
        can_hw_write_reg(CAN_REG_AMR1, (uint8_t)((mask >> 13) & 0xFF));
        can_hw_write_reg(CAN_REG_AMR2, (uint8_t)((mask >> 5) & 0xFF));
        can_hw_write_reg(CAN_REG_AMR3, (uint8_t)((mask << 3) & 0xF8));
    }

    return true;
}

/* 软件消息过滤 */
bool can_filter_match(const can_filter_t *filters, uint8_t filter_count,
                      uint32_t id, bool is_extended) {
    for (uint8_t i = 0; i < filter_count; i++) {
        if (!filters[i].enabled) continue;

        /*
         * 过滤规则: 如果 (id & mask) == (code & mask), 则匹配
         * mask中为1的位表示"不关心"，为0的位表示"必须匹配"
         */
        uint32_t effective_mask = ~filters[i].mask;
        if ((id & effective_mask) == (filters[i].code & effective_mask)) {
            return true;
        }
    }
    return false;
}

/* ================================================================
 * 帧发送与接收
 * ================================================================ */

/* 发送CAN帧 */
bool can_send_frame(can_driver_t *can, const can_frame_t *frame) {
    if (can->state == CAN_STATE_BUS_OFF || can->state == CAN_STATE_UNINIT) {
        return false;
    }

    /* 检查发送缓冲区是否空闲 */
    if (!(can_hw_read_reg(CAN_REG_STATUS) & CAN_STATUS_TX_BUF)) {
        /* 加入FIFO */
        uint8_t next = (can->tx_tail + 1) % 16;
        if (next == can->tx_head) {
            can->frames_lost++;
            return false;  /* FIFO满 */
        }
        can->tx_fifo[can->tx_tail] = *frame;
        can->tx_tail = next;
        return true;
    }

    /* 写入发送缓冲区 */
    if (frame->is_extended) {
        /* 扩展帧 - 29位标识符 */
        uint8_t tx_buf[13];
        tx_buf[0] = (uint8_t)((frame->id >> 21) & 0xFF);
        tx_buf[1] = (uint8_t)((frame->id >> 13) & 0xFF);
        tx_buf[2] = (uint8_t)((frame->id >> 5) & 0xFF);
        tx_buf[3] = (uint8_t)((frame->id << 3) & 0xF8);
        tx_buf[3] |= 0x04;  /* 设置IDE位 (扩展帧) */
        if (frame->is_remote) {
            tx_buf[3] |= 0x02;  /* 设置RTR位 */
        }
        tx_buf[4] = frame->dlc & 0x0F;
        memcpy(&tx_buf[5], frame->data, frame->dlc);
        can_hw_write_reg_buf(CAN_REG_TX_BUF, tx_buf, 5 + frame->dlc);
    } else {
        /* 标准帧 - 11位标识符 */
        uint8_t tx_buf[10];
        tx_buf[0] = (uint8_t)((frame->id >> 3) & 0xFF);
        tx_buf[1] = (uint8_t)((frame->id << 5) & 0xE0);
        if (frame->is_remote) {
            tx_buf[1] |= 0x10;  /* 设置RTR位 */
        }
        tx_buf[2] = frame->dlc & 0x0F;
        memcpy(&tx_buf[3], frame->data, frame->dlc);
        can_hw_write_reg_buf(CAN_REG_TX_BUF, tx_buf, 3 + frame->dlc);
    }

    /* 发送命令 */
    can_hw_write_reg(CAN_REG_CONTROL,
                     can_hw_read_reg(CAN_REG_CONTROL) | 0x01);

    can->frames_sent++;
    return true;
}

/* 接收CAN帧 */
bool can_receive_frame(can_driver_t *can, can_frame_t *frame) {
    if (can->rx_head == can->rx_tail) {
        return false;  /* FIFO空 */
    }

    *frame = can->rx_fifo[can->rx_head];
    can->rx_head = (can->rx_head + 1) % 16;
    return true;
}

/* CAN接收中断服务例程 */
void can_rx_isr(can_driver_t *can) {
    uint8_t status = can_hw_read_reg(CAN_REG_STATUS);

    if (status & CAN_STATUS_RX_BUF) {
        can_frame_t frame;
        uint8_t rx_buf[13];

        /* 读取接收缓冲区 */
        can_hw_read_reg_buf(CAN_REG_RX_BUF, rx_buf, 13);

        /* 解析帧 */
        if (rx_buf[0] & 0x80) {
            /* 扩展帧 */
            frame.is_extended = true;
            frame.id = ((uint32_t)(rx_buf[0] & 0x1F) << 21) |
                       ((uint32_t)rx_buf[1] << 13) |
                       ((uint32_t)rx_buf[2] << 5) |
                       ((uint32_t)(rx_buf[3] & 0xF8) >> 3);
            frame.is_remote = (rx_buf[3] & 0x02) != 0;
            frame.dlc = rx_buf[4] & 0x0F;
            if (frame.dlc > 8) frame.dlc = 8;
            memcpy(frame.data, &rx_buf[5], frame.dlc);
        } else {
            /* 标准帧 */
            frame.is_extended = false;
            frame.id = ((uint16_t)rx_buf[0] << 3) |
                       ((uint16_t)(rx_buf[1] & 0xE0) >> 5);
            frame.is_remote = (rx_buf[1] & 0x10) != 0;
            frame.dlc = rx_buf[2] & 0x0F;
            if (frame.dlc > 8) frame.dlc = 8;
            memcpy(frame.data, &rx_buf[3], frame.dlc);
        }

        frame.timestamp = get_system_tick();

        /* 软件过滤 */
        if (can_filter_match(can->filters, can->filter_count,
                             frame.id, frame.is_extended)) {
            /* 放入接收FIFO */
            uint8_t next = (can->rx_tail + 1) % 16;
            if (next != can->rx_head) {
                can->rx_fifo[can->rx_tail] = frame;
                can->rx_tail = next;
                can->frames_received++;
            } else {
                can->frames_lost++;
            }
        }
    }

    /* 检查错误状态 */
    if (status & CAN_STATUS_BUS_OFF) {
        can->state = CAN_STATE_BUS_OFF;
        can->errors.bus_off_count++;
    } else if (status & CAN_STATUS_ERR_PASS) {
        can->state = CAN_STATE_PASSIVE;
    }

    /* 读取错误计数器 */
    can->errors.tx_error_count = can_hw_read_reg(0x0E);  /* TXERR */
    can->errors.rx_error_count = can_hw_read_reg(0x0F);  /* RXERR */
}

/* CAN发送中断服务例程 */
void can_tx_isr(can_driver_t *can) {
    /* 发送FIFO中还有待发送帧 */
    if (can->tx_head != can->tx_tail) {
        can_frame_t *frame = &can->tx_fifo[can->tx_head];
        can->tx_head = (can->tx_head + 1) % 16;

        if (can_send_frame(can, frame)) {
            /* 发送成功 */
        }
    }
}

/* 错误恢复：总线关闭恢复 */
void can_bus_off_recovery(can_driver_t *can) {
    if (can->state != CAN_STATE_BUS_OFF) {
        return;
    }

    /*
     * CAN规范要求: 总线关闭后，需要检测到128次11个连续隐性位才能恢复
     * 软件实现: 等待一段时间后尝试重新初始化
     */
    static uint32_t recovery_timer = 0;
    uint32_t now = get_system_tick();

    if (recovery_timer == 0) {
        recovery_timer = now;
        return;
    }

    if (now - recovery_timer > 1000) {  /* 等待1秒 */
        /* 重新初始化CAN控制器 */
        can_hw_write_reg(CAN_REG_CONTROL, CAN_CTRL_RST);
        recovery_timer = 0;
        can->state = CAN_STATE_ACTIVE;
        can->errors.tx_error_count = 0;
        can->errors.rx_error_count = 0;
    }
}

extern uint32_t get_system_tick(void);
```

## 32.2 CAN错误检测机制

CAN协议以其强大的错误检测能力著称。协议定义了五种错误检测机制，相互配合以确保极高的数据完整性。

### 五种错误检测机制

**1. CRC校验（CRC Error）**

CAN使用15位CRC多项式进行错误检测：

$$G(x) = x^{15} + x^{14} + x^{10} + x^{8} + x^{7} + x^{4} + x^{3} + 1$$

CRC校验覆盖从SOF到数据字段的所有内容。汉明距离为6，可以检测最多5个随机位错误，以及所有奇数个错误。残留错误概率约为$$4.7 \times 10^{-11}$$。

**2. 确认错误（ACK Error）**

发送节点在ACK槽期间发送隐性位，并期望至少有一个接收节点发送显性位来确认成功接收。如果没有检测到显性位，则产生ACK错误。这确保了至少有一个节点正确接收了帧。

**3. 位监测错误（Bit Monitoring Error）**

每个发送节点在发送的同时监测总线状态。如果发送显性位但监测到隐性位，或者发送隐性位但监测到显性位（在仲裁字段和ACK槽之外），则产生位监测错误。这提供了逐位的错误检测。

**4. 填充错误（Stuff Error）**

CAN使用位填充（Bit Stuffing）来保证足够的信号边沿用于同步。发送方在连续5个相同极性位后自动插入一个相反极性位。接收方在连续5个相同极性位后期望第6个是相反极性位，否则产生填充错误。

**5. 格式错误（Form Error）**

在固定格式字段中（CRC定界符、ACK定界符、EOF、帧间空间），特定位必须是固定值。如果检测到与预期不符的值，产生格式错误。

### 错误界定与故障界定

CAN节点维护两个错误计数器：
- 发送错误计数器（TEC）
- 接收错误计数器（REC）

节点根据错误计数处于三种状态之一：

| 状态 | 条件 | 行为 |
|------|------|------|
| 错误主动（Error Active） | TEC < 128 且 REC < 128 | 正常通信，发送主动错误标志 |
| 错误被动（Error Passive） | TEC >= 128 或 REC >= 128 | 可以通信，但只发送被动错误标志 |
| 总线关闭（Bus Off） | TEC >= 256 | 禁止通信，需恢复 |

错误计数的调整规则：
- 检测到错误：TEC增加8或REC增加1/8
- 成功发送：TEC减1
- 成功接收：REC减1
- 这一规则使偶尔的错误不会导致节点进入错误被动，但持续的错误会迅速将节点隔离

## 32.3 CAN FD扩展

CAN FD（CAN with Flexible Data-rate）是CAN协议的扩展，在保持向后兼容的同时提供更高的数据速率和更大的有效载荷。

### CAN FD的关键改进

1. **可变数据速率**：仲裁阶段使用标准CAN速率（最高1 Mbps），数据阶段切换到更高的速率（最高8 Mbps或更高）。这样可以在不牺牲仲裁鲁棒性的前提下提高吞吐量。

2. **更大的有效载荷**：DLC从CAN 2.0的4位扩展到CAN FD的等效编码，支持最多64字节数据（而CAN 2.0只有8字节）。

3. **改进的CRC**：对于超过16字节的数据，使用17位或21位CRC以提高错误检测能力。

4. **BRS位（Bit Rate Switch）**：控制字段中的BRS位指示是否切换到更高的数据速率。

5. **ESI位（Error State Indicator）**：指示发送节点是否处于错误被动状态。

```c
/*
 * can_fd_support.c
 * CAN FD 支持 - 帧格式和速率切换
 */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* CAN FD帧格式相关定义 */
#define CAN_FD_MAX_DATA_LEN  64

/* CAN FD DLC编码表 */
/* DLC值0-8直接映射，9-15映射到更大的数据长度 */
static const uint8_t can_fd_dlc_to_length[] = {
    0, 1, 2, 3, 4, 5, 6, 7, 8,  /* 0-8: 直接映射 */
    12, 16, 20, 24, 32, 48, 64   /* 9-15: 扩展长度 */
};

static uint8_t can_fd_length_to_dlc(uint8_t length) {
    if (length <= 8) return length;
    if (length <= 12) return 9;
    if (length <= 16) return 10;
    if (length <= 20) return 11;
    if (length <= 24) return 12;
    if (length <= 32) return 13;
    if (length <= 48) return 14;
    return 15;  /* 64字节 */
}

/* CAN FD帧结构 */
typedef struct {
    uint32_t id;                /* 标识符 (11位或29位) */
    bool is_extended;           /* 扩展帧标志 */
    bool is_fd;                 /* CAN FD帧标志 */
    bool brs;                   /* 位速率切换 */
    bool esi;                   /* 错误状态指示 */
    uint8_t dlc;                /* 数据长度码 */
    uint8_t data_len;           /* 实际数据长度 */
    uint8_t data[CAN_FD_MAX_DATA_LEN];
    uint32_t timestamp;
} can_fd_frame_t;

/* CAN FD配置 */
typedef struct {
    uint32_t nominal_baudrate;  /* 仲裁阶段波特率 */
    uint32_t data_baudrate;     /* 数据阶段波特率 */
    uint8_t nominal_sjw;
    uint8_t nominal_tseg1;
    uint8_t nominal_tseg2;
    uint8_t nominal_prescaler;
    uint8_t data_sjw;
    uint8_t data_tseg1;
    uint8_t data_tseg2;
    uint8_t data_prescaler;
    bool fd_enabled;
} can_fd_config_t;

/* CAN FD CRC计算 */
static uint32_t can_fd_crc17(const uint8_t *data, size_t len) {
    /*
     * 17位CRC多项式:
     * $$G(x) = x^{17} + x^{16} + x^{14} + x^{13} + x^{11} + x^{6} + x^{4} + x^{3} + x^{1} + 1$$
     */
    uint32_t crc = 0x1FFFF;  /* 17位初始值 */
    for (size_t i = 0; i < len; i++) {
        crc ^= (uint32_t)data[i] << 9;
        for (int j = 0; j < 8; j++) {
            if (crc & 0x10000) {
                crc = (crc << 1) ^ 0x1A2D9;  /* 多项式 */
            } else {
                crc <<= 1;
            }
            crc &= 0x1FFFF;  /* 保持17位 */
        }
    }
    return crc;
}

static uint32_t can_fd_crc21(const uint8_t *data, size_t len) {
    /*
     * 21位CRC多项式:
     * $$G(x) = x^{21} + x^{20} + x^{13} + x^{11} + x^{7} + x^{6} + x^{5} + x^{3} + 1$$
     */
    uint32_t crc = 0x1FFFFF;  /* 21位初始值 */
    for (size_t i = 0; i < len; i++) {
        crc ^= (uint32_t)data[i] << 13;
        for (int j = 0; j < 8; j++) {
            if (crc & 0x100000) {
                crc = (crc << 1) ^ 0x182899;  /* 多项式 */
            } else {
                crc <<= 1;
            }
            crc &= 0x1FFFFF;  /* 保持21位 */
        }
    }
    return crc;
}

/* 构建CAN FD帧 */
bool can_fd_build_frame(can_fd_frame_t *frame, uint32_t id,
                         bool is_extended, const uint8_t *data,
                         uint8_t len, bool brs) {
    if (len > CAN_FD_MAX_DATA_LEN) {
        return false;
    }

    memset(frame, 0, sizeof(*frame));
    frame->id = id;
    frame->is_extended = is_extended;
    frame->is_fd = true;
    frame->brs = brs;
    frame->dlc = can_fd_length_to_dlc(len);
    frame->data_len = len;
    frame->timestamp = get_system_tick();

    if (data != NULL && len > 0) {
        memcpy(frame->data, data, len);
    }

    return true;
}

/* CAN FD帧传输时间计算 */
uint32_t can_fd_frame_time_us(const can_fd_frame_t *frame,
                               const can_fd_config_t *config) {
    /*
     * CAN FD帧传输时间:
     *
     * $$T_{frame} = T_{arbitration} + T_{data\_phase}$$
     *
     * 仲裁阶段（标准速率）:
     * $$T_{arbitration} = (SOF + ID + Control) \times T_{bit\_nominal}$$
     *
     * 数据阶段（高速率）:
     * $$T_{data\_phase} = (Data + CRC + ACK + EOF) \times T_{bit\_data}$$
     *
     * 还需要考虑位填充: 每5个相同位后插入一个填充位
     */

    /* 仲裁阶段位数（近似） */
    uint32_t arbitration_bits;
    if (frame->is_extended) {
        arbitration_bits = 1 + 32 + 9;  /* SOF + 29位ID + 控制字段 */
    } else {
        arbitration_bits = 1 + 12 + 9;  /* SOF + 11位ID + 控制字段 */
    }

    /* 数据阶段位数 */
    uint32_t data_bits = frame->data_len * 8;
    uint32_t crc_bits = (frame->data_len <= 16) ? 22 : 27;  /* CRC17/21 + 定界符 */
    uint32_t overhead_bits = 3 + 7 + 3;  /* ACK + EOF + IFS */

    /* 考虑位填充（约增加20%） */
    arbitration_bits = (uint32_t)(arbitration_bits * 1.2);
    data_bits = (uint32_t)(data_bits * 1.2);

    /* 时间计算 */
    uint32_t t_bit_nominal = 1000000 / config->nominal_baudrate;  /* us */
    uint32_t t_bit_data = 1000000 / config->data_baudrate;         /* us */

    uint32_t t_arbitration = arbitration_bits * t_bit_nominal;
    uint32_t t_data_phase = (data_bits + crc_bits + overhead_bits) * t_bit_data;

    return t_arbitration + t_data_phase;
}

extern uint32_t get_system_tick(void);
```

## 32.4 CAN总线性能分析

CAN总线性能分析是分布式嵌入式系统设计的关键环节。设计者必须确保总线负载率在安全范围内，高优先级消息的延迟满足截止时间要求。

### 总线负载率

总线负载率（Bus Load）是衡量CAN总线利用率的指标：

$$U = \frac{\sum_{i=1}^{n} \frac{C_i}{T_i}}{1}$$

其中$$C_i$$是消息i的传输时间，$$T_i$$是消息i的周期，n是消息总数。

通常建议CAN总线负载率不超过50%（对于安全关键系统）到70%（对于非安全关键系统）。

### 最坏情况响应时间分析

对于CAN消息，最坏情况响应时间可以通过以下公式计算：

$$R_i = J_i + w_i + C_i$$

其中$$J_i$$是排队抖动（Queuing Jitter），$$w_i$$是排队延迟（Queuing Delay），$$C_i$$是传输时间。排队延迟$$w_i$$的计算考虑低优先级消息的阻塞和高优先级消息的干扰。

### 阻塞时间

CAN消息可能被正在传输的低优先级消息阻塞。最大阻塞时间为最长可能帧的传输时间：

$$B_i = \max_{j \in lp(i)} C_j$$

其中$$lp(i)$$表示优先级低于消息i的所有消息集合。

```c
/*
 * can_bus_load_calculator.c
 * CAN总线负载计算器
 * 计算总线利用率、消息延迟和可调度性
 */
#include <stdint.h>
#include <stdbool.h>
#include <stdio.h>
#include <math.h>

#define MAX_CAN_MESSAGES 64

/* CAN消息模型 */
typedef struct {
    uint32_t id;              /* 标识符（越小优先级越高） */
    uint8_t dlc;              /* 数据长度 */
    uint32_t period_us;       /* 周期 */
    uint32_t offset_us;       /* 相位偏移 */
    uint32_t wcet_us;         /* 最坏情况传输时间 */
    uint32_t deadline_us;     /* 截止时间 */
    bool is_event_triggered;  /* 是否事件触发 */
} can_message_t;

/* CAN消息集 */
typedef struct {
    can_message_t messages[MAX_CAN_MESSAGES];
    uint32_t count;
    uint32_t bitrate;         /* 波特率 (bps) */
} can_message_set_t;

/* 性能分析结果 */
typedef struct {
    double bus_load;                 /* 总线负载率 */
    uint32_t response_times[MAX_CAN_MESSAGES]; /* 响应时间 */
    bool schedulable[MAX_CAN_MESSAGES]; /* 可调度性 */
    uint32_t max_response_time;      /* 最大响应时间 */
    double avg_response_time;        /* 平均响应时间 */
    bool all_schedulable;            /* 是否全部可调度 */
} can_performance_t;

/* 计算CAN帧传输时间 (us) */
uint32_t can_frame_transmission_time(uint8_t dlc, uint32_t bitrate) {
    /*
     * CAN帧传输时间（标准帧）:
     *
     * $$C = \left(47 + 8 \times DLC + \left\lfloor\frac{34 + 8 \times DLC - 1}{4}\right\rfloor\right) \times T_{bit}$$
     *
     * 其中:
     * - 47: 固定开销 (SOF + 11位ID + RTR + IDE + r0 + DLC + CRC + ACK + EOF + IFS)
     * - 8 * DLC: 数据位
     * - 填充项: 每5位插入一个填充位（最坏情况）
     */

    uint32_t base_bits = 47 + 8 * (uint32_t)dlc;
    uint32_t stuff_bits = (34 + 8 * (uint32_t)dlc - 1) / 4;
    uint32_t total_bits = base_bits + stuff_bits;

    /* 转换为微秒 */
    uint32_t time_us = (total_bits * 1000000ULL) / bitrate;
    return time_us;
}

/* 计算总线负载率 */
double can_bus_load_calculate(const can_message_set_t *msg_set) {
    double total_load = 0.0;

    for (uint32_t i = 0; i < msg_set->count; i++) {
        const can_message_t *msg = &msg_set->messages[i];
        uint32_t c_us = can_frame_transmission_time(msg->dlc, msg_set->bitrate);
        total_load += (double)c_us / (double)msg->period_us;
    }

    return total_load;
}

/* 最坏情况响应时间分析 */
bool can_response_time_analysis(const can_message_set_t *msg_set,
                                  can_performance_t *result) {
    memset(result, 0, sizeof(*result));

    /* 按优先级排序（标识符越小优先级越高） */
    /* 消息已经按ID排序 */

    result->all_schedulable = true;

    for (uint32_t i = 0; i < msg_set->count; i++) {
        const can_message_t *msg = &msg_set->messages[i];
        uint32_t c = can_frame_transmission_time(msg->dlc, msg_set->bitrate);

        /* 计算最大阻塞时间 (来自低优先级消息) */
        uint32_t b = 0;
        for (uint32_t j = i + 1; j < msg_set->count; j++) {
            uint32_t cj = can_frame_transmission_time(
                msg_set->messages[j].dlc, msg_set->bitrate);
            if (cj > b) {
                b = cj;
            }
        }
        /* 对于最高优先级消息，阻塞时间 = 0 */

        /* 迭代计算响应时间 */
        uint32_t r = b + c;  /* 初始值 */
        uint32_t prev_r;

        do {
            prev_r = r;

            /* 高优先级消息的干扰 */
            uint32_t interference = 0;
            for (uint32_t j = 0; j < i; j++) {
                const can_message_t *hp_msg = &msg_set->messages[j];
                uint32_t cj = can_frame_transmission_time(
                    hp_msg->dlc, msg_set->bitrate);

                /*
                 * 干扰项:
                 * $$I_i = \sum_{j \in hp(i)} \left\lceil\frac{R_i + \tau_{bit}}{T_j}\right\rceil \times C_j$$
                 */
                uint32_t num_instances = (r + 1 + hp_msg->period_us - 1) /
                                         hp_msg->period_us;
                interference += num_instances * cj;
            }

            r = b + interference + c;

            if (r > msg->deadline_us) {
                /* 响应时间超过截止时间 */
                result->schedulable[i] = false;
                result->all_schedulable = false;
                result->response_times[i] = r;
                goto next_message;  /* 已经超时，无需继续迭代 */
            }

        } while (r != prev_r && r <= msg->deadline_us);

        result->response_times[i] = r;
        result->schedulable[i] = (r <= msg->deadline_us);

        if (!result->schedulable[i]) {
            result->all_schedulable = false;
        }

next_message:
        continue;
    }

    /* 计算统计信息 */
    result->max_response_time = 0;
    uint64_t total_rt = 0;
    for (uint32_t i = 0; i < msg_set->count; i++) {
        if (result->response_times[i] > result->max_response_time) {
            result->max_response_time = result->response_times[i];
        }
        total_rt += result->response_times[i];
    }
    result->avg_response_time = (double)total_rt / (double)msg_set->count;
    result->bus_load = can_bus_load_calculate(msg_set);

    return result->all_schedulable;
}

/* 打印性能分析报告 */
void can_performance_report(const can_message_set_t *msg_set,
                            const can_performance_t *result) {
    printf("====== CAN总线性能分析报告 ======\n");
    printf("总线波特率: %u bps\n", msg_set->bitrate);
    printf("消息总数: %u\n", msg_set->count);
    printf("总线负载率: %.2f%%\n", result->bus_load * 100.0);

    if (result->bus_load > 0.50) {
        printf("警告: 总线负载率超过50%%，建议优化!\n");
    }
    if (result->bus_load > 0.70) {
        printf("错误: 总线负载率超过70%%，系统不可调度!\n");
    }

    printf("\n消息详细分析:\n");
    printf("%-8s %-4s %-10s %-10s %-10s %-10s %-s\n",
           "ID", "DLC", "周期(us)", "截止(us)", "传输(us)", "响应(us)", "状态");

    for (uint32_t i = 0; i < msg_set->count; i++) {
        const can_message_t *msg = &msg_set->messages[i];
        uint32_t c = can_frame_transmission_time(msg->dlc, msg_set->bitrate);
        printf("0x%03X  %-4u %-10u %-10u %-10u %-10u %s\n",
               msg->id, msg->dlc, msg->period_us, msg->deadline_us,
               c, result->response_times[i],
               result->schedulable[i] ? "OK" : "FAIL");
    }

    printf("\n汇总:\n");
    printf("  最大响应时间: %u us\n", result->max_response_time);
    printf("  平均响应时间: %.2f us\n", result->avg_response_time);
    printf("  全部可调度: %s\n", result->all_schedulable ? "是" : "否");
    printf("==================================\n");
}
```

## 32.5 CAN高层协议

CAN协议只定义了物理层和数据链路层。高层协议（Higher-Layer Protocols）在CAN之上提供网络管理、数据传输、设备配置等功能。

### CANopen

CANopen是用于工业自动化的CAN高层协议，由CiA（CAN in Automation）组织标准化（CiA 301）。CANopen定义了以下核心概念：

- **对象字典（Object Dictionary）**：一个标准化的数据结构，包含设备的所有配置参数、过程数据和状态信息。每个条目通过16位索引和8位子索引寻址。
- **服务数据对象（SDO, Service Data Object）**：用于配置和参数化。通过SDO，可以读写对象字典中的任意条目。
- **过程数据对象（PDO, Process Data Object）**：用于实时过程数据的高效传输。PDO映射定义了哪些对象字典条目被包含在PDO中。
- **网络管理（NMT, Network Management）**：控制设备的启动、停止、复位和状态监控。
- **同步对象（SYNC）**：用于同步多个设备的PDO传输。
- **紧急对象（EMCY）**：用于报告设备错误。

### J1939

J1939是用于重型车辆（卡车、巴士、工程机械）的CAN高层协议，由SAE标准化。J1939的关键特性：

- **29位标识符**：使用CAN扩展帧，标识符编码了优先级、参数组编号（PGN）、源地址和目标地址。
- **参数组（PG, Parameter Group）**：相关的参数被组织为参数组，每组有唯一的PGN。例如，发动机温度（PGN 65262）包含冷却液温度、燃油温度和机油温度。
- **多包传输**：对于超过8字节的消息，J1939定义了传输协议（TP），支持将大消息分段传输和重组。
- **地址声明**：节点在上线时声明其地址，如果有冲突使用仲裁机制解决。

```c
/*
 * canopen_sdo_client.c
 * CANopen SDO客户端实现
 * 用于读写远程设备的对象字典
 */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* CANopen SDO命令字 */
#define SDO_CCS_DOWNLOAD_INITIATE   0x20  /* 客户端发起下载 */
#define SDO_CCS_DOWNLOAD_SEGMENT    0x00  /* 客户端下载分段 */
#define SDO_CCS_UPLOAD_INITIATE     0x40  /* 客户端发起上传 */
#define SDO_CCS_UPLOAD_SEGMENT      0x60  /* 客户端上传分段 */
#define SDO_CCS_ABORT               0x80  /* 中止传输 */

#define SDO_SCS_DOWNLOAD_RESPONSE   0x60  /* 服务器下载响应 */
#define SDO_SCS_UPLOAD_RESPONSE     0x40  /* 服务器上传响应 */
#define SDO_SCS_ABORT               0x80  /* 服务器中止 */

/* SDO中止码 */
#define SDO_ABORT_TOGGLE_BIT        0x05030000
#define SDO_ABORT_TIMEOUT           0x05040000
#define SDO_ABORT_OUT_OF_MEMORY     0x05040005
#define SDO_ABORT_UNSUPPORTED       0x06010000
#define SDO_ABORT_WRITE_ONLY        0x06010001
#define SDO_ABORT_READ_ONLY         0x06010002
#define SDO_ABORT_OBJECT_NOT_EXIST  0x06020000
#define SDO_ABORT_VALUE_TOO_HIGH    0x06090031
#define SDO_ABORT_VALUE_TOO_LOW     0x06090032
#define SDO_ABORT_GENERAL_ERROR     0x08000000

/* CANopen COB-ID分配 */
#define COB_ID_NMT       0x000   /* 网络管理 */
#define COB_ID_SYNC      0x080   /* 同步对象 */
#define COB_ID_EMCY      0x080   /* 紧急对象 (基址 + node_id) */
#define COB_ID_SDO_TX    0x580   /* SDO发送 (基址 + node_id) */
#define COB_ID_SDO_RX    0x600   /* SDO接收 (基址 + node_id) */

/* SDO请求结构 */
typedef struct {
    uint8_t command;       /* 命令字 */
    uint16_t index;        /* 对象字典索引 */
    uint8_t subindex;      /* 子索引 */
    uint32_t data;         /* 数据 (最多4字节) */
    uint8_t data_len;      /* 实际数据长度 */
    bool expedited;        /* 快速传输 (<=4字节) */
    bool size_indicated;   /* 是否指示数据大小 */
} sdo_request_t;

/* SDO响应结构 */
typedef struct {
    uint8_t command;       /* 响应命令字 */
    uint16_t index;        /* 对象字典索引 */
    uint8_t subindex;      /* 子索引 */
    uint32_t data;         /* 返回数据 */
    uint8_t data_len;      /* 实际数据长度 */
    uint32_t abort_code;   /* 中止码 (如果命令为中止) */
    bool success;          /* 是否成功 */
} sdo_response_t;

/* SDO客户端状态 */
typedef enum {
    SDO_CLIENT_IDLE,
    SDO_CLIENT_WAITING_DOWNLOAD_RESPONSE,
    SDO_CLIENT_WAITING_UPLOAD_RESPONSE,
    SDO_CLIENT_WAITING_SEGMENT,
    SDO_CLIENT_ERROR
} sdo_client_state_t;

/* SDO客户端实例 */
typedef struct {
    sdo_client_state_t state;
    uint8_t node_id;
    uint32_t timeout_ms;
    uint32_t request_time;
    bool toggle_bit;  /* 分段传输的交替位 */
} sdo_client_t;

/* 构建SDO下载请求的CAN消息 */
bool sdo_build_download_request(uint8_t node_id, const sdo_request_t *req,
                                 uint8_t *can_data, uint8_t *can_dlc) {
    /*
     * SDO下载发起CAN帧格式:
     * Byte 0: 命令字 (0x22 或 0x23 等)
     * Byte 1-2: 对象字典索引 (低字节在前)
     * Byte 3: 子索引
     * Byte 4-7: 数据 (低字节在前)
     */
    can_data[0] = req->command;

    can_data[1] = (uint8_t)(req->index & 0xFF);
    can_data[2] = (uint8_t)((req->index >> 8) & 0xFF);
    can_data[3] = req->subindex;

    if (req->expedited) {
        /* 快速传输: 数据在CAN帧中 */
        can_data[0] |= 0x03;  /* 设置e和s位 */
        if (req->size_indicated) {
            can_data[0] |= 0x01;  /* 设置n位 */
        }

        /* 打包数据 */
        can_data[4] = (uint8_t)(req->data & 0xFF);
        can_data[5] = (uint8_t)((req->data >> 8) & 0xFF);
        can_data[6] = (uint8_t)((req->data >> 16) & 0xFF);
        can_data[7] = (uint8_t)((req->data >> 24) & 0xFF);

        if (req->size_indicated) {
            /* 字节4的高4位表示未使用的数据字节数 */
            uint8_t unused = 8 - 4 - req->data_len;
            can_data[4] |= (unused << 4) & 0xF0;
        }

        *can_dlc = 8;
    } else {
        /* 非快速传输: 数据长度在字节4-7中 */
        can_data[4] = (uint8_t)(req->data & 0xFF);
        can_data[5] = (uint8_t)((req->data >> 8) & 0xFF);
        can_data[6] = (uint8_t)((req->data >> 16) & 0xFF);
        can_data[7] = (uint8_t)((req->data >> 24) & 0xFF);
        *can_dlc = 8;
    }

    return true;
}

/* 解析SDO响应 */
bool sdo_parse_response(const uint8_t *can_data, uint8_t can_dlc,
                         sdo_response_t *resp) {
    if (can_dlc < 4) {
        return false;  /* 无效的SDO响应 */
    }

    memset(resp, 0, sizeof(*resp));
    resp->command = can_data[0];

    resp->index = (uint16_t)can_data[1] | ((uint16_t)can_data[2] << 8);
    resp->subindex = can_data[3];

    if (resp->command == SDO_SCS_ABORT) {
        /* 中止响应 */
        resp->success = false;
        resp->abort_code = (uint32_t)can_data[4] |
                          ((uint32_t)can_data[5] << 8) |
                          ((uint32_t)can_data[6] << 16) |
                          ((uint32_t)can_data[7] << 24);
    } else {
        /* 正常响应 */
        resp->success = true;
        resp->data = (uint32_t)can_data[4] |
                    ((uint32_t)can_data[5] << 8) |
                    ((uint32_t)can_data[6] << 16) |
                    ((uint32_t)can_data[7] << 24);
    }

    return true;
}

/* SDO客户端读取对象字典 */
bool sdo_read_object(sdo_client_t *client, uint16_t index,
                     uint8_t subindex, uint32_t *value) {
    sdo_request_t req;
    memset(&req, 0, sizeof(req));
    req.command = SDO_CCS_UPLOAD_INITIATE;
    req.index = index;
    req.subindex = subindex;

    uint8_t can_data[8];
    uint8_t can_dlc;
    sdo_build_download_request(client->node_id, &req, can_data, &can_dlc);

    /* 发送CAN消息 (COB-ID = 0x600 + node_id) */
    uint32_t cob_id = COB_ID_SDO_RX + client->node_id;
    /* can_send(cob_id, can_data, can_dlc); */

    client->state = SDO_CLIENT_WAITING_UPLOAD_RESPONSE;
    client->request_time = get_system_time_ms();

    /* 等待响应... */
    /* 实际实现中，响应由接收ISR处理 */

    return true;
}
```

```c
/*
 * j1939_pgn_parser.c
 * J1939 PGN解析器
 * 解析J1939参数组编号并提取信号值
 */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* J1939标识符结构 (29位) */
typedef struct {
    uint8_t priority;      /* 优先级 (3位, 0-7) */
    uint8_t pdu_format;    /* PDU格式 (8位) */
    uint8_t pdu_specific;  /* PDU特定 (8位) */
    uint8_t source_addr;   /* 源地址 (8位) */
} j1939_id_t;

/* J1939参数组编号 (PGN) */
typedef struct {
    uint32_t pgn;          /* 18位或24位PGN */
    char name[64];         /* 参数组名称 */
    uint8_t data_length;   /* 数据长度 */
    uint32_t transmission_rate_ms; /* 传输速率 */
} j1939_pgn_t;

/* J1939信号定义 */
typedef struct {
    char name[32];         /* 信号名称 */
    uint8_t start_bit;     /* 起始位 (LSB优先) */
    uint8_t bit_length;    /* 位长度 */
    double scale;          /* 缩放因子 */
    double offset;         /* 偏移量 */
    char unit[16];         /* 单位 */
    double min_value;      /* 最小值 */
    double max_value;      /* 最大值 */
} j1939_signal_t;

/* 预定义的J1939 PGN */
static const j1939_pgn_t g_j1939_pgns[] = {
    { 0xF004, "电子发动机控制器1 (EEC1)", 8, 20 },
    { 0xF003, "电子发动机控制器2 (EEC2)", 8, 50 },
    { 0xFEF1, "巡航控制/车速", 8, 100 },
    { 0xFEEE, "发动机温度", 8, 1000 },
    { 0xFEF2, "燃油经济性", 8, 100 },
    { 0xFECA, "发动机配置", 8, 5000 },
    { 0x00FEE6, "时间/日期", 8, 10000 },
    { 0x00FEE5, "车辆识别", 8, 10000 },
};

#define NUM_J1939_PGNS (sizeof(g_j1939_pgns) / sizeof(g_j1939_pgns[0]))

/* 解析J1939 CAN标识符 */
void j1939_parse_id(uint32_t can_id, j1939_id_t *id) {
    /*
     * J1939 29位标识符结构:
     * Bit 28-26: 优先级
     * Bit 25:    EDP (扩展数据页)
     * Bit 24:    DP (数据页)
     * Bit 23-16: PF (PDU格式)
     * Bit 15-8:  PS (PDU特定)
     * Bit 7-0:   SA (源地址)
     */
    id->priority = (can_id >> 26) & 0x07;
    id->pdu_format = (can_id >> 16) & 0xFF;
    id->pdu_specific = (can_id >> 8) & 0xFF;
    id->source_addr = can_id & 0xFF;
}

/* 计算PGN */
uint32_t j1939_get_pgn(const j1939_id_t *id) {
    /*
     * PGN计算:
     * 如果PF < 240 (PDU1格式): PGN = PF * 256 (PS是目标地址，不计入PGN)
     * 如果PF >= 240 (PDU2格式): PGN = PF * 256 + PS
     */
    if (id->pdu_format < 240) {
        return (uint32_t)id->pdu_format << 8;
    } else {
        return ((uint32_t)id->pdu_format << 8) | id->pdu_specific;
    }
}

/* 查找PGN定义 */
const j1939_pgn_t *j1939_find_pgn(uint32_t pgn) {
    for (size_t i = 0; i < NUM_J1939_PGNS; i++) {
        if (g_j1939_pgns[i].pgn == pgn) {
            return &g_j1939_pgns[i];
        }
    }
    return NULL;
}

/* 从CAN数据中提取信号值 */
bool j1939_extract_signal(const uint8_t *data, uint8_t data_len,
                          const j1939_signal_t *signal, double *value) {
    if (signal->start_bit + signal->bit_length > data_len * 8) {
        return false;  /* 信号超出数据范围 */
    }

    /* 提取位域 */
    uint64_t raw_value = 0;
    uint8_t byte_idx = signal->start_bit / 8;
    uint8_t bit_offset = signal->start_bit % 8;
    uint8_t bits_remaining = signal->bit_length;

    while (bits_remaining > 0) {
        uint8_t bits_this_byte = 8 - bit_offset;
        if (bits_this_byte > bits_remaining) {
            bits_this_byte = bits_remaining;
        }

        uint8_t mask = ((1 << bits_this_byte) - 1) << bit_offset;
        uint64_t byte_value = (data[byte_idx] & mask) >> bit_offset;
        raw_value |= byte_value << (signal->bit_length - bits_remaining);

        bits_remaining -= bits_this_byte;
        byte_idx++;
        bit_offset = 0;
    }

    /* 应用缩放和偏移 */
    *value = (double)raw_value * signal->scale + signal->offset;
    return true;
}

/* 解析发动机温度PGN (0xFEEE) */
typedef struct {
    double coolant_temp;    /* 冷却液温度 (°C) */
    double fuel_temp;       /* 燃油温度 (°C) */
    double oil_temp;        /* 机油温度 (°C) */
    double turbo_oil_temp;  /* 涡轮增压器机油温度 (°C) */
} engine_temperature_t;

/* 发动机温度信号定义 */
static const j1939_signal_t g_engine_temp_signals[] = {
    { "冷却液温度", 0, 8, 1.0, -40.0, "°C", -40.0, 210.0 },
    { "燃油温度",   8, 8, 1.0, -40.0, "°C", -40.0, 210.0 },
    { "机油温度",   16, 8, 1.0, -40.0, "°C", -40.0, 210.0 },
    { "涡轮机油温度", 24, 8, 1.0, -40.0, "°C", -40.0, 210.0 },
};

bool j1939_parse_engine_temperature(const uint8_t *data, uint8_t data_len,
                                     engine_temperature_t *temp) {
    if (data_len < 8) return false;

    j1939_extract_signal(data, data_len, &g_engine_temp_signals[0],
                         &temp->coolant_temp);
    j1939_extract_signal(data, data_len, &g_engine_temp_signals[1],
                         &temp->fuel_temp);
    j1939_extract_signal(data, data_len, &g_engine_temp_signals[2],
                         &temp->oil_temp);
    j1939_extract_signal(data, data_len, &g_engine_temp_signals[3],
                         &temp->turbo_oil_temp);

    return true;
}

/* J1939消息解析器 */
void j1939_parse_message(uint32_t can_id, const uint8_t *data,
                         uint8_t data_len) {
    j1939_id_t id;
    j1939_parse_id(can_id, &id);

    uint32_t pgn = j1939_get_pgn(&id);
    const j1939_pgn_t *pgn_def = j1939_find_pgn(pgn);

    if (pgn_def == NULL) {
        return;  /* 未知PGN */
    }

    /* 根据PGN进行特定解析 */
    switch (pgn) {
    case 0xFEEE:  /* 发动机温度 */
        {
            engine_temperature_t temp;
            if (j1939_parse_engine_temperature(data, data_len, &temp)) {
                /* 处理温度数据 */
                process_engine_temperature(&temp);
            }
        }
        break;

    case 0xF004:  /* EEC1 */
        /* 解析发动机转速、扭矩等 */
        break;

    case 0xFEF1:  /* 巡航控制/车速 */
        /* 解析车速等 */
        break;

    default:
        /* 未处理的PGN */
        break;
    }
}

extern uint32_t get_system_time_ms(void);
extern void process_engine_temperature(const engine_temperature_t *temp);
```

### 本章小结

CAN协议是分布式嵌入式系统中最核心的通信协议。从帧格式设计到仲裁机制，从错误检测到故障界定，CAN协议体现了为实时嵌入式系统量身定制的设计哲学。五种错误检测机制（CRC、ACK、位监测、填充错误、格式错误）和故障界定机制共同保证了高数据完整性。CAN FD在保持向后兼容性的同时，大幅提升了数据速率和有效载荷。CANopen和J1939等高层协议在CAN之上提供了标准化的设备配置、过程数据传输和网络管理功能。性能分析（总线负载率、响应时间分析）是确保CAN系统满足实时性要求的关键工具。