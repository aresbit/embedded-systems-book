# 第38章: FlexRay与时间触发协议

## 38.1 FlexRay协议概述与通信周期

FlexRay是专为汽车安全关键应用设计的高速确定性通信协议，由FlexRay联盟（BMW、Daimler、Philips、Motorola、Bosch、GM、Volkswagen）于2000年代开发。FlexRay旨在填补CAN的带宽和确定性不足，为线控系统（X-by-Wire）提供通信基础。

### FlexRay的设计目标

FlexRay的核心设计目标包括：

- **高带宽**：每通道最高10 Mbps，双通道合计20 Mbps
- **确定性**：基于TDMA的时间触发通信，延迟可预知
- **容错**：双通道冗余、总线 guardian、时钟同步
- **灵活性**：支持时间触发和事件触发混合通信
- **同步精度**：微秒级全局时钟同步

### 通信周期结构

FlexRay的通信以周期（Cycle）为单位组织。每个周期由以下部分组成：

**静态段（Static Segment）**：

- 基于TDMA（时分多址）的确定性通信
- 每个节点分配固定的静态时槽（Static Slot）
- 时槽长度可配置但所有时槽相同
- 即使节点没有数据发送，其静态时槽也保留
- 适合需要严格时序保证的关键数据

**动态段（Dynamic Segment）**：

- 基于Flexible TDMA（FTDMA）的事件触发通信
- 使用Mini-Slotting机制
- 每个节点分配动态时槽，但仅在需要发送时使用
- 时槽长度可变（取决于数据量）
- 适合偶发事件和非关键数据

**符号窗口（Symbol Window）**：

- 用于发送特殊符号（如MTS - Media Access Test Symbol）
- 用于网络唤醒和启动
- 通常30-40个宏节拍

**网络空闲时间（NIT - Network Idle Time）**：

- 用于时钟同步校正
- 节点在此时间段内计算时钟偏差并调整
- 确保下一个周期开始时所有节点同步

### 通信周期的时间参数

FlexRay通信周期由以下时间参数定义：

**宏节拍（Macrotick）**：FlexRay的基本时间单位，由集群的时钟同步机制确定。典型值：1微秒。

**微节拍（Microtick）**：节点本地时钟的节拍，来自本地晶振。每个节点通过宏节拍与微节拍的比例来调整自己的时钟。

**周期长度**：$$T_{cycle} = gdStaticSlot \times gNumberOfStaticSlots + gdMiniSlot \times gNumberOfMinislots + gdSymbolWindow + gdNIT$$

**静态时槽长度**：由最长的静态消息帧决定。每个时槽可以发送一个FlexRay帧（最多254字节有效载荷）。

### 双通道拓扑

FlexRay支持两种双通道拓扑：

**冗余模式**：两个通道发送相同的数据，提供空间冗余。如果一个通道故障，另一个通道仍能传输数据。

**独立模式**：两个通道发送不同的数据，有效带宽翻倍。适合非安全关键数据。

**混合模式**：部分时槽使用冗余模式（安全关键数据），部分时槽使用独立模式（非关键数据）。

```c
/*
 * flexray_cycle_simulator.c
 * FlexRay通信周期模拟器
 * 模拟静态段、动态段、符号窗口和NIT的完整周期
 */
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* FlexRay时间参数 */
typedef struct {
    uint32_t gdCycle_us;              /* 周期长度 */
    uint32_t gdStaticSlot_us;         /* 静态时槽长度 */
    uint32_t gNumberOfStaticSlots;    /* 静态时槽数量 */
    uint32_t gdMiniSlot_us;           /* 微时槽长度 */
    uint32_t gNumberOfMinislots;      /* 微时槽数量 */
    uint32_t gdSymbolWindow_us;       /* 符号窗口长度 */
    uint32_t gdNIT_us;                /* 网络空闲时间 */
    uint32_t gdMacrotick_us;          /* 宏节拍长度 */
    uint32_t gdActionPointOffset_us;  /* 动作点偏移 */
} flexray_cycle_config_t;

/* FlexRay帧类型 */
typedef enum {
    FRAME_NULL = 0,       /* 空帧 */
    FRAME_NORMAL,         /* 正常数据帧 */
    FRAME_SYNC,           /* 同步帧 */
    FRAME_STARTUP,        /* 启动帧 */
    FRAME_MTS             /* 媒体访问测试符号 */
} flexray_frame_type_t;

/* FlexRay帧头 */
typedef struct __attribute__((packed)) {
    uint8_t  reserved_bit        : 1;
    uint8_t  payload_preamble    : 1;
    uint8_t  null_frame          : 1;
    uint8_t  sync_frame          : 1;
    uint8_t  startup_frame       : 1;
    uint8_t  frame_id_high       : 6;
    uint8_t  frame_id_low        : 5;
    uint8_t  payload_length;         /* 0-127 (words) */
    uint8_t  header_crc_high;
    uint8_t  header_crc_low;
    uint8_t  cycle_count;
} flexray_frame_header_t;

/* FlexRay帧 */
typedef struct {
    flexray_frame_header_t header;
    uint8_t  payload[254];
    uint16_t payload_len;
    uint16_t frame_crc;
    bool     active;
} flexray_frame_t;

/* 静态时槽分配 */
typedef struct {
    uint8_t  node_id;         /* 分配给的节点 */
    uint16_t slot_id;         /* 时槽编号 */
    uint16_t frame_id;        /* 帧ID */
    bool     channel_a;       /* 通道A */
    bool     channel_b;       /* 通道B */
    uint16_t cycle_offset;    /* 周期偏移（用于多周期调度） */
    uint16_t cycle_repetition;/* 周期重复因子 */
} flexray_slot_assignment_t;

/* FlexRay节点状态 */
typedef struct {
    uint8_t  node_id;
    uint8_t  slot_counter;
    uint16_t cycle_counter;
    bool     awake;
    bool     synchronized;
    int32_t  clock_offset_ns;    /* 时钟偏移（纳秒） */
    double   drift_rate_ppm;     /* 漂移率 */
    uint32_t macrotick;
    flexray_frame_t tx_buffer;
    flexray_frame_t rx_buffer;
} flexray_node_t;

/* 默认配置（10 Mbps, 5 ms周期） */
static const flexray_cycle_config_t default_config = {
    .gdCycle_us = 5000,
    .gdStaticSlot_us = 50,
    .gNumberOfStaticSlots = 62,
    .gdMiniSlot_us = 10,
    .gNumberOfMinislots = 100,
    .gdSymbolWindow_us = 20,
    .gdNIT_us = 100,
    .gdMacrotick_us = 1,
    .gdActionPointOffset_us = 5
};

/* 模拟一个FlexRay通信周期 */
void flexray_simulate_cycle(flexray_node_t *nodes, int node_count,
                             const flexray_cycle_config_t *cfg,
                             uint16_t cycle_num) {
    uint32_t time_us = 0;

    printf("===== FlexRay周期 %d =====\n", cycle_num);

    /* 1. 静态段 */
    printf("--- 静态段 ---\n");
    for (uint16_t slot = 1; slot <= cfg->gNumberOfStaticSlots; slot++) {
        time_us = slot * cfg->gdStaticSlot_us;

        /* 动作点：在时槽开始后gdActionPointOffset_us处 */
        uint32_t action_point = (slot - 1) * cfg->gdStaticSlot_us +
                                 cfg->gdActionPointOffset_us;

        /* 检查哪个节点在该时槽发送 */
        bool slot_used = false;
        for (int n = 0; n < node_count; n++) {
            flexray_node_t *node = &nodes[n];
            if (node->slot_counter == slot && node->awake) {
                node->slot_counter = slot;
                printf("  时槽%2d: 节点%d 发送帧ID=%d (len=%d)\n",
                       slot, node->node_id,
                       node->tx_buffer.header.frame_id_low,
                       node->tx_buffer.payload_len);
                slot_used = true;
                break;
            }
        }
        if (!slot_used) {
            printf("  时槽%2d: (空)\n", slot);
        }
    }

    /* 2. 动态段 */
    time_us = cfg->gNumberOfStaticSlots * cfg->gdStaticSlot_us;
    printf("--- 动态段 ---\n");
    uint32_t dyn_time = time_us;
    uint16_t minislot = 0;

    while (minislot < cfg->gNumberOfMinislots &&
           (dyn_time - time_us) <
           (cfg->gNumberOfMinislots * cfg->gdMiniSlot_us)) {
        minislot++;
        dyn_time += cfg->gdMiniSlot_us;

        /* 简化：每10个微时槽检查一次是否有帧要发送 */
        if (minislot % 10 == 0) {
            printf("  微时槽%3d: 动态帧机会\n", minislot);
        }
    }

    /* 3. 符号窗口 */
    time_us = dyn_time + cfg->gdSymbolWindow_us;
    printf("--- 符号窗口 ---\n");
    printf("  符号窗口: %d us\n", cfg->gdSymbolWindow_us);

    /* 4. 网络空闲时间 */
    time_us += cfg->gdNIT_us;
    printf("--- NIT ---\n");
    printf("  NIT: %d us (时钟同步校正)\n", cfg->gdNIT_us);

    /* 时钟同步校正 */
    for (int n = 0; n < node_count; n++) {
        /* 模拟时钟漂移 */
        nodes[n].clock_offset_ns +=
            (int32_t)(nodes[n].drift_rate_ppm * 1000.0);
        /* 在执行NIT期间校正时钟 */
        nodes[n].clock_offset_ns = nodes[n].clock_offset_ns * 0.1;
    }

    printf("周期总时间: %d us\n", time_us);
}
```

---

## 38.2 FlexRay的时间同步与总线 Guardian

FlexRay的时间同步是保证TDMA通信正确性的基础。所有节点必须就全局时间达成一致，以确保每个节点在正确的时槽发送数据。

### 时钟同步协议

FlexRay使用分布式时钟同步算法，分为两个主要步骤：

**第一步：测量（Measurement）**

在静态段中，每个节点测量接收到的同步帧的到达时间。同步帧由特定的同步节点（Sync Node）发送。节点记录：

- 预期到达时间（基于本地时钟）
- 实际到达时间（基于本地时钟）
- 偏差 = 实际到达时间 - 预期到达时间

**第二步：校正（Correction）**

在NIT期间，每个节点执行故障容忍中值（FTM - Fault-Tolerant Midpoint）算法：

1. 收集所有同步帧的偏差测量值
2. 将偏差值排序
3. 丢弃$$k$$个最大值和$$k$$个最小值（$$k$$是容错参数）
4. 计算剩余偏差值的平均值
5. 应用该平均值作为时钟校正量

**FTM算法**：

给定$$n$$个同步节点，容忍$$k$$个故障，需要满足：

$$n \geq 3k + 1$$

对于典型的FlexRay集群，$$n$$可以是2到15个同步节点。

**速率校正与偏移校正**：

- 速率校正（Rate Correction）：调整本地时钟的频率，补偿漂移
- 偏移校正（Offset Correction）：调整本地时钟的相位，补偿偏差

在FlexRay中，速率校正和偏移校正在不同的周期中进行。奇数周期进行偏移校正，偶数周期进行速率校正（可配置）。

### 总线 Guardian

总线 Guardian（Bus Guardian，BG）是FlexRay的独特安全机制。它是一个硬件电路，独立于通信控制器，在物理层上控制节点对总线的访问。

**总线 Guardian的功能**：

- 监视通信控制器的发送行为
- 仅在分配给该节点的时槽内允许发送
- 防止"饶舌故障"（Babbling Idiot Failure）：节点在不属于自己的时槽内发送，破坏整个网络的通信
- 与通信控制器使用独立的时钟源，避免共因失效

**工作原理**：

总线 Guardian 维护一个本地时钟和时隙调度表。在每个静态时槽开始时，BG检查该时槽是否分配给本节点。如果是，打开总线驱动器；否则，保持总线驱动器关闭。

**最大静默（Max Silence）检测**：

如果总线上长时间没有通信活动，总线 Guardian 会触发网络启动或故障恢复。

**总线 Guardian的独立性**：

- 独立的时钟源（独立的晶振）
- 独立的供电
- 独立于通信控制器的软件
- 确保通信控制器的软件故障不会导致总线 Guardian 失效

```c
/*
 * flexray_clock_sync.c
 * FlexRay时钟同步与总线Guardian实现
 * 包含FTM算法和BG逻辑
 */
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <stdlib.h>
#include <math.h>

/* 时钟同步测量 */
typedef struct {
    int32_t  deviation_ns;    /* 测量偏差（纳秒） */
    uint8_t  sync_node_id;    /* 同步节点ID */
    uint16_t cycle;           /* 测量所在的周期 */
    bool     valid;           /* 测量是否有效 */
} sync_measurement_t;

/* 时钟同步状态 */
typedef struct {
    sync_measurement_t measurements[15]; /* 最多15个同步节点 */
    uint8_t  measurement_count;
    uint8_t  k_fault_tolerance;     /* 容忍的故障同步节点数 */
    int32_t  rate_correction_ppt;   /* 速率校正（兆分之一） */
    int32_t  offset_correction_ns;  /* 偏移校正 */
    uint32_t macroticks_per_cycle;
    bool     odd_cycle;             /* 奇偶周期标志 */
} clock_sync_t;

/* 故障容忍中值（FTM）算法 */
static int32_t ftm_algorithm(sync_measurement_t *measurements,
                              uint8_t count, uint8_t k) {
    if (count < 2 * k + 1) {
        /* 同步节点不足，无法进行FTM */
        return 0;
    }

    /* 排序偏差值 */
    int32_t sorted[15];
    uint8_t sorted_count = 0;
    for (uint8_t i = 0; i < count; i++) {
        if (measurements[i].valid) {
            sorted[sorted_count++] = measurements[i].deviation_ns;
        }
    }

    /* 冒泡排序 */
    for (uint8_t i = 0; i < sorted_count - 1; i++) {
        for (uint8_t j = i + 1; j < sorted_count; j++) {
            if (sorted[i] > sorted[j]) {
                int32_t tmp = sorted[i];
                sorted[i] = sorted[j];
                sorted[j] = tmp;
            }
        }
    }

    /* 丢弃k个最小和k个最大的值 */
    if (sorted_count < 2 * k + 1) {
        return 0;  /* 不足 */
    }

    /* 计算剩余值的平均值 */
    int64_t sum = 0;
    uint8_t used = 0;
    for (uint8_t i = k; i < sorted_count - k; i++) {
        sum += sorted[i];
        used++;
    }

    return (int32_t)(sum / used);
}

/* 执行时钟同步（在NIT期间调用） */
void clock_sync_perform(clock_sync_t *cs) {
    if (cs->measurement_count < 2) {
        return;  /* 需要至少2个同步节点 */
    }

    /* FTM算法计算校正值 */
    int32_t correction = ftm_algorithm(
        cs->measurements,
        cs->measurement_count,
        cs->k_fault_tolerance);

    if (cs->odd_cycle) {
        /* 奇数周期：偏移校正 */
        cs->offset_correction_ns = -correction;
        cs->rate_correction_ppt = 0;
    } else {
        /* 偶数周期：速率校正 */
        cs->rate_correction_ppt = -correction;
        cs->offset_correction_ns = 0;
    }

    cs->odd_cycle = !cs->odd_cycle;
    cs->measurement_count = 0;  /* 重置测量 */
}

/* 添加时钟同步测量 */
void clock_sync_add_measurement(clock_sync_t *cs,
                                 uint8_t sync_node_id,
                                 int32_t deviation_ns,
                                 uint16_t cycle) {
    if (cs->measurement_count < 15) {
        cs->measurements[cs->measurement_count].sync_node_id = sync_node_id;
        cs->measurements[cs->measurement_count].deviation_ns = deviation_ns;
        cs->measurements[cs->measurement_count].cycle = cycle;
        cs->measurements[cs->measurement_count].valid = true;
        cs->measurement_count++;
    }
}

/* 总线 Guardian 状态 */
typedef enum {
    BG_STATE_OFF = 0,
    BG_STATE_ARMED,
    BG_STATE_ENABLED,
    BG_STATE_BLOCKED
} bg_state_t;

/* 总线 Guardian */
typedef struct {
    bg_state_t state;
    uint8_t    node_id;
    uint16_t   current_slot;
    uint16_t   current_cycle;
    bool       tx_allowed;            /* 是否允许发送 */
    uint32_t   silence_duration_us;   /* 静默持续时间 */
    uint32_t   max_silence_us;        /* 最大静默时间 */
    bool       channel_a_enabled;
    bool       channel_b_enabled;

    /* 调度表 */
    uint16_t   assigned_slots[32];    /* 分配给本节点的时槽 */
    uint8_t    assigned_slot_count;
    uint16_t   assigned_cycles[32];   /* 分配给本节点的周期 */
    uint8_t    assigned_cycle_count;

    /* 统计 */
    uint32_t   blocked_tx_attempts;   /* 阻止的发送尝试 */
    uint32_t   allowed_tx_count;      /* 允许的发送次数 */
} bus_guardian_t;

/* 初始化总线 Guardian */
void bg_init(bus_guardian_t *bg, uint8_t node_id) {
    memset(bg, 0, sizeof(bus_guardian_t));
    bg->node_id = node_id;
    bg->state = BG_STATE_OFF;
    bg->max_silence_us = 100000;  /* 100 ms */
    bg->channel_a_enabled = true;
    bg->channel_b_enabled = true;
}

/* 总线 Guardian 检查：是否允许在此槽发送 */
bool bg_check_tx_allowed(bus_guardian_t *bg,
                          uint16_t slot, uint16_t cycle) {
    bool slot_assigned = false;
    for (uint8_t i = 0; i < bg->assigned_slot_count; i++) {
        if (bg->assigned_slots[i] == slot) {
            slot_assigned = true;
            break;
        }
    }

    if (!slot_assigned) {
        /* 饶舌故障检测！ */
        bg->blocked_tx_attempts++;
        bg->state = BG_STATE_BLOCKED;
        bg->tx_allowed = false;
        printf("总线 Guardian: 节点%d 在未分配的时槽%d尝试发送! 已阻止!\n",
               bg->node_id, slot);
        return false;
    }

    /* 检查周期 */
    bool cycle_assigned = false;
    for (uint8_t i = 0; i < bg->assigned_cycle_count; i++) {
        if (bg->assigned_cycles[i] == cycle) {
            cycle_assigned = true;
            break;
        }
    }

    if (!cycle_assigned && bg->assigned_cycle_count > 0) {
        bg->blocked_tx_attempts++;
        return false;
    }

    bg->allowed_tx_count++;
    bg->tx_allowed = true;
    bg->silence_duration_us = 0;
    return true;
}

/* 总线 Guardian 静默监测 */
void bg_monitor_silence(bus_guardian_t *bg, uint32_t elapsed_us) {
    bg->silence_duration_us += elapsed_us;

    if (bg->silence_duration_us > bg->max_silence_us) {
        printf("总线 Guardian: 静默超过%u us, 触发唤醒\n",
               bg->silence_duration_us);
        bg->state = BG_STATE_ARMED;
        /* 触发网络启动序列 */
    }
}
```

---

## 38.3 TTP与时间触发协议原理

TTP（Time-Triggered Protocol）是Kopetz教授在维也纳技术大学开发的严格时间触发通信协议，是时间触发架构（TTA）的核心。TTP是SAE AS6003标准，广泛应用于航空航天（如波音787的备用法门系统）和汽车安全关键系统。

### TTP的核心原理

TTP基于以下核心原理：

**TTA（Time-Triggered Architecture）**：

TTP是TTA的通信层。TTA将时间视为第一类资源，所有系统活动（通信、计算、I/O）都由全局稀疏时间（Sparse Time）基准驱动。

**稀疏时间（Sparse Time）**：

在稀疏时间模型中，时间被分割为离散的时隙。事件的时间戳被映射到最近的时隙边界。这意味着在足够小的时隙内，所有事件被认为是"同时"发生的。这简化了分布式系统的设计和分析。

**TDMA调度**：

TTP使用严格的TDMA（时分多址）介质访问。通信周期被划分为固定数量的时槽，每个节点被分配一个或多个时槽。调度表（Message Descriptor List，MEDL）定义了每个节点在每个时槽中发送什么消息。

**MEDL（Message Descriptor List）**：

MEDL是TTP的调度核心，定义了：

- 每个时槽的发送节点
- 每个时槽中发送的消息类型
- 时槽长度
- 周期长度
- 成员关系配置

MEDL在系统设计时离线生成，在运行时是静态的、不可改变的。这确保了最大程度的确定性。

### TTP的成员关系协议

TTP的成员关系（Membership）服务是分布式容错的关键机制。每个节点维护一个成员关系向量，记录它认为哪些节点当前是活跃的。

**成员关系协议**：

- 每个节点在每个周期中发送一个成员关系向量
- 接收节点比较收到的成员关系向量
- 如果对于某个节点，大多数成员关系向量一致认为它故障，则将其从成员关系中移除
- 需要$$n \geq 3f + 1$$才能容忍$$f$$个故障

**Clique Avoidance（小集团避免）**：

在分布式系统中，如果通信故障只影响部分节点，可能导致节点形成多个"小集团"（Clique），每个小集团内部可以通信但无法与小集团外通信。Clique Avoidance算法确保：

- 如果节点无法与足够多的其他节点通信，它主动关闭自己（Fail-Silent）
- 这防止了多个不一致的系统状态

**Clique Avoidance规则**：

- 如果节点检测到它只能与少于$$n - f_{send}$$个节点通信，它必须关闭
- 这确保了系统中只有一个活性集团

### TTP的启动与重同步

**冷启动（Cold Start）**：

TTP使用基于超时的冷启动算法。当网络中没有通信活动时，节点按优先级顺序尝试发送冷启动消息：

1. 节点等待一段随机或基于优先级的时间
2. 如果在此期间未检测到其他节点的冷启动消息，则发送自己的冷启动消息
3. 收到冷启动消息的节点同步并加入
4. 如果多个节点同时发送，碰撞后重新尝试

**重同步（Reintegration）**：

故障节点恢复后，需要重新加入TTP网络。重同步过程包括：

1. 监听网络，获取当前成员关系
2. 等待确认所有节点已正确接收到其重同步请求
3. 在指定的时槽发送重同步消息
4. 被其他节点接受后，重新成为活跃成员

```c
/*
 * ttp_membership.c
 * TTP成员关系协议实现
 * 包含成员关系向量、Clique Avoidance和冷启动
 */
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

#define TTP_MAX_NODES 16

/* TTP成员关系状态 */
typedef enum {
    TTP_STATE_OFFLINE = 0,
    TTP_STATE_LISTENING,
    TTP_STATE_COLDSTART,
    TTP_STATE_ACTIVE,
    TTP_STATE_REINTEGRATING
} ttp_state_t;

/* TTP MEDL条目 */
typedef struct {
    uint8_t  slot_number;    /* 时槽编号 */
    uint8_t  sender_id;      /* 发送节点 */
    uint16_t msg_length;     /* 消息长度 */
    uint8_t  msg_type;       /* 消息类型 */
} ttp_medl_entry_t;

/* TTP MEDL */
typedef struct {
    ttp_medl_entry_t entries[64];
    uint8_t   entry_count;
    uint16_t  cycle_length_us;
    uint16_t  slot_length_us;
    uint8_t   total_nodes;
} ttp_medl_t;

/* TTP节点 */
typedef struct {
    uint8_t    node_id;
    ttp_state_t state;
    uint16_t   current_slot;
    uint16_t   current_cycle;
    uint64_t   membership_vector;    /* 位图: 活跃节点 */
    uint64_t   received_membership[TTP_MAX_NODES]; /* 收集的成员关系 */
    uint8_t    received_count;
    uint32_t   coldstart_timeout_us;
    bool       coldstart_allowed;    /* 是否允许冷启动 */
    uint32_t   consecutive_missed;   /* 连续未收到消息 */
    uint32_t   faults_detected;
} ttp_node_t;

/* 更新成员关系向量 */
static void ttp_update_membership(ttp_node_t *node) {
    uint64_t agreed = 0xFFFFFFFFFFFFFFFFULL;

    /* 找出所有节点一致同意的成员 */
    for (uint8_t i = 0; i < node->received_count; i++) {
        agreed &= node->received_membership[i];
    }

    /* 自己的成员关系 */
    agreed |= (1ULL << node->node_id);

    node->membership_vector = agreed;
}

/* Clique Avoidance检查 */
static bool ttp_check_clique(ttp_node_t *node, uint8_t f) {
    /* 计算本节点能看到的活跃节点数 */
    uint8_t visible_count = 0;
    for (uint8_t i = 0; i < TTP_MAX_NODES; i++) {
        if (node->membership_vector & (1ULL << i)) {
            visible_count++;
        }
    }

    /* Clique Avoidance: 至少需要 n - f 个节点 */
    uint8_t required = TTP_MAX_NODES - f;
    if (visible_count < required) {
        printf("TTP节点%d: Clique Avoidance! 仅可见%u个节点, 需要%u个\n",
               node->node_id, visible_count, required);
        node->state = TTP_STATE_OFFLINE;
        return false;
    }

    return true;
}

/* 冷启动算法 */
static bool ttp_coldstart(ttp_node_t *node, ttp_node_t *all_nodes,
                           uint8_t total_nodes) {
    if (!node->coldstart_allowed) {
        return false;
    }

    printf("TTP节点%d: 尝试冷启动 (优先级=%d)\n",
           node->node_id, TTP_MAX_NODES - node->node_id);

    /* 等待时间基于优先级 */
    uint32_t wait_time = (TTP_MAX_NODES - node->node_id) * 1000;

    /* 检查是否有其他节点已在通信 */
    bool others_active = false;
    for (uint8_t i = 0; i < total_nodes; i++) {
        if (i != node->node_id &&
            all_nodes[i].state == TTP_STATE_ACTIVE) {
            others_active = true;
            break;
        }
    }

    if (others_active) {
        /* 其他节点已在通信，进入监听状态 */
        node->state = TTP_STATE_LISTENING;
        return false;
    }

    /* 发送冷启动消息 */
    node->state = TTP_STATE_ACTIVE;
    node->membership_vector = (1ULL << node->node_id);
    printf("TTP节点%d: 冷启动成功\n", node->node_id);
    return true;
}

/* 重整合 */
static void ttp_reintegrate(ttp_node_t *node, ttp_node_t *all_nodes,
                             uint8_t total_nodes) {
    printf("TTP节点%d: 请求重整合\n", node->node_id);

    /* 检查是否被大多数节点接受 */
    uint8_t accept_count = 0;
    for (uint8_t i = 0; i < total_nodes; i++) {
        if (i != node->node_id &&
            all_nodes[i].state == TTP_STATE_ACTIVE &&
            (all_nodes[i].membership_vector & (1ULL << node->node_id))) {
            accept_count++;
        }
    }

    uint8_t active_count = 0;
    for (uint8_t i = 0; i < total_nodes; i++) {
        if (all_nodes[i].state == TTP_STATE_ACTIVE) active_count++;
    }

    if (accept_count > active_count / 2) {
        node->state = TTP_STATE_ACTIVE;
        node->consecutive_missed = 0;
        printf("TTP节点%d: 重整合成功\n", node->node_id);
    } else {
        printf("TTP节点%d: 重整合失败 (接受数=%d, 需要>%d)\n",
               node->node_id, accept_count, active_count / 2);
    }
}

/* TTP节点处理一个周期 */
void ttp_process_cycle(ttp_node_t *node, ttp_node_t *all_nodes,
                        uint8_t total_nodes, uint8_t f) {
    switch (node->state) {
        case TTP_STATE_OFFLINE:
        case TTP_STATE_LISTENING:
            /* 尝试冷启动 */
            ttp_coldstart(node, all_nodes, total_nodes);
            break;

        case TTP_STATE_ACTIVE:
            /* 检查Clique */
            if (!ttp_check_clique(node, f)) {
                break;
            }

            /* 更新成员关系 */
            ttp_update_membership(node);

            /* 检查是否错过太多消息 */
            if (node->consecutive_missed > 3) {
                printf("TTP节点%d: 连续错过%u个周期, 进入重整合\n",
                       node->node_id, node->consecutive_missed);
                node->state = TTP_STATE_REINTEGRATING;
            }
            break;

        case TTP_STATE_REINTEGRATING:
            ttp_reintegrate(node, all_nodes, total_nodes);
            break;

        case TTP_STATE_COLDSTART:
            ttp_coldstart(node, all_nodes, total_nodes);
            break;
    }
}
```

---

## 38.4 时间触发与事件触发通信的比较

嵌入式系统通信协议可以分为两大类：时间触发（Time-Triggered，TT）和事件触发（Event-Triggered，ET）。两种方法各有优劣，适合不同的应用场景。

### 事件触发通信

事件触发通信由事件驱动：当节点有数据需要发送时，它请求总线访问。CAN是典型的事件触发协议。

**优点**：

- **灵活性**：节点可以在任何需要的时候发送数据，无需预先分配带宽
- **响应性**：在低负载下，事件可以立即发送
- **简单性**：无需全局时钟同步，启动简单
- **适应性强**：容易添加新节点或修改消息模式

**缺点**：

- **不可预测性**：在高负载下，消息延迟不可预测
- **优先级反转**：低优先级消息可能阻塞高优先级消息
- **缺少时域隔离**：一个节点的故障可能影响其他节点的通信
- **难以组合**：子系统的组合可能导致意外的时序行为

### 时间触发通信

时间触发通信由预设的调度表驱动：每个节点在预先分配的时槽内发送数据。FlexRay静态段和TTP是典型的时间触发协议。

**优点**：

- **确定性**：消息延迟是预知的，可精确计算
- **时域隔离**：每个节点的发送时间独立，互不干扰
- **可组合性**：子系统的时序行为可以独立分析，组合后仍可预测
- **容错**：故障节点不会影响其他节点的时槽
- **隐式消息确认**：如果节点在预期时槽未发送，其他节点立即检测到故障

**缺点**：

- **灵活性差**：调度表必须离线设计，运行时难以改变
- **带宽利用率低**：空时槽浪费带宽
- **复杂度**：需要全局时钟同步，启动复杂
- **扩展性受限**：添加新节点需要重新设计调度表

### 混合方案：FlexRay

FlexRay是TT和ET混合通信的代表。静态段采用时间触发，保证关键数据的确定性传输；动态段采用事件触发，提供灵活性。

**混合方案的权衡**：

- 静态段占比高：更强的确定性，但灵活性降低
- 动态段占比高：更好的灵活性，但确定性降低
- 典型配置：静态段占60-80%，动态段占20-40%

### 时间触发在安全关键应用中的优势

在安全关键系统中，时间触发通信具有明显优势：

1. **可分析性**：调度表是静态的，可以离线进行全面分析
2. **可认证性**：确定性行为更容易满足认证要求
3. **故障隔离**：时域隔离提供了天然的故障隔离
4. **可测试性**：确定性的时序使得测试结果可重复

### 成本与收益分析

选择TT还是ET取决于具体的应用需求：

| 维度 | 时间触发(TT) | 事件触发(ET) |
|------|-------------|-------------|
| 确定性 | 高 | 低-中 |
| 灵活性 | 低 | 高 |
| 复杂度 | 高 | 低 |
| 带宽利用率 | 中 | 高（低负载时） |
| 容错 | 优秀 | 中等 |
| 认证难度 | 低（确定性） | 高（统计性） |
| 典型应用 | 线控系统、航空电子 | 车身电子、信息娱乐 |

```c
/*
 * tt_schedule_generator.c
 * 时间触发调度表生成器
 * 生成FlexRay/TTP的静态调度表
 */
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* 消息需求 */
typedef struct {
    uint8_t  msg_id;
    uint8_t  sender_id;
    uint8_t  receiver_id[8];
    uint8_t  receiver_count;
    uint16_t period_us;         /* 发送周期 */
    uint16_t deadline_us;       /* 截止时间 */
    uint16_t payload_bytes;     /* 有效载荷 */
    uint8_t  priority;
    bool     is_sync;           /* 是否作为同步帧 */
    bool     is_safety_critical;/* 是否安全关键 */
} tt_message_t;

/* 时槽分配 */
typedef struct {
    uint16_t slot_id;
    uint8_t  sender_id;
    uint8_t  msg_id;
    uint16_t cycle_offset;      /* 周期偏移 */
    uint16_t cycle_repetition;  /* 周期重复 */
    uint16_t slot_length_us;
} tt_slot_assignment_t;

/* TT调度表 */
typedef struct {
    tt_slot_assignment_t slots[128];
    uint8_t  slot_count;
    uint16_t cycle_length_us;
    uint16_t slot_length_us;
    uint16_t num_slots;
    uint16_t num_cycles;
    uint32_t hyperperiod_us;    /* 超周期 */
} tt_schedule_t;

/* 计算超周期（所有消息周期的最小公倍数） */
static uint32_t gcd(uint32_t a, uint32_t b) {
    while (b != 0) {
        uint32_t t = b;
        b = a % b;
        a = t;
    }
    return a;
}

static uint32_t lcm(uint32_t a, uint32_t b) {
    return (a / gcd(a, b)) * b;
}

static uint32_t calc_hyperperiod(const tt_message_t *msgs,
                                  uint8_t msg_count) {
    if (msg_count == 0) return 0;
    uint32_t hp = msgs[0].period_us;
    for (uint8_t i = 1; i < msg_count; i++) {
        hp = lcm(hp, msgs[i].period_us);
    }
    return hp;
}

/* 检查时槽分配是否冲突 */
static bool check_slot_conflict(const tt_schedule_t *sched,
                                 uint16_t msg_period,
                                 uint16_t cycle, uint16_t slot) {
    for (uint8_t i = 0; i < sched->slot_count; i++) {
        const tt_slot_assignment_t *sa = &sched->slots[i];
        if (sa->slot_id == slot) {
            /* 检查是否在同一周期使用 */
            uint16_t sa_cycle = sa->cycle_offset;
            uint16_t sa_repetition = sa->cycle_repetition;

            if ((cycle - sa_cycle) % sa_repetition == 0 ||
                (sa_cycle - cycle) % msg_period == 0) {
                return true;  /* 冲突 */
            }
        }
    }
    return false;
}

/* 生成TT调度表 */
int tt_generate_schedule(tt_schedule_t *sched,
                          const tt_message_t *msgs,
                          uint8_t msg_count,
                          uint16_t slot_length_us,
                          uint16_t num_slots) {
    memset(sched, 0, sizeof(tt_schedule_t));

    sched->hyperperiod_us = calc_hyperperiod(msgs, msg_count);
    sched->slot_length_us = slot_length_us;
    sched->num_slots = num_slots;
    sched->cycle_length_us = num_slots * slot_length_us;
    sched->num_cycles = sched->hyperperiod_us / sched->cycle_length_us;

    printf("调度表参数:\n");
    printf("  超周期: %u us\n", sched->hyperperiod_us);
    printf("  周期长度: %u us\n", sched->cycle_length_us);
    printf("  周期数: %u\n", sched->num_cycles);
    printf("  时槽数/周期: %u\n", num_slots);

    /* 按优先级排序消息（高优先级优先） */
    tt_message_t sorted_msgs[32];
    memcpy(sorted_msgs, msgs, sizeof(tt_message_t) * msg_count);
    for (uint8_t i = 0; i < msg_count - 1; i++) {
        for (uint8_t j = i + 1; j < msg_count; j++) {
            if (sorted_msgs[i].priority < sorted_msgs[j].priority) {
                tt_message_t tmp = sorted_msgs[i];
                sorted_msgs[i] = sorted_msgs[j];
                sorted_msgs[j] = tmp;
            }
        }
    }

    /* 为每个消息分配时槽 */
    for (uint8_t m = 0; m < msg_count; m++) {
        const tt_message_t *msg = &sorted_msgs[m];
        bool assigned = false;

        uint16_t periods_per_hyperperiod =
            sched->hyperperiod_us / msg->period_us;

        /* 尝试在超周期内的每个周期中分配时槽 */
        for (uint16_t p = 0; p < periods_per_hyperperiod && !assigned; p++) {
            uint16_t cycle = p * msg->period_us / sched->cycle_length_us;

            /* 尝试每个时槽 */
            for (uint16_t slot = 1; slot <= num_slots; slot++) {
                if (!check_slot_conflict(sched, msg->period_us,
                                          cycle, slot)) {
                    /* 分配时槽 */
                    if (sched->slot_count < 128) {
                        tt_slot_assignment_t *sa =
                            &sched->slots[sched->slot_count];
                        sa->slot_id = slot;
                        sa->sender_id = msg->sender_id;
                        sa->msg_id = msg->msg_id;
                        sa->cycle_offset = cycle;
                        sa->cycle_repetition =
                            sched->num_cycles / periods_per_hyperperiod;
                        sa->slot_length_us = slot_length_us;
                        sched->slot_count++;
                        assigned = true;
                    }
                    break;
                }
            }
        }

        if (!assigned) {
            printf("错误: 消息%d无法分配时槽!\n", msg->msg_id);
            return -1;
        }

        printf("消息%d: 节点%d -> 时槽%d, 周期偏移=%d, 重复=%d\n",
               msg->msg_id, msg->sender_id,
               sched->slots[sched->slot_count - 1].slot_id,
               sched->slots[sched->slot_count - 1].cycle_offset,
               sched->slots[sched->slot_count - 1].cycle_repetition);
    }

    return 0;
}

/* 打印调度表（矩阵形式） */
void tt_print_schedule_matrix(const tt_schedule_t *sched) {
    printf("\n===== TT调度矩阵 =====\n");
    printf("周期\\时槽 |");
    for (uint16_t s = 1; s <= sched->num_slots; s++) {
        printf(" S%-2d |", s);
    }
    printf("\n");

    for (uint16_t c = 0; c < sched->num_cycles; c++) {
        printf("周期 %-4d |", c);
        for (uint16_t s = 1; s <= sched->num_slots; s++) {
            /* 查找该周期该时槽的分配 */
            bool found = false;
            for (uint8_t i = 0; i < sched->slot_count; i++) {
                const tt_slot_assignment_t *sa = &sched->slots[i];
                if (sa->slot_id == s &&
                    (c - sa->cycle_offset) % sa->cycle_repetition == 0) {
                    printf(" N%d  |", sa->sender_id);
                    found = true;
                    break;
                }
            }
            if (!found) {
                printf("     |");
            }
        }
        printf("\n");
    }
}
```

---

## 38.5 FlexRay与TTP的未来发展

### 汽车以太网与时间敏感网络

随着汽车电子架构从分布式向集中式演进，汽车以太网（Automotive Ethernet）和TSN（Time-Sensitive Networking）正在成为下一代汽车通信技术。

**汽车以太网的优势**：

- 带宽高达100 Mbps到10 Gbps
- 成熟的以太网生态系统
- 支持服务导向架构（SOA）
- 与IT基础设施的天然兼容

**TSN的关键特性**：

- 时间同步：IEEE 802.1AS（gPTP，类似IEEE 1588）
- 确定性调度：IEEE 802.1Qbv（时间感知整形器）
- 冗余：IEEE 802.1CB（帧复制和消除）
- 抢占：IEEE 802.1Qbu（帧抢占）

**TSN与FlexRay的比较**：

- TSN的目的是为以太网增加时间触发能力，将FlexRay/TTP的确定性带入以太网
- TSN支持更高的带宽和更灵活的拓扑
- FlexRay/TTP更成熟，认证经验更丰富

### FlexRay的持续应用

尽管汽车以太网/TSN在兴起，FlexRay仍在许多领域持续应用：

- 宝马、奥迪、奔驰等豪华品牌的线控系统
- 高端ADAS（高级驾驶辅助系统）
- 安全关键的车身控制

FlexRay的成熟性、确定性和认证经验使其在安全关键应用中仍具有竞争力。

### 时间触发架构的演进

TTA（Time-Triggered Architecture）的核心思想正在向新的领域扩展：

- **TTEthernet**：将时间触发通信引入标准以太网，已用于NASA Orion航天器
- **ARINC 664（AFDX）**：航空电子全双工交换以太网，用于A380和B787
- **时间敏感网络**：工业4.0中的确定性以太网

### 本章小结

FlexRay和TTP代表了时间触发通信协议的最高成就。FlexRay通过静态段（TDMA）和动态段（FTDMA）的混合设计，在确定性和灵活性之间取得了平衡。其通信周期由静态段、动态段、符号窗口和NIT组成，每个部分都有明确的时间约束。FTM（故障容忍中值）算法提供了容错的时钟同步，总线Guardian在物理层防止饶舌故障。TTP则将时间触发哲学贯彻到底——严格的TDMA调度、分布式成员关系协议、Clique Avoidance算法，为航空航天等极端安全关键应用提供确定性通信。时间触发与事件触发通信各有优劣：TT提供确定性和可分析性，ET提供灵活性和响应性。FlexRay的混合设计体现了两种方法的融合。随着汽车以太网和TSN的发展，时间触发通信的核心思想正在向新平台迁移，但其基本原理——时间作为第一类资源、确定性调度、故障隔离——将继续指导安全关键系统的设计。

---

**章节导航**: [上一章：第37章 关键系统工程](ch37_关键系统工程.md) | [下一章：第39章 自动驾驶安全导论](ch39_自动驾驶安全导论.md)