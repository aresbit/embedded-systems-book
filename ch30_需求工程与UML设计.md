# 第30章: 需求工程与UML设计

## 30.1 分布式嵌入式系统的需求工程

需求工程（Requirements Engineering）是系统开发的第一步，也是最关键的一步。对于分布式嵌入式系统而言，需求工程面临特殊的挑战：系统涉及多个物理节点、并发行为、实时约束和通信交互，需求的遗漏或不精确可能导致灾难性后果。

### 需求工程的基本流程

需求工程包括以下核心活动：

1. **需求获取（Elicitation）**：从利益相关者（stakeholders）收集需求，包括客户、用户、监管机构、安全工程师和运维人员。对于嵌入式系统，利益相关者还包括硬件工程师、通信协议设计者和系统集成商。

2. **需求分析（Analysis）**：对收集到的需求进行分析，解决冲突，消除歧义，建立需求之间的依赖关系。

3. **需求规格说明（Specification）**：以结构化的形式记录需求，形成需求规格说明文档。对于嵌入式系统，规格说明必须包含功能需求、非功能需求（实时性、可靠性、安全性）、接口需求和约束条件。

4. **需求验证（Validation）**：确认规格说明正确反映了利益相关者的意图，确保需求是可实现的、可测试的、无矛盾的。

5. **需求管理（Management）**：在整个开发生命周期中跟踪需求的变化，维护需求与设计、实现和测试之间的可追溯性（Traceability）。

### 分布式嵌入式系统的需求分类

**功能需求**：描述系统必须做什么。例如：
- FR-01: 电梯控制器应响应所有楼层呼叫请求。
- FR-02: 群控调度器应将呼叫分配给最近的可用电梯。
- FR-03: 紧急停止按钮应立即使所有电梯停止运行。

**非功能需求**：描述系统必须如何做。例如：
- NFR-01: 紧急停止消息的端到端延迟不超过100ms。
- NFR-02: 系统在任何一个节点故障时应能以降级模式继续运行。
- NFR-03: CAN总线负载率不应超过50%。
- NFR-04: 电梯平层精度不超过±5mm。

**安全需求**（Safety Requirements）：在安全关键系统中，安全需求是最高优先级的非功能需求。例如：
- SR-01: 电梯门打开时，轿厢不得移动。
- SR-02: 超载检测触发后，电梯不得启动。
- SR-03: 任何单点故障不得导致危险情况（故障安全）。

**接口需求**：定义系统与外部实体之间的交互。对于分布式系统，这包括节点间通信协议、消息格式、时序要求和同步机制。

### 方法化工程方法

CMU 18-649课程强调"方法化工程"（Methodical Engineering）方法。其核心思想是：通过系统化的、可重复的过程来开发嵌入式系统，而不是依赖个人英雄主义或偶然的灵感。方法化工程的关键要素包括：

1. **前置设计**：在编码之前完成详细的设计文档。设计文档应包含架构图、接口定义、状态机模型和时序分析。
2. **设计评审**：通过同行评审（Peer Review）和Fagan检查法发现设计缺陷，而不是等到测试阶段。
3. **可追溯性**：每个设计决策都应追溯到需求，每个代码模块都应追溯到设计，每个测试用例都应追溯到需求和设计。
4. **迭代细化**：设计不是一次完成的，而是通过多个迭代逐步细化。每个迭代产生可验证的产出物。

## 30.2 UML在嵌入式系统中的应用

统一建模语言（UML, Unified Modeling Language）是面向对象系统建模的标准语言。虽然UML最初是为企业信息系统设计的，但它在嵌入式系统设计中也有广泛的应用，特别是通过适当裁剪和扩展。

### 类图（Class Diagram）

类图描述系统中的类（或模块）、它们的属性、操作以及类之间的关系。在嵌入式系统中，类图通常用于建模硬件抽象层、设备驱动和通信协议栈。

嵌入式系统类图的特殊约定：
- 使用`<<hardware>>`构造型标识硬件抽象类
- 使用`<<driver>>`构造型标识设备驱动类
- 使用`<<interrupt>>`构造型标识中断服务例程
- 使用`<<singleton>>`构造型标识单例类（常见于硬件资源管理）

### 序列图（Sequence Diagram）

序列图描述对象之间的交互顺序，特别适合建模通信协议和分布式交互。在嵌入式系统中，序列图用于：

- 建模CAN总线上的消息交互序列
- 描述中断处理流程
- 展示分布式节点之间的协调过程
- 记录时间约束（通过时间标注）

### 状态机图（State Machine Diagram）

状态机图是嵌入式系统设计中最核心的UML图之一。它描述对象在其生命周期中经历的状态以及状态之间的转换。在嵌入式系统中，状态机图用于：

- 建模设备控制逻辑（如电梯状态机、门控状态机）
- 定义通信协议状态机
- 描述系统操作模式（正常模式、降级模式、维护模式、紧急模式）
- 形式化安全关键行为

### 部署图（Deployment Diagram）

部署图描述系统的物理架构，包括硬件节点、通信链路和软件构件的部署。在分布式嵌入式系统中，部署图是必不可少的，它展示了：

- 有哪些物理节点（ECU、传感器、执行器）
- 节点之间通过什么总线连接（CAN、LIN、FlexRay、Ethernet）
- 哪些软件构件部署在哪些节点上
- 通信路径和协议

## 30.3 端到端设计实例

本节通过一个简化的分布式温度监控系统，演示从需求到UML设计的完整流程。

### 系统需求

设计一个分布式温度监控系统，包含以下节点：
- 2个温度传感器节点（每个节点有3个温度传感器）
- 1个数据汇聚节点（接收温度数据并进行统计）
- 1个显示节点（LCD显示当前温度和报警信息）

**功能需求**：
- FR-01: 每个传感器节点每100ms采集一次温度并发送给汇聚节点
- FR-02: 汇聚节点计算所有传感器的平均值、最大值和最小值
- FR-03: 显示节点每500ms更新一次显示
- FR-04: 当任何温度超过阈值时，系统发出报警

**非功能需求**：
- NFR-01: 传感器读数到显示的端到端延迟不超过200ms
- NFR-02: 温度测量精度为±0.5°C
- NFR-03: 通信总线负载率不超过30%

### 设计步骤

**步骤1：识别类和对象**

- `TemperatureSensor`：封装温度传感器硬件
- `SensorNode`：管理一组传感器的节点
- `AggregatorNode`：数据汇聚和统计
- `DisplayNode`：LCD显示管理
- `CANBus`：通信总线抽象
- `CANMessage`：通信消息

**步骤2：定义类接口**

```c
/*
 * uml_generated_code.h
 * 从UML类图自动生成的代码框架
 * 分布式温度监控系统
 */
#ifndef TEMP_MONITOR_H
#define TEMP_MONITOR_H

#include <stdint.h>
#include <stdbool.h>

/* <<hardware>> TemperatureSensor - 温度传感器硬件抽象 */
typedef struct {
    uint8_t channel;         /* ADC通道号 */
    float calibration_offset; /* 校准偏移 */
    float calibration_gain;   /* 校准增益 */
    float last_reading;       /* 最近一次读数 */
    bool fault;               /* 传感器故障标志 */
} TemperatureSensor;

void ts_init(TemperatureSensor *sensor, uint8_t channel,
             float offset, float gain);
float ts_read(TemperatureSensor *sensor);
bool ts_self_test(TemperatureSensor *sensor);

/* <<singleton>> SensorNode - 传感器节点（单例） */
typedef struct {
    TemperatureSensor sensors[3];
    uint8_t node_id;
    uint32_t sample_period_ms;
    uint32_t last_sample_time;
    float readings[3];
} SensorNode;

void sn_init(SensorNode *node, uint8_t node_id);
void sn_sample_all(SensorNode *node);
void sn_send_data(SensorNode *node);
void sn_run_cycle(SensorNode *node);

/* AggregatorNode - 数据汇聚节点 */
typedef struct {
    float node_readings[2][3];  /* 2个节点 × 3个传感器 */
    float average;
    float maximum;
    float minimum;
    float alarm_threshold;
    bool alarm_active;
    uint32_t last_update_time;
} AggregatorNode;

void an_init(AggregatorNode *agg, float threshold);
void an_receive_data(AggregatorNode *agg, uint8_t node_id,
                     const float *readings);
void an_compute_statistics(AggregatorNode *agg);
void an_send_to_display(AggregatorNode *agg);

/* DisplayNode - 显示节点 */
typedef struct {
    float current_temp;
    float avg_temp;
    float max_temp;
    float min_temp;
    bool alarm;
    uint32_t refresh_period_ms;
} DisplayNode;

void dn_init(DisplayNode *display);
void dn_update(DisplayNode *display, float current, float avg,
               float max, float min, bool alarm);
void dn_refresh(DisplayNode *display);

/* CANMessage - 通信消息 */
typedef enum {
    MSG_TEMP_DATA,
    MSG_STATISTICS,
    MSG_ALARM,
    MSG_HEARTBEAT
} temp_msg_type_t;

typedef struct {
    temp_msg_type_t type;
    uint8_t source_id;
    uint8_t dest_id;
    uint32_t sequence;
    uint32_t timestamp;
    union {
        struct {
            float readings[3];
        } temp_data;
        struct {
            float avg;
            float max;
            float min;
            bool alarm;
        } statistics;
    } payload;
    uint16_t crc;
} TempCANMessage;

/* CANBus 通信接口 */
bool canbus_init(uint32_t baudrate);
bool canbus_send(const TempCANMessage *msg);
bool canbus_receive(TempCANMessage *msg);

#endif /* TEMP_MONITOR_H */
```

```c
/*
 * uml_sequence_parser.c
 * 序列图解析器 - 从UML序列图文本描述验证消息交互顺序
 * 用于自动化测试分布式交互协议
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <stdint.h>

/* 序列图中的交互元素 */
typedef enum {
    SEQ_MESSAGE,        /* 消息 */
    SEQ_SELF_MESSAGE,   /* 自消息 */
    SEQ_REPLY,          /* 回复消息 */
    SEQ_ALT_START,      /* 选择片段开始 */
    SEQ_ALT_END,        /* 选择片段结束 */
    SEQ_LOOP_START,     /* 循环片段开始 */
    SEQ_LOOP_END,       /* 循环片段结束 */
    SEQ_PAR_START,      /* 并行片段开始 */
    SEQ_PAR_END,        /* 并行片段结束 */
    SEQ_TIMER_START,    /* 定时器启动 */
    SEQ_TIMER_EXPIRY,   /* 定时器超时 */
    SEQ_TIMER_STOP,     /* 定时器停止 */
    SEQ_STATE_INVARIANT /* 状态不变式 */
} seq_element_type_t;

typedef struct {
    seq_element_type_t type;
    char from[32];      /* 发送方生命线 */
    char to[32];        /* 接收方生命线 */
    char message[64];   /* 消息名称 */
    char constraint[64]; /* 约束条件 */
    uint32_t time_min_us; /* 最小时间 */
    uint32_t time_max_us; /* 最大时间 */
    uint32_t line_number;  /* 序列图中的行号 */
} seq_element_t;

/* 序列图模型 */
#define MAX_SEQ_ELEMENTS 256
typedef struct {
    seq_element_t elements[MAX_SEQ_ELEMENTS];
    uint32_t count;
    char lifelines[16][32]; /* 生命线名称 */
    uint32_t lifeline_count;
    char title[128];
} sequence_diagram_t;

/* 解析序列图的文本描述 */
bool seq_parse_text(const char *text, sequence_diagram_t *diagram) {
    if (text == NULL || diagram == NULL) {
        return false;
    }

    memset(diagram, 0, sizeof(*diagram));
    diagram->count = 0;
    diagram->lifeline_count = 0;

    char line[256];
    const char *p = text;
    uint32_t line_num = 0;

    while (*p && diagram->count < MAX_SEQ_ELEMENTS) {
        /* 读取一行 */
        size_t len = 0;
        while (*p && *p != '\n' && len < sizeof(line) - 1) {
            line[len++] = *p++;
        }
        if (*p == '\n') p++;
        line[len] = '\0';
        line_num++;

        /* 跳过空行和注释 */
        if (len == 0 || line[0] == '#') continue;

        seq_element_t *elem = &diagram->elements[diagram->count];

        /* 解析不同类型的序列元素 */
        /* 格式: "A -> B: message_name [constraint]" */
        char from_buf[32], to_buf[32], msg_buf[64], constr_buf[64];
        char arrow[8];

        if (sscanf(line, "%31s %5s %31[^:]: %63[^[][%63[^]]]",
                   from_buf, arrow, to_buf, msg_buf, constr_buf) >= 4) {

            strncpy(elem->from, from_buf, sizeof(elem->from) - 1);
            strncpy(elem->to, to_buf, sizeof(elem->to) - 1);
            strncpy(elem->message, msg_buf, sizeof(elem->message) - 1);

            if (strstr(arrow, "->>") != NULL) {
                elem->type = SEQ_MESSAGE;
            } else if (strstr(arrow, "-->>") != NULL) {
                elem->type = SEQ_REPLY;
            } else if (strstr(from_buf, to_buf) == 0 &&
                       strcmp(from_buf, to_buf) == 0) {
                elem->type = SEQ_SELF_MESSAGE;
            }

            elem->line_number = line_num;
            diagram->count++;
        }
    }

    return true;
}

/* 验证序列图是否符合预期的交互顺序 */
typedef struct {
    const char *expected_messages[32];
    uint32_t expected_count;
    bool strict_order;  /* 是否要求严格顺序 */
} seq_test_case_t;

bool seq_verify_interaction(const sequence_diagram_t *diagram,
                            const seq_test_case_t *test) {
    if (diagram == NULL || test == NULL) {
        return false;
    }

    uint32_t msg_idx = 0;
    uint32_t matched = 0;

    for (uint32_t i = 0; i < diagram->count; i++) {
        const seq_element_t *elem = &diagram->elements[i];

        if (elem->type != SEQ_MESSAGE) continue;

        if (msg_idx < test->expected_count) {
            if (strcmp(elem->message, test->expected_messages[msg_idx]) == 0) {
                matched++;
                msg_idx++;
            } else if (test->strict_order) {
                /* 严格顺序模式下，不匹配即为失败 */
                /* 但允许跳过非消息元素 */
                /* 检查后面的消息是否匹配 */
                bool found = false;
                for (uint32_t j = i + 1; j < diagram->count && !found; j++) {
                    if (diagram->elements[j].type == SEQ_MESSAGE) {
                        if (strcmp(diagram->elements[j].message,
                                   test->expected_messages[msg_idx]) == 0) {
                            found = true;
                        }
                    }
                }
                if (!found) {
                    return false;
                }
            }
        }
    }

    return matched == test->expected_count;
}

/* 时间约束验证 */
bool seq_verify_timing(const sequence_diagram_t *diagram,
                       uint32_t max_end_to_end_us) {
    uint32_t total_time = 0;
    uint32_t msg_count = 0;

    for (uint32_t i = 0; i < diagram->count; i++) {
        const seq_element_t *elem = &diagram->elements[i];
        if (elem->type == SEQ_MESSAGE || elem->type == SEQ_REPLY) {
            total_time += elem->time_max_us;
            msg_count++;
        }
    }

    /* 端到端延迟 = 所有消息的最大传输时间之和 */
    return total_time <= max_end_to_end_us;
}

/* 生成序列图验证报告 */
void seq_generate_report(const sequence_diagram_t *diagram) {
    printf("====== 序列图验证报告 ======\n");
    printf("标题: %s\n", diagram->title);
    printf("交互元素总数: %u\n", diagram->count);
    printf("生命线: ");
    for (uint32_t i = 0; i < diagram->lifeline_count; i++) {
        printf("%s ", diagram->lifelines[i]);
    }
    printf("\n");

    printf("\n交互序列:\n");
    for (uint32_t i = 0; i < diagram->count; i++) {
        const seq_element_t *elem = &diagram->elements[i];
        const char *type_str = "UNKNOWN";
        switch (elem->type) {
        case SEQ_MESSAGE: type_str = "MSG"; break;
        case SEQ_REPLY:   type_str = "REPLY"; break;
        case SEQ_SELF_MESSAGE: type_str = "SELF"; break;
        case SEQ_ALT_START: type_str = "ALT"; break;
        case SEQ_LOOP_START: type_str = "LOOP"; break;
        default: break;
        }
        printf("  [%u] %s: %s -> %s : %s",
               elem->line_number, type_str,
               elem->from, elem->to, elem->message);
        if (elem->time_max_us > 0) {
            printf(" [%u-%u us]", elem->time_min_us, elem->time_max_us);
        }
        printf("\n");
    }
    printf("============================\n");
}
```

## 30.4 UML到C代码的自动生成

在方法化工程中，UML模型不仅是文档，更是可执行规格的基础。从UML模型到C代码的自动生成可以显著减少手工编码错误，并确保实现与设计的一致性。

```c
/*
 * uml_codegen.c
 * UML状态机图到C代码的自动生成器
 * 将状态机图描述转换为可编译的状态机C代码
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

/* 状态机图元素 */
#define MAX_STATES 32
#define MAX_TRANSITIONS 128
#define MAX_NAME_LEN 64

typedef struct {
    char name[MAX_NAME_LEN];
    bool is_initial;
    bool is_final;
    bool has_entry_action;
    char entry_action[MAX_NAME_LEN];
    bool has_exit_action;
    char exit_action[MAX_NAME_LEN];
    bool has_do_activity;
    char do_activity[MAX_NAME_LEN];
} uml_state_t;

typedef struct {
    char name[MAX_NAME_LEN];
    char from_state[MAX_NAME_LEN];
    char to_state[MAX_NAME_LEN];
    char trigger[MAX_NAME_LEN];   /* 触发事件 */
    char guard[MAX_NAME_LEN];     /* 守卫条件 */
    char effect[MAX_NAME_LEN];    /* 转换效果 */
} uml_transition_t;

typedef struct {
    uml_state_t states[MAX_STATES];
    uint32_t state_count;
    uml_transition_t transitions[MAX_TRANSITIONS];
    uint32_t transition_count;
    char state_machine_name[MAX_NAME_LEN];
} uml_state_machine_t;

/* 生成C枚举类型定义 */
static void gen_state_enum(FILE *out, const uml_state_machine_t *sm) {
    fprintf(out, "/* 自动生成的状态枚举 - 来源: UML状态机图 */\n");
    fprintf(out, "typedef enum {\n");
    for (uint32_t i = 0; i < sm->state_count; i++) {
        fprintf(out, "    STATE_%s", sm->states[i].name);
        if (i == 0) {
            fprintf(out, " = 0");
        }
        fprintf(out, ",\n");
    }
    fprintf(out, "    STATE_COUNT\n");
    fprintf(out, "} %s_state_t;\n\n", sm->state_machine_name);
}

/* 生成状态转换表 */
static void gen_transition_table(FILE *out, const uml_state_machine_t *sm) {
    fprintf(out, "/* 状态转换表 */\n");
    fprintf(out, "typedef struct {\n");
    fprintf(out, "    %s_state_t from_state;\n", sm->state_machine_name);
    fprintf(out, "    %s_state_t to_state;\n", sm->state_machine_name);
    fprintf(out, "    bool (*guard)(void);\n");
    fprintf(out, "    void (*effect)(void);\n");
    fprintf(out, "} %s_transition_t;\n\n", sm->state_machine_name);

    /* 前向声明守卫函数和效果函数 */
    fprintf(out, "/* 守卫函数和效果函数的前向声明 */\n");
    for (uint32_t i = 0; i < sm->transition_count; i++) {
        const uml_transition_t *t = &sm->transitions[i];
        if (strlen(t->guard) > 0) {
            fprintf(out, "static bool guard_%s(void);\n", t->guard);
        }
        if (strlen(t->effect) > 0) {
            fprintf(out, "static void effect_%s(void);\n", t->effect);
        }
    }
    fprintf(out, "\n");

    /* 生成转换表数组 */
    fprintf(out, "static const %s_transition_t g_transitions[] = {\n",
            sm->state_machine_name);
    for (uint32_t i = 0; i < sm->transition_count; i++) {
        const uml_transition_t *t = &sm->transitions[i];
        const char *guard_func = strlen(t->guard) > 0 ? "guard_" : "NULL";
        const char *effect_func = strlen(t->effect) > 0 ? "effect_" : "NULL";

        fprintf(out, "    { STATE_%s, STATE_%s, %s%s, %s%s },\n",
                t->from_state, t->to_state,
                strlen(t->guard) > 0 ? guard_func : "NULL",
                strlen(t->guard) > 0 ? t->guard : "",
                strlen(t->effect) > 0 ? effect_func : "NULL",
                strlen(t->effect) > 0 ? t->effect : "");
    }
    fprintf(out, "};\n\n");

    fprintf(out, "#define NUM_TRANSITIONS (sizeof(g_transitions) / "
            "sizeof(g_transitions[0]))\n\n");
}

/* 生成状态机执行函数 */
static void gen_state_machine_execute(FILE *out, const uml_state_machine_t *sm) {
    fprintf(out, "/* 状态机执行函数 */\n");
    fprintf(out, "static %s_state_t g_current_state = STATE_%s;\n\n",
            sm->state_machine_name, sm->states[0].name);

    /* 查找初始状态 */
    for (uint32_t i = 0; i < sm->state_count; i++) {
        if (sm->states[i].is_initial) {
            fprintf(out, "static %s_state_t g_current_state = STATE_%s;\n\n",
                    sm->state_machine_name, sm->states[i].name);
            break;
        }
    }

    fprintf(out, "void %s_execute(void) {\n", sm->state_machine_name);
    fprintf(out, "    %s_state_t prev_state = g_current_state;\n\n",
            sm->state_machine_name);
    fprintf(out, "    for (size_t i = 0; i < NUM_TRANSITIONS; i++) {\n");
    fprintf(out, "        const %s_transition_t *t = &g_transitions[i];\n",
            sm->state_machine_name);
    fprintf(out, "        if (t->from_state == g_current_state) {\n");
    fprintf(out, "            if (t->guard == NULL || t->guard()) {\n");
    fprintf(out, "                /* 执行当前状态的退出动作 */\n");
    fprintf(out, "                switch (g_current_state) {\n");

    for (uint32_t i = 0; i < sm->state_count; i++) {
        if (sm->states[i].has_exit_action) {
            fprintf(out, "                case STATE_%s:\n", sm->states[i].name);
            fprintf(out, "                    %s();\n", sm->states[i].exit_action);
            fprintf(out, "                    break;\n");
        }
    }
    fprintf(out, "                default: break;\n");
    fprintf(out, "                }\n\n");

    fprintf(out, "                /* 执行转换效果 */\n");
    fprintf(out, "                if (t->effect != NULL) {\n");
    fprintf(out, "                    t->effect();\n");
    fprintf(out, "                }\n\n");

    fprintf(out, "                g_current_state = t->to_state;\n\n");

    fprintf(out, "                /* 执行新状态的进入动作 */\n");
    fprintf(out, "                switch (g_current_state) {\n");
    for (uint32_t i = 0; i < sm->state_count; i++) {
        if (sm->states[i].has_entry_action) {
            fprintf(out, "                case STATE_%s:\n", sm->states[i].name);
            fprintf(out, "                    %s();\n", sm->states[i].entry_action);
            fprintf(out, "                    break;\n");
        }
    }
    fprintf(out, "                default: break;\n");
    fprintf(out, "                }\n\n");

    fprintf(out, "                break;  /* 每次只执行一个转换 */\n");
    fprintf(out, "            }\n");
    fprintf(out, "        }\n");
    fprintf(out, "    }\n");
    fprintf(out, "}\n\n");
}

/* 生成状态机完整C代码 */
bool uml_generate_c_code(const uml_state_machine_t *sm,
                         const char *output_file) {
    FILE *out = fopen(output_file, "w");
    if (out == NULL) {
        return false;
    }

    fprintf(out, "/*\n");
    fprintf(out, " * 自动生成的状态机代码\n");
    fprintf(out, " * 状态机名称: %s\n", sm->state_machine_name);
    fprintf(out, " * 生成时间: 自动\n");
    fprintf(out, " * 来源: UML状态机图\n");
    fprintf(out, " * 注意: 此文件由代码生成器自动生成，请勿手动修改\n");
    fprintf(out, " */\n\n");
    fprintf(out, "#include <stddef.h>\n");
    fprintf(out, "#include <stdbool.h>\n\n");

    gen_state_enum(out, sm);
    gen_transition_table(out, sm);
    gen_state_machine_execute(out, sm);

    fclose(out);
    return true;
}

/* 示例：从简化的UML描述构建状态机模型 */
void uml_build_elevator_example(uml_state_machine_t *sm) {
    memset(sm, 0, sizeof(*sm));
    strncpy(sm->state_machine_name, "ElevatorControl",
            sizeof(sm->state_machine_name) - 1);

    /* 定义状态 */
    const char *state_names[] = {
        "IDLE", "DOOR_OPENING", "DOOR_OPEN",
        "DOOR_CLOSING", "MOVING_UP", "MOVING_DOWN",
        "STOPPING", "EMERGENCY"
    };
    sm->state_count = 8;
    for (uint32_t i = 0; i < sm->state_count; i++) {
        strncpy(sm->states[i].name, state_names[i], MAX_NAME_LEN - 1);
    }
    sm->states[0].is_initial = true;

    /* 定义转换 */
    sm->transition_count = 0;

    /* IDLE -> DOOR_CLOSING [call_received] */
    uml_transition_t *t = &sm->transitions[sm->transition_count++];
    strncpy(t->from_state, "IDLE", MAX_NAME_LEN - 1);
    strncpy(t->to_state, "DOOR_CLOSING", MAX_NAME_LEN - 1);
    strncpy(t->trigger, "call_received", MAX_NAME_LEN - 1);
    strncpy(t->guard, "door_closed", MAX_NAME_LEN - 1);
    strncpy(t->effect, "start_closing", MAX_NAME_LEN - 1);

    /* DOOR_CLOSING -> MOVING_UP [door_fully_closed] */
    t = &sm->transitions[sm->transition_count++];
    strncpy(t->from_state, "DOOR_CLOSING", MAX_NAME_LEN - 1);
    strncpy(t->to_state, "MOVING_UP", MAX_NAME_LEN - 1);
    strncpy(t->trigger, "door_fully_closed", MAX_NAME_LEN - 1);
    strncpy(t->effect, "start_moving", MAX_NAME_LEN - 1);

    /* MOVING_UP -> STOPPING [arrived_at_floor] */
    t = &sm->transitions[sm->transition_count++];
    strncpy(t->from_state, "MOVING_UP", MAX_NAME_LEN - 1);
    strncpy(t->to_state, "STOPPING", MAX_NAME_LEN - 1);
    strncpy(t->trigger, "arrived_at_floor", MAX_NAME_LEN - 1);
    strncpy(t->effect, "engage_brake", MAX_NAME_LEN - 1);

    /* 任何状态 -> EMERGENCY [emergency_triggered] */
    t = &sm->transitions[sm->transition_count++];
    strncpy(t->from_state, "IDLE", MAX_NAME_LEN - 1);
    strncpy(t->to_state, "EMERGENCY", MAX_NAME_LEN - 1);
    strncpy(t->trigger, "emergency_triggered", MAX_NAME_LEN - 1);
    strncpy(t->effect, "emergency_stop", MAX_NAME_LEN - 1);
}
```

## 30.5 需求到UML的可追溯性工具

可追溯性（Traceability）是方法化工程的核心要求。每个需求必须能够追溯到设计元素，每个设计元素必须能够追溯到代码，每个测试用例必须能够追溯到需求和设计。这种可追溯性在安全关键系统的认证过程中是强制性的（如ISO 26262要求需求到代码的完全可追溯性）。

```c
/*
 * traceability_tool.c
 * 需求-UML-代码可追溯性管理工具
 * 维护需求、UML元素和代码之间的双向链接
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

#define MAX_REQUIREMENTS 256
#define MAX_UML_ELEMENTS 256
#define MAX_CODE_MODULES 256
#define MAX_LINKS 1024
#define MAX_STRING_LEN 128

/* 需求条目 */
typedef struct {
    char id[32];              /* 如 "REQ-TEMP-001" */
    char category[32];        /* 如 "功能", "安全", "性能" */
    char description[256];
    char source[64];          /* 来源 */
    char priority[16];        /* "高", "中", "低" */
    bool is_safety_related;   /* 是否安全相关 */
} requirement_t;

/* UML元素 */
typedef struct {
    char id[32];              /* 如 "UML-CLASS-001" */
    char type[32];            /* "类图", "序列图", "状态图", "部署图" */
    char name[128];
    char file_path[256];      /* UML文件路径 */
} uml_element_t;

/* 代码模块 */
typedef struct {
    char id[32];              /* 如 "CODE-MOD-001" */
    char name[128];
    char file_path[256];      /* 源代码文件路径 */
    char function_name[128];  /* 函数名 */
    uint32_t start_line;
    uint32_t end_line;
} code_module_t;

/* 追溯链接 */
typedef enum {
    LINK_REQ_TO_UML,     /* 需求 -> UML */
    LINK_UML_TO_CODE,    /* UML -> 代码 */
    LINK_REQ_TO_CODE,    /* 需求 -> 代码 */
    LINK_REQ_TO_TEST     /* 需求 -> 测试 */
} link_type_t;

typedef struct {
    link_type_t type;
    char source_id[32];
    char target_id[32];
    char rationale[256];  /* 链接理由 */
} traceability_link_t;

/* 追溯性数据库 */
typedef struct {
    requirement_t requirements[MAX_REQUIREMENTS];
    uint32_t req_count;
    uml_element_t uml_elements[MAX_UML_ELEMENTS];
    uint32_t uml_count;
    code_module_t code_modules[MAX_CODE_MODULES];
    uint32_t code_count;
    traceability_link_t links[MAX_LINKS];
    uint32_t link_count;
} traceability_db_t;

/* 添加追溯链接 */
bool trace_add_link(traceability_db_t *db, link_type_t type,
                    const char *source_id, const char *target_id,
                    const char *rationale) {
    if (db->link_count >= MAX_LINKS) return false;

    traceability_link_t *link = &db->links[db->link_count];
    link->type = type;
    strncpy(link->source_id, source_id, sizeof(link->source_id) - 1);
    strncpy(link->target_id, target_id, sizeof(link->target_id) - 1);
    strncpy(link->rationale, rationale, sizeof(link->rationale) - 1);
    db->link_count++;
    return true;
}

/* 查找需求的所有下游追溯 */
void trace_find_downstream(const traceability_db_t *db,
                           const char *req_id) {
    printf("需求 %s 的下游追溯:\n", req_id);

    /* 查找需求本身 */
    const requirement_t *req = NULL;
    for (uint32_t i = 0; i < db->req_count; i++) {
        if (strcmp(db->requirements[i].id, req_id) == 0) {
            req = &db->requirements[i];
            break;
        }
    }

    if (req == NULL) {
        printf("  未找到需求 %s\n", req_id);
        return;
    }
    printf("  需求: [%s] %s\n", req->id, req->description);

    /* 查找关联的UML元素 */
    printf("  UML元素:\n");
    bool found_uml = false;
    for (uint32_t i = 0; i < db->link_count; i++) {
        if (db->links[i].type == LINK_REQ_TO_UML &&
            strcmp(db->links[i].source_id, req_id) == 0) {
            /* 查找UML元素 */
            for (uint32_t j = 0; j < db->uml_count; j++) {
                if (strcmp(db->uml_elements[j].id,
                           db->links[i].target_id) == 0) {
                    printf("    - [%s] %s (%s)\n",
                           db->uml_elements[j].id,
                           db->uml_elements[j].name,
                           db->uml_elements[j].type);
                    found_uml = true;
                }
            }
        }
    }
    if (!found_uml) {
        printf("    无 (警告: 需求未链接到任何UML元素)\n");
    }

    /* 查找关联的代码模块 */
    printf("  代码模块:\n");
    bool found_code = false;
    for (uint32_t i = 0; i < db->link_count; i++) {
        if (db->links[i].type == LINK_REQ_TO_CODE &&
            strcmp(db->links[i].source_id, req_id) == 0) {
            for (uint32_t j = 0; j < db->code_count; j++) {
                if (strcmp(db->code_modules[j].id,
                           db->links[i].target_id) == 0) {
                    printf("    - [%s] %s::%s (%s:%u-%u)\n",
                           db->code_modules[j].id,
                           db->code_modules[j].name,
                           db->code_modules[j].function_name,
                           db->code_modules[j].file_path,
                           db->code_modules[j].start_line,
                           db->code_modules[j].end_line);
                    found_code = true;
                }
            }
        }
    }
    if (!found_code) {
        printf("    无 (警告: 需求未链接到任何代码模块)\n");
    }
}

/* 查找代码模块的所有上游追溯 */
void trace_find_upstream(const traceability_db_t *db,
                         const char *code_id) {
    printf("代码模块 %s 的上游追溯:\n", code_id);

    /* 查找代码模块 */
    const code_module_t *code = NULL;
    for (uint32_t i = 0; i < db->code_count; i++) {
        if (strcmp(db->code_modules[i].id, code_id) == 0) {
            code = &db->code_modules[i];
            break;
        }
    }
    if (code == NULL) {
        printf("  未找到代码模块 %s\n", code_id);
        return;
    }
    printf("  代码: [%s] %s::%s\n", code->id, code->name, code->function_name);

    /* 查找关联的UML元素 */
    printf("  UML元素:\n");
    for (uint32_t i = 0; i < db->link_count; i++) {
        if (db->links[i].type == LINK_UML_TO_CODE &&
            strcmp(db->links[i].target_id, code_id) == 0) {
            for (uint32_t j = 0; j < db->uml_count; j++) {
                if (strcmp(db->uml_elements[j].id,
                           db->links[i].source_id) == 0) {
                    printf("    - [%s] %s\n", db->uml_elements[j].id,
                           db->uml_elements[j].name);
                }
            }
        }
    }

    /* 查找关联的需求 */
    printf("  需求:\n");
    for (uint32_t i = 0; i < db->link_count; i++) {
        if (db->links[i].type == LINK_REQ_TO_CODE &&
            strcmp(db->links[i].target_id, code_id) == 0) {
            for (uint32_t j = 0; j < db->req_count; j++) {
                if (strcmp(db->requirements[j].id,
                           db->links[i].source_id) == 0) {
                    printf("    - [%s] %s\n", db->requirements[j].id,
                           db->requirements[j].description);
                }
            }
        }
    }
}

/* 生成追溯性覆盖率报告 */
void trace_generate_coverage_report(const traceability_db_t *db) {
    printf("====== 追溯性覆盖率报告 ======\n");
    printf("需求总数: %u\n", db->req_count);
    printf("UML元素总数: %u\n", db->uml_count);
    printf("代码模块总数: %u\n", db->code_count);
    printf("追溯链接总数: %u\n\n", db->link_count);

    /* 检查每个需求是否有下游追溯 */
    printf("需求覆盖率:\n");
    for (uint32_t i = 0; i < db->req_count; i++) {
        bool has_uml = false;
        bool has_code = false;

        for (uint32_t j = 0; j < db->link_count; j++) {
            if (strcmp(db->links[j].source_id,
                       db->requirements[i].id) == 0) {
                if (db->links[j].type == LINK_REQ_TO_UML) has_uml = true;
                if (db->links[j].type == LINK_REQ_TO_CODE) has_code = true;
            }
        }

        char status = (has_uml && has_code) ? 'V' : 'X';
        printf("  [%c] %s: UML=%s, Code=%s",
               status, db->requirements[i].id,
               has_uml ? "OK" : "MISSING",
               has_code ? "OK" : "MISSING");

        if (db->requirements[i].is_safety_related) {
            printf(" *** 安全相关 ***");
        }
        printf("\n");
    }

    /* 检查孤立的代码模块 */
    printf("\n孤立代码模块 (无上游追溯):\n");
    for (uint32_t i = 0; i < db->code_count; i++) {
        bool linked = false;
        for (uint32_t j = 0; j < db->link_count; j++) {
            if ((db->links[j].type == LINK_UML_TO_CODE ||
                 db->links[j].type == LINK_REQ_TO_CODE) &&
                strcmp(db->links[j].target_id,
                       db->code_modules[i].id) == 0) {
                linked = true;
                break;
            }
        }
        if (!linked) {
            printf("  警告: %s (%s) 无上游追溯\n",
                   db->code_modules[i].id, db->code_modules[i].name);
        }
    }

    printf("==============================\n");
}

/* 示例：构建追溯性数据库 */
void trace_build_example(traceability_db_t *db) {
    memset(db, 0, sizeof(*db));

    /* 添加需求 */
    requirement_t *r = &db->requirements[db->req_count++];
    strncpy(r->id, "REQ-TEMP-001", sizeof(r->id) - 1);
    strncpy(r->category, "功能", sizeof(r->category) - 1);
    strncpy(r->description, "传感器节点应每100ms采集一次温度数据",
            sizeof(r->description) - 1);
    r->is_safety_related = false;

    r = &db->requirements[db->req_count++];
    strncpy(r->id, "REQ-TEMP-002", sizeof(r->id) - 1);
    strncpy(r->category, "安全", sizeof(r->category) - 1);
    strncpy(r->description, "当任何温度超过阈值时，系统应在100ms内发出报警",
            sizeof(r->description) - 1);
    r->is_safety_related = true;

    /* 添加UML元素 */
    uml_element_t *u = &db->uml_elements[db->uml_count++];
    strncpy(u->id, "UML-CLASS-001", sizeof(u->id) - 1);
    strncpy(u->type, "类图", sizeof(u->type) - 1);
    strncpy(u->name, "TemperatureSensor类", sizeof(u->name) - 1);

    u = &db->uml_elements[db->uml_count++];
    strncpy(u->id, "UML-SEQ-001", sizeof(u->id) - 1);
    strncpy(u->type, "序列图", sizeof(u->type) - 1);
    strncpy(u->name, "温度数据采集序列", sizeof(u->name) - 1);

    /* 添加代码模块 */
    code_module_t *c = &db->code_modules[db->code_count++];
    strncpy(c->id, "CODE-MOD-001", sizeof(c->id) - 1);
    strncpy(c->name, "sensor_node.c", sizeof(c->name) - 1);
    strncpy(c->function_name, "sn_sample_all", sizeof(c->function_name) - 1);
    c->start_line = 45;
    c->end_line = 67;

    c = &db->code_modules[db->code_count++];
    strncpy(c->id, "CODE-MOD-002", sizeof(c->id) - 1);
    strncpy(c->name, "aggregator.c", sizeof(c->name) - 1);
    strncpy(c->function_name, "an_check_alarm", sizeof(c->function_name) - 1);
    c->start_line = 120;
    c->end_line = 145;

    /* 添加追溯链接 */
    trace_add_link(db, LINK_REQ_TO_UML, "REQ-TEMP-001", "UML-CLASS-001",
                   "需求REQ-TEMP-001由TemperatureSensor类实现");
    trace_add_link(db, LINK_REQ_TO_UML, "REQ-TEMP-001", "UML-SEQ-001",
                   "需求REQ-TEMP-001的时序由温度数据采集序列图描述");
    trace_add_link(db, LINK_REQ_TO_CODE, "REQ-TEMP-001", "CODE-MOD-001",
                   "需求REQ-TEMP-001的采样逻辑由sn_sample_all实现");
    trace_add_link(db, LINK_UML_TO_CODE, "UML-CLASS-001", "CODE-MOD-001",
                   "TemperatureSensor类映射到sensor_node.c");
    trace_add_link(db, LINK_REQ_TO_CODE, "REQ-TEMP-002", "CODE-MOD-002",
                   "需求REQ-TEMP-002的报警逻辑由an_check_alarm实现");
}
```

### 本章小结

需求工程和UML设计是分布式嵌入式系统开发中不可分割的两个环节。需求工程确保系统做正确的事，UML设计确保系统正确地做事。方法化工程方法强调前置设计、设计评审、可追溯性和迭代细化，这些实践在安全关键系统中尤为重要。UML的四类核心图（类图、序列图、状态机图、部署图）分别从静态结构、动态交互、行为逻辑和物理部署四个维度描述系统。通过代码生成工具，UML模型可以自动转换为C代码框架，减少手工编码错误。可追溯性工具维护需求、UML和代码之间的双向链接，为安全认证提供必要的证据链。