# 第47章: 具身AI安全

## 47.1 具身AI与物理世界交互

具身人工智能（Embodied AI）是指能够通过物理身体与环境交互的AI系统，其最典型的代表是机器人。Koopman教授在其"Embodied AI Safety"主题演讲中指出，具身AI的安全挑战比纯软件AI或自动驾驶更为复杂，因为物理交互引入了不可逆的后果。

### 具身AI的定义

具身AI与传统AI的关键区别在于：
- 传统AI：输入数据，输出决策，不直接改变物理世界
- 具身AI：通过传感器感知物理世界，通过执行器改变物理世界，其行为后果是物理的、不可逆的

### 具身AI安全的特殊挑战

**1. 物理不可逆性**：当机器人执行一个错误动作时，后果是物理的、不可撤销的。软件可以回滚，但物理世界不能。

**2. 接触力安全**：机器人施加的力可能直接伤害人类。力的控制需要精确且可靠的硬件和软件保障。

**3. 环境不可预测性**：物理环境充满了不确定性——光照变化、遮挡、动态物体、不规则地形等。与虚拟环境不同，物理环境不能被完全建模。

**4. 人类近距离交互**：许多具身AI系统设计为与人类近距离协作，增加了安全风险。

**5. 多模态感知**：机器人需要整合视觉、触觉、力觉、听觉等多种感知模态，每种模态都有其独特的故障模式。

### 安全关键属性

Koopman教授提出了具身AI安全的四个关键属性：

**1. 可预测性（Predictability）**：机器人的行为应该是可预测的，特别是在与人类交互时。

**2. 可约束性（Containability）**：机器人的运动范围、速度和力量应该被约束在安全范围内。

**3. 可恢复性（Recoverability）**：在发生故障后，机器人应该能够安全地进入恢复状态。

**4. 可解释性（Explainability）**：机器人的行为应该能够被人类理解和预测。

```c
/*
 * embodied_ai_safety.h
 * 具身AI运行时安全监控器
 */
#ifndef EMBODIED_AI_SAFETY_H
#define EMBODIED_AI_SAFETY_H

#include <stdint.h>
#include <stdbool.h>
#include <math.h>

/* 机器人状态 */
typedef struct {
    double joint_positions[7];    /* 关节位置 (rad) */
    double joint_velocities[7];   /* 关节速度 (rad/s) */
    double joint_torques[7];      /* 关节力矩 (Nm) */
    double end_effector_pose[6];  /* 末端执行器位姿 (x,y,z,r,p,y) */
    double end_effector_velocity[6]; /* 末端速度 */
    double end_effector_force[6];    /* 末端力/力矩 */
    double base_velocity[3];      /* 基座速度 (如果移动) */
    double power_consumption_w;   /* 功耗 */
    double temperature_c;         /* 温度 */
    uint8_t num_joints;           /* 关节数量 */
} robot_state_t;

/* 安全约束 */
typedef struct {
    /* 关节约束 */
    double joint_position_limits_min[7];  /* 关节位置下限 */
    double joint_position_limits_max[7];  /* 关节位置上限 */
    double joint_velocity_limits[7];      /* 关节速度上限 */
    double joint_torque_limits[7];        /* 关节力矩上限 */

    /* 笛卡尔约束 */
    double max_end_effector_speed;        /* 最大末端速度 */
    double max_end_effector_force;        /* 最大末端力 */
    double max_workspace_radius;          /* 最大工作空间半径 */

    /* 安全区域 */
    double safety_zone_radius;            /* 安全区域半径 */
    double critical_zone_radius;          /* 关键区域半径 */

    /* 功率和温度 */
    double max_power_consumption_w;       /* 最大功耗 */
    double max_temperature_c;             /* 最大温度 */

    /* 碰撞检测 */
    double collision_force_threshold;     /* 碰撞力阈值 */
    double collision_torque_threshold;    /* 碰撞力矩阈值 */
} safety_constraints_t;

/* 运行时安全监控器 */
typedef struct {
    safety_constraints_t constraints;     /* 安全约束 */
    robot_state_t current_state;          /* 当前状态 */
    robot_state_t previous_state;         /* 前一状态 */
    bool is_safe;                         /* 当前是否安全 */
    uint8_t violation_flags;              /* 违规标志位 */
    uint32_t safety_check_count;          /* 安全检查计数 */
    uint32_t violation_count;             /* 违规计数 */
    uint32_t emergency_stop_count;        /* 急停计数 */
    double last_safety_check_time_us;     /* 上次检查时间 */
} runtime_safety_monitor_t;

/* 违规标志位 */
#define VIOLATION_JOINT_POSITION   (1 << 0)
#define VIOLATION_JOINT_VELOCITY   (1 << 1)
#define VIOLATION_JOINT_TORQUE     (1 << 2)
#define VIOLATION_END_EFF_SPEED    (1 << 3)
#define VIOLATION_END_EFF_FORCE    (1 << 4)
#define VIOLATION_WORKSPACE        (1 << 5)
#define VIOLATION_COLLISION        (1 << 6)
#define VIOLATION_POWER            (1 << 7)

/* 初始化运行时安全监控器 */
void runtime_safety_monitor_init(runtime_safety_monitor_t *monitor,
                                  const safety_constraints_t *constraints) {
    memset(monitor, 0, sizeof(*monitor));
    monitor->constraints = *constraints;
    monitor->is_safe = true;
}

/* 检查关节位置约束 */
bool check_joint_positions(const runtime_safety_monitor_t *monitor) {
    for (int i = 0; i < monitor->current_state.num_joints; i++) {
        if (monitor->current_state.joint_positions[i] <
            monitor->constraints.joint_position_limits_min[i]) {
            return false;
        }
        if (monitor->current_state.joint_positions[i] >
            monitor->constraints.joint_position_limits_max[i]) {
            return false;
        }
    }
    return true;
}

/* 检查关节速度约束 */
bool check_joint_velocities(const runtime_safety_monitor_t *monitor) {
    for (int i = 0; i < monitor->current_state.num_joints; i++) {
        if (fabs(monitor->current_state.joint_velocities[i]) >
            monitor->constraints.joint_velocity_limits[i]) {
            return false;
        }
    }
    return true;
}

/* 检查关节力矩约束 */
bool check_joint_torques(const runtime_safety_monitor_t *monitor) {
    for (int i = 0; i < monitor->current_state.num_joints; i++) {
        if (fabs(monitor->current_state.joint_torques[i]) >
            monitor->constraints.joint_torque_limits[i]) {
            return false;
        }
    }
    return true;
}

/* 检查末端执行器速度 */
bool check_end_effector_speed(const runtime_safety_monitor_t *monitor) {
    double speed = 0.0;
    for (int i = 0; i < 3; i++) {
        speed += monitor->current_state.end_effector_velocity[i] *
                 monitor->current_state.end_effector_velocity[i];
    }
    speed = sqrt(speed);
    return speed <= monitor->constraints.max_end_effector_speed;
}

/* 检查末端执行器力 */
bool check_end_effector_force(const runtime_safety_monitor_t *monitor) {
    double force = 0.0;
    for (int i = 0; i < 3; i++) {
        force += monitor->current_state.end_effector_force[i] *
                 monitor->current_state.end_effector_force[i];
    }
    force = sqrt(force);
    return force <= monitor->constraints.max_end_effector_force;
}

/* 检查碰撞 */
bool check_collision(const runtime_safety_monitor_t *monitor) {
    /* 检查力矩突增 */
    for (int i = 0; i < monitor->current_state.num_joints; i++) {
        double torque_diff = fabs(
            monitor->current_state.joint_torques[i] -
            monitor->previous_state.joint_torques[i]);
        if (torque_diff > monitor->constraints.collision_torque_threshold) {
            return false;
        }
    }
    return true;
}

/* 综合安全检查 */
uint8_t runtime_safety_check(runtime_safety_monitor_t *monitor,
                              const robot_state_t *state) {
    monitor->previous_state = monitor->current_state;
    monitor->current_state = *state;
    monitor->safety_check_count++;

    uint8_t violations = 0;

    if (!check_joint_positions(monitor)) {
        violations |= VIOLATION_JOINT_POSITION;
    }
    if (!check_joint_velocities(monitor)) {
        violations |= VIOLATION_JOINT_VELOCITY;
    }
    if (!check_joint_torques(monitor)) {
        violations |= VIOLATION_JOINT_TORQUE;
    }
    if (!check_end_effector_speed(monitor)) {
        violations |= VIOLATION_END_EFF_SPEED;
    }
    if (!check_end_effector_force(monitor)) {
        violations |= VIOLATION_END_EFF_FORCE;
    }
    if (!check_collision(monitor)) {
        violations |= VIOLATION_COLLISION;
    }

    monitor->violation_flags = violations;
    monitor->is_safe = (violations == 0);

    if (!monitor->is_safe) {
        monitor->violation_count++;
    }

    return violations;
}

/* 触发紧急停止 */
void runtime_safety_emergency_stop(runtime_safety_monitor_t *monitor) {
    monitor->emergency_stop_count++;
    monitor->is_safe = false;

    /* 发送停止指令到所有关节 */
    /* 切断动力 */
    /* 激活制动器 */
}

/* 生成安全报告 */
void runtime_safety_report(const runtime_safety_monitor_t *monitor) {
    const char *violation_names[] = {
        "Joint Position", "Joint Velocity", "Joint Torque",
        "End Effector Speed", "End Effector Force",
        "Workspace", "Collision", "Power"
    };

    printf("=== Runtime Safety Monitor ===\n");
    printf("Safety Checks: %u\n", monitor->safety_check_count);
    printf("Violations:    %u\n", monitor->violation_count);
    printf("E-Stops:       %u\n", monitor->emergency_stop_count);
    printf("Current Safe:  %s\n", monitor->is_safe ? "YES" : "NO");

    if (monitor->violation_flags != 0) {
        printf("Active Violations:\n");
        for (int i = 0; i < 8; i++) {
            if (monitor->violation_flags & (1 << i)) {
                printf("  - %s\n", violation_names[i]);
            }
        }
    }
    printf("==============================\n");
}

#endif /* EMBODIED_AI_SAFETY_H */
```

## 47.2 安全探索与仿真到真实

### 安全探索

机器人学习通常需要大量的试错（探索）来发现最优策略。然而，在物理世界中，错误的探索可能造成不可逆的损害。Koopman教授提出了安全探索（Safe Exploration）的概念，确保学习过程本身不会造成危险。

安全探索的常用策略：

**1. 约束探索空间**：在训练初期，限制机器人的运动范围、速度和力量。随着策略的改进，逐步放宽约束。

**2. 虚拟安全屏障**：在仿真中设置虚拟安全屏障，防止机器人进入危险区域。这些屏障在策略被证明安全后逐步移除。

**3. 人类监督**：在训练早期，由人类监督员监控机器人行为，并在必要时干预。

**4. 安全回退策略**：始终有一个安全的回退策略（通常是回到安全位置或停止），当主策略输出不安全指令时自动激活。

### 仿真到真实的安全差距

仿真到真实（Sim-to-Real）转移是机器人学习中的核心挑战，也是重要的安全风险来源。Koopman教授详细分析了仿真到真实的安全差距（Safety Gap）。

仿真到真实的安全差距来源：

**1. 物理建模误差**：仿真器无法完美模拟真实世界的物理特性，包括摩擦、接触动力学、柔性等。

**2. 传感器建模误差**：仿真中的传感器模型通常比真实传感器理想化，忽略了噪声、延迟、遮挡等实际因素。

**3. 场景多样性不足**：仿真环境通常比真实世界简单，缺乏真实世界的多样性和复杂性。

**4. 分布偏移**：训练数据分布与真实部署环境的分布不匹配。

### 缩小差距的策略

Koopman教授提出了缩小仿真到真实安全差距的几种策略：

**1. 域随机化（Domain Randomization）**：在仿真中随机变化物理参数（摩擦系数、质量、传感器噪声等），使策略对参数变化具有鲁棒性。

**2. 渐进式部署**：先在高度约束的环境中部署，逐步放宽约束，每次扩大部署范围前验证安全表现。

**3. 运行时适配**：在真实环境中运行时，持续监控性能并调整策略参数。

**4. 数字孪生**：维护真实系统的数字孪生，在数字孪生中验证更新后再部署到真实系统。

```c
/*
 * sim_to_real.h
 * 仿真到真实验证器
 */
#ifndef SIM_TO_REAL_H
#define SIM_TO_REAL_H

#include <stdint.h>
#include <stdbool.h>

/* 仿真参数范围 */
typedef struct {
    double friction_coeff_min;        /* 摩擦系数范围 */
    double friction_coeff_max;
    double object_mass_kg_min;        /* 物体质量范围 */
    double object_mass_kg_max;
    double sensor_noise_std_min;      /* 传感器噪声标准差 */
    double sensor_noise_std_max;
    double actuation_delay_ms_min;    /* 执行延迟范围 */
    double actuation_delay_ms_max;
    double lighting_variation;        /* 照明变化 */
    double camera_position_noise_mm;  /* 相机位置噪声 */
    uint8_t num_randomizations;       /* 随机化数量 */
} domain_randomization_config_t;

/* 仿真到真实验证器 */
typedef struct {
    /* 仿真性能 */
    double sim_success_rate;           /* 仿真成功率 */
    double sim_avg_reward;             /* 仿真平均奖励 */
    uint32_t sim_episodes;             /* 仿真回合数 */

    /* 真实世界性能 */
    double real_success_rate;          /* 真实成功率 */
    double real_avg_reward;            /* 真实平均奖励 */
    uint32_t real_episodes;            /* 真实回合数 */

    /* 安全差距 */
    double success_rate_gap;           /* 成功率差距 */
    double reward_gap;                 /* 奖励差距 */
    double safety_score_gap;           /* 安全评分差距 */

    /* 域随机化配置 */
    domain_randomization_config_t dr_config;

    /* 验证状态 */
    bool sim_validated;                /* 仿真是否已验证 */
    bool real_validated;               /* 真实是否已验证 */
    bool transfer_validated;           /* 转移是否已验证 */
    bool is_safe_to_deploy;            /* 是否可以安全部署 */
} sim_to_real_verifier_t;

/* 初始化仿真到真实验证器 */
void sim_to_real_verifier_init(sim_to_real_verifier_t *verifier) {
    memset(verifier, 0, sizeof(*verifier));

    /* 默认域随机化参数 */
    verifier->dr_config.friction_coeff_min = 0.3;
    verifier->dr_config.friction_coeff_max = 1.2;
    verifier->dr_config.object_mass_kg_min = 0.5;
    verifier->dr_config.object_mass_kg_max = 5.0;
    verifier->dr_config.sensor_noise_std_min = 0.001;
    verifier->dr_config.sensor_noise_std_max = 0.05;
    verifier->dr_config.actuation_delay_ms_min = 5.0;
    verifier->dr_config.actuation_delay_ms_max = 30.0;
    verifier->dr_config.num_randomizations = 100;
}

/* 记录仿真性能 */
void sim_to_real_record_sim(sim_to_real_verifier_t *verifier,
                             double success_rate,
                             double avg_reward) {
    verifier->sim_success_rate = success_rate;
    verifier->sim_avg_reward = avg_reward;
    verifier->sim_episodes++;
    verifier->sim_validated = true;
}

/* 记录真实世界性能 */
void sim_to_real_record_real(sim_to_real_verifier_t *verifier,
                              double success_rate,
                              double avg_reward) {
    verifier->real_success_rate = success_rate;
    verifier->real_avg_reward = avg_reward;
    verifier->real_episodes++;
    verifier->real_validated = true;
}

/* 计算安全差距 */
void sim_to_real_compute_gap(sim_to_real_verifier_t *verifier) {
    if (verifier->sim_validated && verifier->real_validated) {
        verifier->success_rate_gap =
            verifier->sim_success_rate - verifier->real_success_rate;
        verifier->reward_gap =
            verifier->sim_avg_reward - verifier->real_avg_reward;
        verifier->safety_score_gap = fabs(verifier->success_rate_gap);

        /* 判断转移是否可接受 */
        verifier->transfer_validated =
            (verifier->safety_score_gap < 0.15) &&  /* 成功率差距小于15% */
            (verifier->real_success_rate > 0.85);    /* 真实成功率大于85% */

        verifier->is_safe_to_deploy =
            verifier->transfer_validated &&
            verifier->real_episodes >= 100;  /* 至少100次真实测试 */
    }
}

/* 生成验证报告 */
void sim_to_real_report(const sim_to_real_verifier_t *verifier) {
    printf("=== Sim-to-Real Transfer Report ===\n");
    printf("Simulation:\n");
    printf("  Success Rate: %.1f%%\n",
           verifier->sim_success_rate * 100);
    printf("  Avg Reward:   %.3f\n",
           verifier->sim_avg_reward);
    printf("  Episodes:     %u\n", verifier->sim_episodes);
    printf("\nReal World:\n");
    printf("  Success Rate: %.1f%%\n",
           verifier->real_success_rate * 100);
    printf("  Avg Reward:   %.3f\n",
           verifier->real_avg_reward);
    printf("  Episodes:     %u\n", verifier->real_episodes);
    printf("\nTransfer Gap:\n");
    printf("  Success Gap:  %.3f\n",
           verifier->success_rate_gap);
    printf("  Reward Gap:   %.3f\n",
           verifier->reward_gap);
    printf("  Safety Gap:   %.3f\n",
           verifier->safety_score_gap);
    printf("\nTransfer Validated: %s\n",
           verifier->transfer_validated ? "YES" : "NO");
    printf("Safe to Deploy:     %s\n",
           verifier->is_safe_to_deploy ? "YES" : "NO");
    printf("===================================\n");
}

#endif /* SIM_TO_REAL_H */
```

## 47.3 运行时保证与物理约束

### 运行时保证

运行时保证（Runtime Assurance）是Koopman教授在具身AI安全中提出的核心概念。它指的是在系统运行时持续监控和保证安全性的机制，与设计时验证（Design-time Verification）互补。

运行时保证的层次：

**1. 行为层**：监控机器人行为是否在安全范围内（速度、力量、位置等）。

**2. 任务层**：监控机器人执行的任务是否合理且安全。

**3. 策略层**：监控AI策略的输出是否与训练分布一致。

**4. 系统层**：监控硬件状态（温度、功耗、通信等）。

### 运行时保证架构

Koopman教授提出了一个分层的运行时保证架构：

- **不可信控制器（Untrusted Controller）**：AI/ML控制器，性能高但未经形式化验证
- **安全监控器（Safety Monitor）**：独立的安全监控器，持续检查控制器输出
- **安全回退控制器（Safe Fallback Controller）**：简单、可验证的控制器，在安全违规时接管
- **仲裁器（Arbiter）**：决定何时切换控制器

### 物理约束执行器

物理约束执行器（Physical Constraint Enforcer）是运行时保证的最低层实现，直接约束机器人的物理行为。

```c
/*
 * runtime_assurance.h
 * 运行时保证 - 安全探索控制器 + 物理约束执行器
 */
#ifndef RUNTIME_ASSURANCE_H
#define RUNTIME_ASSURANCE_H

#include <stdint.h>
#include <stdbool.h>
#include <math.h>

/* 控制器类型 */
typedef enum {
    CONTROLLER_AI_ML,         /* AI/ML控制器 (不可信) */
    CONTROLLER_SAFE_FALLBACK, /* 安全回退控制器 */
    CONTROLLER_EMERGENCY      /* 紧急控制器 */
} controller_type_t;

/* 控制器输出 */
typedef struct {
    controller_type_t source;     /* 控制器来源 */
    double joint_commands[7];     /* 关节指令 */
    double end_effector_target[6];/* 末端目标 */
    double confidence;            /* 置信度 */
    bool is_valid;                /* 是否有效 */
} controller_output_t;

/* 运行时保证状态 */
typedef enum {
    RA_NORMAL,                /* 正常运行 */
    RA_WARNING,               /* 警告 */
    RA_INTERVENTION,          /* 干预中 */
    RA_SAFE_FALLBACK,         /* 安全回退 */
    RA_EMERGENCY_STOP         /* 紧急停止 */
} runtime_assurance_state_t;

/* 运行时保证管理器 */
typedef struct {
    runtime_assurance_state_t state;  /* 当前状态 */
    controller_output_t ai_output;    /* AI控制器输出 */
    controller_output_t safe_output;  /* 安全控制器输出 */
    controller_output_t final_output; /* 最终输出 */

    /* 监控 */
    double safety_margin;             /* 安全裕度 */
    double safety_margin_threshold;   /* 安全裕度阈值 */
    uint32_t intervention_count;      /* 干预计数 */
    double time_in_safe_fallback_us;  /* 安全回退时间 */

    /* AI控制器可信度 */
    double ai_trust_score;            /* AI信任评分 */
    double ai_trust_decay_rate;       /* AI信任衰减率 */
    uint32_t ai_consecutive_violations; /* AI连续违规 */

    bool is_initialized;
} runtime_assurance_manager_t;

/* 初始化运行时保证管理器 */
void runtime_assurance_init(runtime_assurance_manager_t *ra) {
    memset(ra, 0, sizeof(*ra));
    ra->state = RA_NORMAL;
    ra->safety_margin_threshold = 0.1;
    ra->ai_trust_score = 0.5;  /* 初始信任度为中等 */
    ra->ai_trust_decay_rate = 0.1;
    ra->is_initialized = true;
}

/* 计算安全裕度 */
double calculate_safety_margin(const controller_output_t *output,
                                const safety_constraints_t *constraints) {
    double margin = 1.0;

    /* 检查每个关节与约束的距离 */
    for (int i = 0; i < 7; i++) {
        double pos_margin = 1.0;
        if (constraints->joint_position_limits_max[i] > 0) {
            double range = constraints->joint_position_limits_max[i] -
                          constraints->joint_position_limits_min[i];
            if (range > 0) {
                double dist_to_max = constraints->joint_position_limits_max[i] -
                                    output->joint_commands[i];
                double dist_to_min = output->joint_commands[i] -
                                    constraints->joint_position_limits_min[i];
                pos_margin = fmin(dist_to_max, dist_to_min) / range;
            }
        }
        margin = fmin(margin, pos_margin);
    }

    return margin;
}

/* 仲裁：选择最终控制器 */
controller_output_t runtime_assurance_arbitrate(
    runtime_assurance_manager_t *ra,
    const controller_output_t *ai_output,
    const controller_output_t *safe_output,
    const safety_constraints_t *constraints) {

    ra->ai_output = *ai_output;
    ra->safe_output = *safe_output;

    /* 计算AI输出的安全裕度 */
    ra->safety_margin = calculate_safety_margin(ai_output, constraints);

    /* 根据安全裕度和信任评分决定使用哪个控制器 */
    if (ra->safety_margin < 0.0) {
        /* 违反安全约束，立即切换到安全控制器 */
        ra->state = RA_SAFE_FALLBACK;
        ra->intervention_count++;
        ra->ai_consecutive_violations++;
        ra->ai_trust_score -= ra->ai_trust_decay_rate;
        if (ra->ai_trust_score < 0.0) ra->ai_trust_score = 0.0;

        ra->final_output = *safe_output;
        ra->final_output.source = CONTROLLER_SAFE_FALLBACK;

    } else if (ra->safety_margin < ra->safety_margin_threshold) {
        /* 接近安全边界，发出警告 */
        ra->state = RA_WARNING;

        /* 如果AI信任度低，仍使用安全控制器 */
        if (ra->ai_trust_score < 0.3) {
            ra->final_output = *safe_output;
            ra->final_output.source = CONTROLLER_SAFE_FALLBACK;
        } else {
            ra->final_output = *ai_output;
            ra->final_output.source = CONTROLLER_AI_ML;
        }

    } else {
        /* 安全裕度充足，使用AI控制器 */
        ra->state = RA_NORMAL;
        ra->ai_consecutive_violations = 0;
        /* 逐渐恢复信任 */
        ra->ai_trust_score += 0.001;
        if (ra->ai_trust_score > 1.0) ra->ai_trust_score = 1.0;

        ra->final_output = *ai_output;
        ra->final_output.source = CONTROLLER_AI_ML;
    }

    /* 连续违规过多，触发紧急停止 */
    if (ra->ai_consecutive_violations > 10) {
        ra->state = RA_EMERGENCY_STOP;
        ra->final_output.source = CONTROLLER_EMERGENCY;
        for (int i = 0; i < 7; i++) {
            ra->final_output.joint_commands[i] = 0.0;  /* 停止 */
        }
    }

    return ra->final_output;
}

/* 物理约束执行器 */
typedef struct {
    safety_constraints_t constraints;     /* 安全约束 */
    controller_output_t raw_command;      /* 原始指令 */
    controller_output_t constrained_command; /* 约束后指令 */
    bool is_enforcing;                    /* 是否正在执行约束 */
    uint32_t enforce_count;               /* 约束执行次数 */
} physical_constraint_enforcer_t;

/* 初始化物理约束执行器 */
void physical_constraint_enforcer_init(
    physical_constraint_enforcer_t *enforcer,
    const safety_constraints_t *constraints) {
    memset(enforcer, 0, sizeof(*enforcer));
    enforcer->constraints = *constraints;
}

/* 执行物理约束 */
controller_output_t physical_constraint_enforce(
    physical_constraint_enforcer_t *enforcer,
    const controller_output_t *command) {

    enforcer->raw_command = *command;
    enforcer->constrained_command = *command;
    enforcer->is_enforcing = false;

    /* 约束每个关节指令 */
    for (int i = 0; i < 7; i++) {
        double original = command->joint_commands[i];
        double constrained = original;

        /* 位置约束 */
        if (constrained < enforcer->constraints.joint_position_limits_min[i]) {
            constrained = enforcer->constraints.joint_position_limits_min[i];
            enforcer->is_enforcing = true;
        }
        if (constrained > enforcer->constraints.joint_position_limits_max[i]) {
            constrained = enforcer->constraints.joint_position_limits_max[i];
            enforcer->is_enforcing = true;
        }

        /* 速度约束 (基于前后指令差) */
        /* 简化实现：直接钳制 */

        enforcer->constrained_command.joint_commands[i] = constrained;
    }

    if (enforcer->is_enforcing) {
        enforcer->enforce_count++;
    }

    return enforcer->constrained_command;
}

/* 生成运行时保证报告 */
void runtime_assurance_report(
    const runtime_assurance_manager_t *ra) {
    const char *state_names[] = {
        "NORMAL", "WARNING", "INTERVENTION",
        "SAFE_FALLBACK", "EMERGENCY_STOP"
    };

    printf("=== Runtime Assurance Report ===\n");
    printf("State:              %s\n",
           state_names[ra->state]);
    printf("Safety Margin:      %.3f\n",
           ra->safety_margin);
    printf("AI Trust Score:     %.3f\n",
           ra->ai_trust_score);
    printf("Interventions:      %u\n",
           ra->intervention_count);
    printf("AI Consecutive Violations: %u\n",
           ra->ai_consecutive_violations);
    printf("Active Controller:  %d\n",
           ra->final_output.source);
    printf("================================\n");
}

#endif /* RUNTIME_ASSURANCE_H */
```

## 47.4 基础模型与机器人安全

### 基础模型在机器人中的应用

近年来，大型基础模型（Foundation Models）如GPT-4、PaLM、CLIP等开始被应用于机器人控制。这些模型带来了新的能力，也带来了新的安全挑战。Koopman教授在演讲中分析了这一趋势。

基础模型在机器人中的应用方式：

**1. 高级任务规划**：使用LLM将自然语言指令分解为机器人任务序列。

**2. 视觉理解**：使用视觉基础模型（如CLIP、SAM）进行物体识别和场景理解。

**3. 策略学习**：使用预训练模型作为机器人策略的初始化，加速学习。

**4. 人机交互**：使用LLM进行自然语言交互，提供更直观的机器人控制界面。

### 基础模型的安全挑战

Koopman教授指出，基础模型引入了新的安全挑战：

**1. 不可预测性**：LLM的输出本质上是不可预测的，可能产生不安全的指令。

**2. 幻觉（Hallucination）**：LLM可能生成看似合理但实际不安全的指令。

**3. 分布外泛化**：基础模型在训练数据分布外的行为不可预测。

**4. 缺乏物理理解**：纯文本训练的基础模型缺乏对物理世界的真正理解。

**5. 提示注入**：恶意输入可能操纵LLM生成危险指令。

### 安全使用基础模型的策略

Koopman教授建议采用以下策略安全使用基础模型：

1. 基础模型输出必须经过安全过滤器验证
2. 使用独立的物理约束执行器限制机器人行为
3. 不允许基础模型直接控制低层执行器
4. 建立多层安全监控，包括行为监控和语义监控

## 47.5 具身AI安全综合框架

### Koopman的具身AI安全三支柱

Koopman教授在演讲中总结了具身AI安全的三个支柱：

**1. 设计时安全（Design-time Safety）**：
- 危险分析和风险评估（HAZOP, FMEA, FTA）
- 安全需求规格
- 安全架构设计
- 形式化验证和仿真验证

**2. 运行时安全（Runtime Safety）**：
- 运行时安全监控
- 物理约束执行
- 安全回退控制器
- 运行时保证（Runtime Assurance）

**3. 持续安全（Continuous Safety）**：
- 运营数据收集和分析
- 安全性能趋势监控
- 事件报告和根因分析
- 持续改进和更新

### 安全案例在具身AI中的应用

UL 4600的安全案例方法同样适用于具身AI系统。Koopman教授建议，具身AI的安全案例应该特别关注：

- 物理交互安全的证据
- 仿真到真实转移的验证证据
- 运行时保证机制的有效性证据
- 人类交互安全的论证

### 本章小结

具身AI安全是Koopman教授安全研究的前沿领域。与自动驾驶相比，具身AI（机器人）的安全挑战更为复杂，因为它们涉及不可逆的物理交互、不可预测的环境和近距离人类协作。运行时安全监控器是具身AI安全的第一道防线，通过持续检查关节位置、速度、力矩和碰撞等物理约束来确保安全。安全探索策略确保学习过程本身不会造成危险，仿真到真实的安全差距是机器人学习中的核心挑战，域随机化和渐进式部署是缩小差距的有效策略。运行时保证架构通过不可信AI控制器、安全回退控制器和仲裁器的三层结构，在性能和安全性之间取得平衡。基础模型（如LLM）为机器人带来了新的能力，但也引入了不可预测性和幻觉等新的安全挑战，需要谨慎使用。Koopman教授的具身AI安全三支柱（设计时安全、运行时安全、持续安全）为这一领域提供了系统化的安全框架。

---

**上一章**: [第46章: UL 4600自动驾驶安全标准](ch46_UL4600自动驾驶安全标准.md)

**下一章**: [第48章: 全书总结与展望](ch48_全书总结与展望.md)

---

**章节导航**: [目录](index.md) | [第46章](ch46_UL4600自动驾驶安全标准.md) | **第47章: 具身AI安全** | [第48章](ch48_全书总结与展望.md)