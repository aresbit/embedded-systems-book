# 第41章: SOTIF与边缘案例分析

## 41.1 SOTIF的基本概念与框架

SOTIF（Safety Of The Intended Functionality，预期功能安全）由ISO 21448标准定义，是自动驾驶安全的关键组成部分。它处理的是"功能按照设计运行，但功能本身不足以确保安全"的情况。

### SOTIF与功能安全的区别

**功能安全（ISO 26262）**处理的问题：
- 系统故障（硬件损坏、软件bug）
- 系统没有按照设计运行
- 典型的例子：刹车线断裂、控制器死机

**SOTIF（ISO 21448）**处理的问题：
- 功能不足（functional insufficiency）
- 系统按照设计运行，但设计本身不够好
- 典型的例子：感知算法漏检了行人、规划算法在复杂场景中做出了危险决策

**关键区别**：功能安全处理"做错了什么"（malfunction），SOTIF处理"做得不够好"（insufficient performance）。

### SOTIF的四区模型

SOTIF将运行场景分为四个区域：

**区域1 - 已知安全（Known Safe）**：

系统在这些场景中已经被充分验证是安全的。这些是"正常"场景，系统表现良好。

**区域2 - 已知不安全（Known Unsafe）**：

系统在这些场景中已知会表现不安全。这些场景已在测试或分析中被识别出来，需要改进。

**区域3 - 未知不安全（Unknown Unsafe）**：

系统在这些场景中会表现不安全，但尚未被识别。这是SOTIF关注的核心——发现并消除这些"未知不安全"场景。

**区域4 - 未知安全（Unknown Safe）**：

系统在这些场景中表现安全，但尚未被显式验证。随着测试的进行，这些场景会逐渐变为"已知安全"。

**SOTIF的目标**：

- 将区域2（已知不安全）缩小到零：通过改进系统设计消除已知不安全场景
- 将区域3（未知不安全）缩小到可接受水平：通过验证和确认发现潜在的不安全场景
- 将区域1（已知安全）扩大到覆盖ODD：通过验证和确认积累安全证据

**SOTIF的接受准则**：

残余风险（区域3的大小）必须低于社会可接受水平。ISO 21448的核心观点是：绝对安全是不可能的，但我们可以通过系统化的方法确保残余风险是可接受的。

### 触发条件（Triggering Conditions）

触发条件是使系统行为从安全变为不安全的环境条件或场景参数。SOTIF的核心活动是识别触发条件。

**触发条件的类型**：

**环境触发条件**：
- 强光直射导致摄像头饱和
- 大雨导致激光雷达衰减
- 积雪覆盖车道标记
- 隧道出口的亮度剧变

**场景触发条件**：
- 交叉路口有遮挡的横穿行人
- 高速公路上突然切入的车辆
- 施工区域的异常车道布局
- 紧急车辆（救护车、消防车）的出现

**传感器触发条件**：
- 摄像头镜头被泥浆覆盖
- 激光雷达在多路径反射环境中的幻影
- 雷达在金属护栏前的反射

**算法触发条件**：
- 训练数据中未出现的物体类型
- 多个传感器冲突的融合结果
- 神经网络在分布外输入上的意外行为

```c
/*
 * triggering_condition_detector.c
 * 触发条件检测器
 * 识别可能触发SOTIF相关危险的场景条件
 */
#include <stdio.h>
#include <math.h>
#include <stdbool.h>
#include <string.h>

/* 触发条件类型 */
typedef enum {
    TRIGGER_ENV_LIGHT = 0,      /* 光照相关 */
    TRIGGER_ENV_WEATHER,        /* 天气相关 */
    TRIGGER_ENV_ROAD,           /* 道路相关 */
    TRIGGER_SENSOR_DEGRADE,     /* 传感器退化 */
    TRIGGER_SCENE_COMPLEXITY,   /* 场景复杂度 */
    TRIGGER_OOD_INPUT,          /* 分布外输入 */
    TRIGGER_COUNT
} trigger_type_t;

/* 触发条件 */
typedef struct {
    trigger_type_t type;
    const char *name;
    const char *description;
    bool (*detect)(const void *environment);
    double severity;           /* 0-10 */
    bool triggered;
    uint32_t trigger_count;
} trigger_condition_t;

/* 场景状态 */
typedef struct {
    /* 光照 */
    double ambient_light_lux;
    double light_variance;       /* 光照变化率 */
    bool direct_sunlight;
    bool tunnel_entry;
    bool tunnel_exit;

    /* 天气 */
    double precipitation_rate;   /* 降水率 (mm/h) */
    double visibility_m;
    bool road_wet;
    bool road_snow_covered;

    /* 道路 */
    bool lane_marking_visible;
    double lane_marking_quality; /* 0-1 */
    bool construction_zone;
    bool unusual_road_layout;

    /* 传感器 */
    double camera_contamination; /* 0-1 */
    double lidar_attenuation;    /* dB */
    double radar_noise_floor;    /* dBm */

    /* 场景 */
    int num_nearby_objects;
    double occlusion_ratio;      /* 遮挡比例 */
    bool emergency_vehicle_nearby;
    bool unusual_object_present; /* 长尾场景物体 */
} scene_state_t;

/* 触发条件: 强光直射 */
static bool detect_direct_sunlight(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->direct_sunlight && s->ambient_light_lux > 80000;
}

/* 触发条件: 隧道出口光变 */
static bool detect_tunnel_exit_glare(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->tunnel_exit && s->light_variance > 5000;
}

/* 触发条件: 车道标记不清晰 */
static bool detect_lane_marking_degraded(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->lane_marking_quality < 0.3 ||
           (s->road_snow_covered && !s->lane_marking_visible);
}

/* 触发条件: 摄像头污染 */
static bool detect_camera_contamination(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->camera_contamination > 0.3;
}

/* 触发条件: 高遮挡场景 */
static bool detect_high_occlusion(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->occlusion_ratio > 0.5 && s->num_nearby_objects > 3;
}

/* 触发条件: 异常物体 */
static bool detect_unusual_object(const void *env_ptr) {
    const scene_state_t *s = (const scene_state_t *)env_ptr;
    return s->unusual_object_present;
}

/* 触发条件检测器 */
typedef struct {
    trigger_condition_t conditions[32];
    int condition_count;
    int active_triggers;
    char trigger_log[256];
} trigger_detector_t;

/* 初始化触发条件检测器 */
void trigger_detector_init(trigger_detector_t *td) {
    memset(td, 0, sizeof(trigger_detector_t));

    /* 注册触发条件 */
    trigger_condition_t conds[] = {
        {TRIGGER_ENV_LIGHT, "强光直射", "摄像头因强光饱和",
         detect_direct_sunlight, 6.0},
        {TRIGGER_ENV_LIGHT, "隧道出口眩光", "隧道出口光变导致感知失效",
         detect_tunnel_exit_glare, 7.0},
        {TRIGGER_ENV_ROAD, "车道标记退化", "车道标记不清晰或缺失",
         detect_lane_marking_degraded, 8.0},
        {TRIGGER_SENSOR_DEGRADE, "摄像头污染", "摄像头镜头被泥浆/水覆盖",
         detect_camera_contamination, 7.0},
        {TRIGGER_SCENE_COMPLEXITY, "高遮挡场景", "多物体高遮挡复杂场景",
         detect_high_occlusion, 6.0},
        {TRIGGER_OOD_INPUT, "异常物体", "训练数据中未出现的物体类型",
         detect_unusual_object, 5.0},
    };

    td->condition_count = sizeof(conds) / sizeof(conds[0]);
    memcpy(td->conditions, conds, sizeof(conds));
}

/* 评估触发条件 */
int trigger_detector_evaluate(trigger_detector_t *td,
                               const scene_state_t *scene) {
    td->active_triggers = 0;
    td->trigger_log[0] = '\0';

    for (int i = 0; i < td->condition_count; i++) {
        trigger_condition_t *tc = &td->conditions[i];
        bool triggered = tc->detect(scene);

        if (triggered) {
            tc->triggered = true;
            tc->trigger_count++;
            td->active_triggers++;

            char buf[64];
            snprintf(buf, sizeof(buf), "%s; ", tc->name);
            strncat(td->trigger_log, buf,
                    sizeof(td->trigger_log) - strlen(td->trigger_log) - 1);
        } else {
            tc->triggered = false;
        }
    }

    if (td->active_triggers > 0) {
        printf("触发条件检测: %d个活跃触发条件 - %s\n",
               td->active_triggers, td->trigger_log);
    }

    return td->active_triggers;
}
```

---

## 41.2 边缘案例的识别与分类

边缘案例（Edge Cases）是自动驾驶系统面临的罕见但重要的场景，这些场景可能是安全的，也可能是不安全的。识别和分类边缘案例是SOTIF验证的核心。

### 边缘案例的定义

边缘案例是指那些位于系统正常运行范围边界或之外的场景，其特点是：
- 发生频率低（在"长尾"中）
- 可能对系统性能产生不成比例的影响
- 在常规测试中容易被遗漏

### 边缘案例的分类

**按场景类型分类**：

**基础设施边缘案例**：
- 异常车道配置（如分离式交叉口）
- 非标准交通标志（如临时施工标志）
- 道路标线退化或矛盾
- 环岛、立交桥等复杂布局

**交通参与者边缘案例**：
- 异常行为（如行人突然冲出、车辆逆行驶入）
- 特殊车辆（如超大卡车、马车、自行车群）
- 紧急车辆（救护车、消防车、警车）
- 动物横穿（鹿、狗、鸟类）

**环境边缘案例**：
- 极端天气（暴雨、暴雪、冰雹、沙尘暴）
- 异常光照（逆光、隧道出口、夜间无路灯）
- 路面条件（积水、结冰、油污）

**传感器边缘案例**：
- 传感器部分遮挡（泥浆、积雪、树叶）
- 传感器间冲突（摄像头看到绿灯但雷达检测到障碍物）
- 多路径反射和幻影

**交互边缘案例**：
- 多车博弈（如同时变道到同一车道）
- 社交互动（如行人挥手示意车辆先行）
- 不明确的交通规则（如交警手势与信号灯冲突）

### 边缘案例的来源

**真实世界数据**：
- 自动驾驶车队采集的日志
- 事故数据库（NHTSA、GIDAS、CIDAS）
- 行车记录仪视频
- 保险理赔数据

**专家知识**：
- 驾驶教练和测试驾驶员
- 交通安全研究人员
- 事故调查专家

**结构化生成**：
- 参数空间遍历
- 组合测试
- 基于本体的场景生成

**对抗性生成**：
- 基于搜索的测试（遗传算法、贝叶斯优化）
- 对抗性学习
- 强化学习生成对抗场景

```c
/*
 * edge_case_generator.c
 * 边缘案例生成器
 * 通过参数化场景生成边缘案例
 */
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <math.h>
#include <string.h>

/* 场景参数 */
typedef struct {
    /* 自车参数 */
    double ego_speed;              /* 自车速度 (m/s) */
    double ego_lane_position;      /* 车道位置 (0-1, 居中=0.5) */

    /* 道路参数 */
    double road_curvature;         /* 道路曲率 (1/m) */
    int    num_lanes;              /* 车道数 */
    double lane_width;             /* 车道宽度 (m) */
    bool   intersection;           /* 是否路口 */
    int    intersection_type;      /* 0:十字 1:T型 2:环岛 */

    /* 其他道路使用者 */
    int    num_other_actors;       /* 其他道路使用者数量 */
    double other_actor_speed[10];  /* 速度 */
    double other_actor_dist[10];   /* 距离 */
    double other_actor_angle[10];  /* 相对角度 */
    int    other_actor_type[10];   /* 0:车 1:行人 2:自行车 3:动物 */

    /* 环境参数 */
    double precipitation;          /* 降水强度 (mm/h) */
    double visibility;             /* 能见度 (m) */
    double ambient_light;          /* 环境光照 (lux) */
    bool   nighttime;              /* 是否夜间 */

    /* 场景ID */
    uint32_t scenario_id;
} scenario_params_t;

/* 边缘案例类型 */
typedef enum {
    EDGE_NONE = 0,
    EDGE_HIGH_SPEED_NEAR_MISS,
    EDGE_LOW_VISIBILITY_PEDESTRIAN,
    EDGE_CURVED_ROAD_OCCLUSION,
    EDGE_INTERSECTION_CROSS_TRAFFIC,
    EDGE_SUDDEN_CUT_IN,
    EDGE_EMERGENCY_VEHICLE,
    EDGE_ANIMAL_CROSSING,
    EDGE_CONSTRUCTION_ZONE
} edge_case_type_t;

/* 边缘案例描述 */
typedef struct {
    edge_case_type_t type;
    scenario_params_t params;
    char description[128];
    double severity_score;       /* 0-10 */
    double rarity_score;         /* 0-10 (10=极罕见) */
    bool is_safety_critical;
} edge_case_t;

/* 生成高速近距离错车场景 */
static edge_case_t generate_high_speed_near_miss(uint32_t id) {
    edge_case_t ec = {0};
    ec.type = EDGE_HIGH_SPEED_NEAR_MISS;
    ec.params.scenario_id = id;
    ec.params.ego_speed = 30.0 + (double)rand() / RAND_MAX * 10.0;
    ec.params.num_other_actors = 1;
    ec.params.other_actor_speed[0] = ec.params.ego_speed +
        ((double)rand() / RAND_MAX - 0.5) * 5.0;
    ec.params.other_actor_dist[0] = 2.0 + (double)rand() / RAND_MAX * 8.0;
    ec.params.other_actor_angle[0] = (double)rand() / RAND_MAX * 0.1;
    ec.params.other_actor_type[0] = 0;
    ec.params.road_curvature = 0.0;
    ec.severity_score = 8.0 + (double)rand() / RAND_MAX * 2.0;
    ec.rarity_score = 7.0;
    snprintf(ec.description, sizeof(ec.description),
             "高速近距离错车: v=%.1fm/s, dist=%.1fm",
             ec.params.ego_speed, ec.params.other_actor_dist[0]);
    return ec;
}

/* 生成低能见度行人场景 */
static edge_case_t generate_low_visibility_pedestrian(uint32_t id) {
    edge_case_t ec = {0};
    ec.type = EDGE_LOW_VISIBILITY_PEDESTRIAN;
    ec.params.scenario_id = id;
    ec.params.ego_speed = 10.0 + (double)rand() / RAND_MAX * 15.0;
    ec.params.visibility = 10.0 + (double)rand() / RAND_MAX * 50.0;
    ec.params.ambient_light = (double)rand() / RAND_MAX * 100.0;
    ec.params.nighttime = (ec.params.ambient_light < 50.0);
    ec.params.num_other_actors = 1;
    ec.params.other_actor_type[0] = 1;  /* 行人 */
    ec.params.other_actor_dist[0] = 5.0 + (double)rand() / RAND_MAX * 20.0;
    ec.params.other_actor_speed[0] = 1.0 + (double)rand() / RAND_MAX * 2.0;
    ec.params.other_actor_angle[0] = -0.5 + (double)rand() / RAND_MAX * 1.0;
    ec.severity_score = 9.0;
    ec.rarity_score = 6.0;
    snprintf(ec.description, sizeof(ec.description),
             "低能见度行人: vis=%.0fm, dist=%.1fm, 夜间=%d",
             ec.params.visibility, ec.params.other_actor_dist[0],
             ec.params.nighttime);
    return ec;
}

/* 生成弯道遮挡场景 */
static edge_case_t generate_curved_road_occlusion(uint32_t id) {
    edge_case_t ec = {0};
    ec.type = EDGE_CURVED_ROAD_OCCLUSION;
    ec.params.scenario_id = id;
    ec.params.ego_speed = 15.0 + (double)rand() / RAND_MAX * 20.0;
    ec.params.road_curvature = 0.001 + (double)rand() / RAND_MAX * 0.01;
    ec.params.num_other_actors = 1;
    ec.params.other_actor_type[0] = 0;
    ec.params.other_actor_speed[0] = 0.0;  /* 静止 */
    ec.params.other_actor_dist[0] = 20.0 + (double)rand() / RAND_MAX * 30.0;
    ec.params.other_actor_angle[0] = 0.0;
    ec.severity_score = 8.0;
    ec.rarity_score = 5.0;
    snprintf(ec.description, sizeof(ec.description),
             "弯道遮挡: 曲率=%.4f, v=%.1fm/s, 静止障碍物@%.1fm",
             ec.params.road_curvature, ec.params.ego_speed,
             ec.params.other_actor_dist[0]);
    return ec;
}

/* 边缘案例批量生成器 */
typedef struct {
    edge_case_t cases[256];
    int case_count;
    uint32_t id_counter;
} edge_case_generator_t;

/* 批量生成边缘案例 */
void edge_case_generate_batch(edge_case_generator_t *gen,
                               int num_cases) {
    for (int i = 0; i < num_cases && gen->case_count < 256; i++) {
        edge_case_t ec;
        uint32_t id = gen->id_counter++;

        /* 根据类型分布生成 */
        double roll = (double)rand() / RAND_MAX;
        if (roll < 0.35) {
            ec = generate_high_speed_near_miss(id);
        } else if (roll < 0.65) {
            ec = generate_low_visibility_pedestrian(id);
        } else {
            ec = generate_curved_road_occlusion(id);
        }

        gen->cases[gen->case_count++] = ec;
    }

    printf("生成了%d个边缘案例\n", num_cases);
}

/* 打印边缘案例统计 */
void edge_case_print_stats(const edge_case_generator_t *gen) {
    printf("===== 边缘案例统计 =====\n");
    printf("总案例数: %d\n", gen->case_count);

    double avg_severity = 0.0, avg_rarity = 0.0;
    for (int i = 0; i < gen->case_count; i++) {
        avg_severity += gen->cases[i].severity_score;
        avg_rarity += gen->cases[i].rarity_score;
    }
    avg_severity /= gen->case_count;
    avg_rarity /= gen->case_count;

    printf("平均严重度: %.1f\n", avg_severity);
    printf("平均稀有度: %.1f\n", avg_rarity);
    printf("安全关键案例: %d\n",
           (int)(avg_severity >= 7.0 ? gen->case_count * 0.3 : 0));
}
```

---

## 41.3 场景数据库与测试策略

场景数据库是SOTIF验证的基础设施，它收集、存储和管理各种驾驶场景，用于系统开发、验证和持续改进。

### 场景数据库的结构

**场景表示**：

场景可以用不同抽象层次表示：

**功能场景（Functional Scenario）**：自然语言描述。如"在高速公路上，前车突然刹车"。

**逻辑场景（Logical Scenario）**：参数化描述，参数用范围表示。如"自车速度[20, 35] m/s，前车距离[10, 50] m，前车减速度[3, 8] m/s^2"。

**具体场景（Concrete Scenario）**：参数全部取具体值。如"自车速度30 m/s，前车距离25 m，前车减速度6 m/s^2"。

**场景数据库的内容**：

1. **场景描述**：功能、逻辑、具体三级表示
2. **场景来源**：真实数据、仿真生成、事故报告
3. **场景参数**：所有可调参数及取值范围
4. **场景标签**：分类标签（如"高速"、"夜间"、"雨天"、"切入"）
5. **场景重要性**：危险程度、罕见程度、优先级
6. **测试结果**：系统在场景中的表现、安全指标

### 场景数据库的构建

**数据来源**：

- **自然驾驶数据（NDS）**：从真实驾驶员收集的日常驾驶数据，代表"正常"场景分布
- **事故数据库**：NHTSA的CDS（Crashworthiness Data System）、GIDAS（German In-Depth Accident Study）、CIDAS（China In-Depth Accident Study）
- **车队数据**：自动驾驶车队采集的日志，包括脱离（disengagement）和关键干预（critical intervention）
- **仿真生成**：通过参数变化和场景合成生成的场景

**场景聚类与标注**：

- 使用无监督学习方法将相似场景聚类
- 标注场景的关键特征（危险程度、发生频率、对系统性能的影响）
- 识别场景中的触发条件

### 基于场景的测试策略

**场景选择**：

测试资源有限，需要选择最有价值的场景：

1. **基于覆盖率的场景选择**：选择覆盖参数空间不同区域的场景
2. **基于风险的选择**：优先测试高风险场景
3. **基于不确定性的选择**：优先测试系统行为不确定的场景
4. **基于多样性的选择**：选择彼此差异大的场景

**测试执行**：

- 仿真测试：在仿真器中运行场景，评估系统行为
- 封闭场地测试：在测试场中复现场景
- 公共道路测试：在真实道路上运行，收集场景数据

**"长尾"问题**：

"长尾"是指驾驶场景中，一小部分常见场景占据了大部分驾驶时间，而有大量罕见场景（长尾）每种只出现极少次数。挑战在于：长尾中的场景数量巨大，但每个场景的出现频率极低。

**处理长尾的策略**：

1. 使用仿真生成罕见场景
2. 利用事故数据优先覆盖高危险场景
3. 基于场景参数敏感性分析，识别"代表性"场景
4. 在部署后持续收集和添加新场景

```c
/*
 * scenario_database.c
 * 场景数据库系统
 * 存储、查询和管理驾驶场景
 */
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

/* 场景抽象级别 */
typedef enum {
    SCENARIO_FUNCTIONAL = 0,  /* 功能场景 */
    SCENARIO_LOGICAL,         /* 逻辑场景 */
    SCENARIO_CONCRETE         /* 具体场景 */
} scenario_level_t;

/* 场景来源 */
typedef enum {
    SOURCE_REAL_WORLD = 0,
    SOURCE_ACCIDENT_DB,
    SOURCE_FLEET_DATA,
    SOURCE_SIMULATION,
    SOURCE_EXPERT,
    SOURCE_ADVERSARIAL
} scenario_source_t;

/* 场景记录 */
typedef struct {
    uint32_t id;
    char name[64];
    scenario_level_t level;
    scenario_source_t source;

    /* 分类标签 */
    char road_type[16];         /* highway, urban, rural, parking */
    char weather[16];           /* clear, rain, snow, fog */
    char time_of_day[16];       /* day, night, dawn, dusk */
    char maneuver[32];          /* lane_keep, lane_change, turn, merge */

    /* 场景参数（JSON序列化） */
    char params_json[1024];

    /* 风险评估 */
    double risk_score;          /* 0-10 */
    double frequency_score;     /* 0-10 (10=极常见) */
    double severity_score;      /* 0-10 */

    /* 测试结果 */
    bool tested;
    int test_count;
    int failure_count;
    double avg_safety_score;    /* 平均安全评分 */

    /* 元数据 */
    uint32_t timestamp;
    char version[8];
} scenario_record_t;

/* 场景数据库 */
typedef struct {
    scenario_record_t *scenarios;
    uint32_t capacity;
    uint32_t count;
    char db_name[64];
} scenario_database_t;

/* 初始化场景数据库 */
void scenario_db_init(scenario_database_t *db, const char *name,
                       uint32_t capacity) {
    db->scenarios = (scenario_record_t *)calloc(
        capacity, sizeof(scenario_record_t));
    db->capacity = capacity;
    db->count = 0;
    strncpy(db->name, name, 63);
}

/* 添加场景 */
int scenario_db_add(scenario_database_t *db,
                     const scenario_record_t *scenario) {
    if (db->count >= db->capacity) return -1;
    memcpy(&db->scenarios[db->count], scenario,
           sizeof(scenario_record_t));
    db->scenarios[db->count].id = db->count;
    db->count++;
    return db->count - 1;
}

/* 查询场景 - 按标签 */
int scenario_db_query_by_tag(const scenario_database_t *db,
                              const char *road_type,
                              const char *weather,
                              scenario_record_t *results,
                              int max_results) {
    int found = 0;
    for (uint32_t i = 0; i < db->count && found < max_results; i++) {
        const scenario_record_t *sr = &db->scenarios[i];
        if ((road_type == NULL ||
             strcmp(sr->road_type, road_type) == 0) &&
            (weather == NULL ||
             strcmp(sr->weather, weather) == 0)) {
            memcpy(&results[found], sr, sizeof(scenario_record_t));
            found++;
        }
    }
    return found;
}

/* 查询场景 - 按风险等级 */
int scenario_db_query_by_risk(const scenario_database_t *db,
                               double min_risk, double min_severity,
                               scenario_record_t *results,
                               int max_results) {
    int found = 0;
    for (uint32_t i = 0; i < db->count && found < max_results; i++) {
        const scenario_record_t *sr = &db->scenarios[i];
        if (sr->risk_score >= min_risk &&
            sr->severity_score >= min_severity) {
            memcpy(&results[found], sr, sizeof(scenario_record_t));
            found++;
        }
    }
    return found;
}

/* 获取未测试的场景 */
int scenario_db_get_untested(const scenario_database_t *db,
                              scenario_record_t *results,
                              int max_results) {
    int found = 0;
    for (uint32_t i = 0; i < db->count && found < max_results; i++) {
        if (!db->scenarios[i].tested) {
            memcpy(&results[found], &db->scenarios[i],
                   sizeof(scenario_record_t));
            found++;
        }
    }
    return found;
}

/* 场景数据库统计 */
void scenario_db_stats(const scenario_database_t *db) {
    printf("===== 场景数据库: %s =====\n", db->name);
    printf("总场景数: %u\n", db->count);

    int tested = 0, failed = 0;
    double avg_risk = 0.0;
    for (uint32_t i = 0; i < db->count; i++) {
        if (db->scenarios[i].tested) tested++;
        if (db->scenarios[i].failure_count > 0) failed++;
        avg_risk += db->scenarios[i].risk_score;
    }
    avg_risk /= (db->count > 0 ? db->count : 1);

    printf("已测试: %d (%.1f%%)\n", tested,
           100.0 * tested / (db->count > 0 ? db->count : 1));
    printf("失败场景: %d\n", failed);
    printf("平均风险评分: %.1f\n", avg_risk);
}
```

---

## 41.4 SOTIF验证与确认策略

SOTIF的验证和确认（V&V）需要综合运用多种方法，从分析到仿真到测试，以确保系统在ODD内足够安全。

### 验证与确认的区别

**验证（Verification）**："我们是否正确地构建了系统？"检查系统是否满足规格说明。包含：
- 需求验证
- 设计验证
- 实现验证

**确认（Validation）**："我们是否构建了正确的系统？"检查系统是否满足用户需求和安全目标。包含：
- 场景确认
- 安全目标确认
- ODD确认

### SOTIF验证方法

**分析（Analysis）**：

- 危险分析和风险评估（HARA）
- 场景分析
- 触发条件分析
- 功能不足分析
- 传感器性能分析

**仿真（Simulation）**：

- 模型在环（MIL）：在仿真环境中测试模型
- 软件在环（SIL）：将实际软件集成到仿真中
- 硬件在环（HIL）：将实际硬件集成到仿真中
- 车辆在环（VIL）：将实际车辆置于仿真环境中

**测试（Testing）**：

- 封闭场地测试：在测试场中复现特定场景
- 公共道路测试：在真实道路上运行
- 验收测试：在特定ODD中进行全面的安全评估

### SOTIF的持续改进

SOTIF不是一次性的活动，而是持续的过程：

1. **初始评估**：识别已知不安全场景，评估当前残余风险
2. **改进设计**：更新系统以消除已知不安全场景
3. **验证改进**：测试改进是否有效，同时检查是否引入了新问题
4. **重评估**：更新SOTIF评估，识别新的不安全场景
5. **部署监控**：在实际运行中监控触发条件和边缘案例
6. **反馈循环**：将部署中发现的场景反馈到数据库，改进设计

```c
/*
 * sotif_analysis_tool.c
 * SOTIF分析工具
 * 实现四区模型分析和风险评估
 */
#include <stdio.h>
#include <math.h>
#include <stdbool.h>
#include <string.h>

/* SOTIF四区 */
typedef enum {
    ZONE_KNOWN_SAFE = 0,
    ZONE_KNOWN_UNSAFE,
    ZONE_UNKNOWN_UNSAFE,
    ZONE_UNKNOWN_SAFE
} sotif_zone_t;

/* SOTIF场景 */
typedef struct {
    uint32_t id;
    char description[128];
    sotif_zone_t zone;
    double risk_level;           /* 风险等级 0-10 */
    double confidence;           /* 分类置信度 0-1 */
    bool mitigation_exists;      /* 是否有缓解措施 */
    bool verified;               /* 是否已验证 */
    uint32_t occurrence_count;   /* 发生次数 */
    uint32_t test_count;         /* 测试次数 */
    uint32_t failure_count;      /* 失败次数 */
} sotif_scenario_t;

/* SOTIF分析器 */
typedef struct {
    sotif_scenario_t scenarios[512];
    uint32_t scenario_count;

    /* 四区统计 */
    uint32_t zone_counts[4];
    double zone_risk_sums[4];

    /* 总体指标 */
    double total_residual_risk;
    double acceptable_risk_threshold;
    bool sotif_acceptable;
} sotif_analyzer_t;

/* 初始化SOTIF分析器 */
void sotif_analyzer_init(sotif_analyzer_t *sa,
                          double acceptable_risk) {
    memset(sa, 0, sizeof(sotif_analyzer_t));
    sa->acceptable_risk_threshold = acceptable_risk;
}

/* 添加场景 */
void sotif_add_scenario(sotif_analyzer_t *sa,
                         const char *description,
                         sotif_zone_t zone, double risk) {
    if (sa->scenario_count >= 512) return;

    sotif_scenario_t *sc = &sa->scenarios[sa->scenario_count];
    sc->id = sa->scenario_count;
    strncpy(sc->description, description, 127);
    sc->zone = zone;
    sc->risk_level = risk;
    sc->confidence = 0.5;
    sc->mitigation_exists = false;
    sc->verified = false;
    sa->scenario_count++;
}

/* 更新四区分类 */
void sotif_update_zones(sotif_analyzer_t *sa) {
    memset(sa->zone_counts, 0, sizeof(sa->zone_counts));
    memset(sa->zone_risk_sums, 0, sizeof(sa->zone_risk_sums));

    for (uint32_t i = 0; i < sa->scenario_count; i++) {
        sotif_scenario_t *sc = &sa->scenarios[i];
        sa->zone_counts[sc->zone]++;
        sa->zone_risk_sums[sc->zone] += sc->risk_level;
    }

    /* 计算残余风险 */
    /* 已知不安全且未缓解 + 未知不安全 */
    double residual = 0.0;
    for (uint32_t i = 0; i < sa->scenario_count; i++) {
        sotif_scenario_t *sc = &sa->scenarios[i];
        if (sc->zone == ZONE_KNOWN_UNSAFE && !sc->mitigation_exists) {
            residual += sc->risk_level * sc->confidence;
        } else if (sc->zone == ZONE_UNKNOWN_UNSAFE) {
            residual += sc->risk_level * (1.0 - sc->confidence);
        }
    }

    sa->total_residual_risk = residual;
    sa->sotif_acceptable =
        (residual <= sa->acceptable_risk_threshold);
}

/* 场景从已知不安全迁移到已知安全 */
void sotif_migrate_scenario(sotif_analyzer_t *sa, uint32_t id,
                             bool mitigated) {
    if (id >= sa->scenario_count) return;

    sotif_scenario_t *sc = &sa->scenarios[id];
    if (sc->zone == ZONE_KNOWN_UNSAFE && mitigated) {
        sc->mitigation_exists = true;
        sc->zone = ZONE_KNOWN_SAFE;
        sc->verified = true;
        printf("场景%u: 已知不安全 -> 已知安全 (已缓解)\n", id);
    }
}

/* 打印SOTIF分析报告 */
void sotif_print_report(const sotif_analyzer_t *sa) {
    printf("===== SOTIF分析报告 =====\n");
    printf("场景总数: %u\n", sa->scenario_count);

    const char *zone_names[] = {
        "已知安全", "已知不安全", "未知不安全", "未知安全"
    };

    for (int z = 0; z < 4; z++) {
        printf("区域%d (%s): %u个场景, 平均风险=%.1f\n",
               z+1, zone_names[z], sa->zone_counts[z],
               sa->zone_counts[z] > 0 ?
               sa->zone_risk_sums[z] / sa->zone_counts[z] : 0.0);
    }

    printf("\n残余风险: %.2f (阈值: %.2f)\n",
           sa->total_residual_risk,
           sa->acceptable_risk_threshold);
    printf("SOTIF可接受: %s\n",
           sa->sotif_acceptable ? "是" : "否");

    /* 建议 */
    if (sa->zone_counts[ZONE_KNOWN_UNSAFE] > 0) {
        printf("\n建议: 仍有%u个已知不安全场景需要缓解\n",
               sa->zone_counts[ZONE_KNOWN_UNSAFE]);
    }
    if (sa->zone_counts[ZONE_UNKNOWN_UNSAFE] > 0) {
        printf("建议: 仍有%u个未知不安全场景，需要更多验证\n",
               sa->zone_counts[ZONE_UNKNOWN_UNSAFE]);
    }
    if (!sa->sotif_acceptable) {
        printf("建议: 残余风险超过可接受阈值，需要进一步改进\n");
    }
}

/* 发现未知不安全场景（通过测试或分析） */
void sotif_discover_unsafe(sotif_analyzer_t *sa,
                            const char *description,
                            double risk) {
    /* 从未知不安全迁移到已知不安全 */
    sotif_add_scenario(sa, description, ZONE_KNOWN_UNSAFE, risk);
    sa->scenarios[sa->scenario_count - 1].confidence = 0.9;

    printf("SOTIF发现: 新不安全场景 - %s (风险=%.1f)\n",
           description, risk);
}
```

---

## 41.5 SOTIF的工程实践与未来发展

### SOTIF实施的挑战

**场景空间的无限性**：

驾驶场景的组合空间是无限的。即使参数化，参数的数量和取值范围也使得完全覆盖不可能。应对策略是使用基于风险的方法，优先覆盖高风险场景。

**安全与性能的权衡**：

增加安全裕度（如更保守的驾驶策略）可能降低系统性能和用户接受度。例如：过于保守的感知系统会产生大量假阳性，导致不必要的急刹车，降低乘坐舒适性甚至引发追尾。

**仿真与现实的差距（Sim-to-Real Gap）**：

仿真测试结果与真实世界性能之间的差距。仿真器中的传感器模型、物理模型、行为模型都不完美。这需要：
- 仿真保真度评估
- 关键场景的真实世界验证
- 持续改进仿真模型

**数据偏差**：

训练和测试数据可能存在偏差，导致某些场景（如特定地区、特定天气）被过度或不足代表。需要：
- 数据多样性分析
- 子群性能评估
- 数据平衡策略

### 行业实践

**Waymo的安全方法论**：

- 分层安全架构：感知、行为预测、规划均有独立的安全层
- 广泛的仿真测试：每天进行数百万英里的仿真测试
- 结构化测试：在封闭测试场中复现关键场景
- 安全案例：构建系统化的安全论据

**Mobileye的RSS（Responsibility-Sensitive Safety）**：

- 形式化定义安全驾驶的规则
- 基于常识性的安全假设（如"不要撞到前面的车"）
- 可验证的安全保证
- 独立于感知系统的安全层

**NVIDIA的安全架构**：

- 多样化的冗余（不同的传感器、不同的算法）
- 运行时安全监控
- 确定性安全控制器

### 未来方向

**形式化SOTIF**：将SOTIF的定性分析转化为定量、可计算的形式，使用形式化方法验证安全属性。

**自动化场景生成**：使用AI自动生成覆盖面更广、更具挑战性的场景，减少对人工专家知识的依赖。

**持续SOTIF**：部署后的持续监控和自动化的SOTIF更新，使系统能够适应新出现的场景和触发条件。

**标准化演进**：SOTIF标准（ISO 21448）仍在演进中，未来版本将包含更具体的验收标准、更详细的验证方法、更明确的场景覆盖要求。

### 本章小结

SOTIF（预期功能安全）填补了传统功能安全（ISO 26262）的空白，处理"系统按照设计运行但功能不足"的安全问题。四区模型（已知安全、已知不安全、未知不安全、未知安全）提供了SOTIF分析的框架，其目标是缩小已知不安全和未知不安全区域，扩大已知安全区域。触发条件是SOTIF的核心概念，它们是使系统从安全行为变为不安全行为的环境条件或场景参数。边缘案例是位于"长尾"中的罕见但重要的场景，系统化的方法（场景数据库、参数化场景生成、基于搜索的测试）是发现边缘案例的关键。场景数据库作为SOTIF验证的基础设施，收集、管理不同抽象层次（功能、逻辑、具体）的场景。SOTIF验证需要综合运用分析、仿真和测试方法，是一个持续的过程而非一次性活动。最终，SOTIF的目标不是消除所有风险（这是不可能的），而是将残余风险降低到社会可接受的水平——一个需要工程判断、统计论证和持续努力才能实现的目标。

---

**章节导航**: [上一章：第40章 验证机器学习系统](ch40_验证机器学习系统.md) | [下一章：第42章](ch42_待定.md)