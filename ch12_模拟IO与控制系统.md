# 第12章: 模拟IO与控制系统

## 本章概要

物理世界是模拟的，而嵌入式处理器是数字的。模数转换器（ADC）和数模转换器（DAC）是连接这两个世界的桥梁。本章从ADC的基本参数出发——分辨率、采样率、参考电压、量化误差——讲解逐次逼近型（SAR）和Sigma-Delta两种主流ADC架构的工作原理和适用场景。DAC部分介绍R-2R梯形电阻网络和PWM-as-DAC两种实现方案，并分析各自的精度和速度限制。

采样定理（Nyquist-Shannon）是数字信号处理的理论基石，本章将给出严格的数学表述：$$f_s \geq 2f_{\text{max}}$$。混叠（aliasing）现象、抗混叠滤波器的设计以及过采样对信噪比的改善（每增加4倍过采样率，ENOB提高1位）都会详细讨论。

PID控制是嵌入式控制系统中应用最广泛的算法。本章从比例（P）、积分（I）、微分（D）三个环节的物理意义入手，推导PID的时域和离散化（Z变换）形式，并介绍积分饱和（integral windup）问题和抗饱和（anti-windup）策略。PID参数整定方面，介绍Ziegler-Nichols临界比例度法和阶跃响应法。

数字滤波器是信号处理的基本工具。本章涵盖了FIR（有限脉冲响应）、IIR（无限脉冲响应）和移动平均滤波器的设计方法，包括窗函数法（Hamming、Hanning、Blackman）和双线性变换法。最后简要介绍传感器融合的基本概念，包括互补滤波和卡尔曼滤波的入门知识。

代码实现部分提供了DMA驱动的ADC多通道采集、完整的PID控制器（含抗饱和）、数字滤波器库（FIR/IIR/移动平均）以及PWM DAC驱动。

## 核心概念与数学基础

### 12.1 ADC 基本原理

ADC将连续的模拟电压转换为离散的数字编码。核心参数包括：

- **分辨率（Resolution）**：以位（bit）表示，如12位ADC可区分 $$2^{12} = 4096$$ 个离散电平。对于参考电压 $$V_{\text{ref}}$$，1 LSB（最低有效位）对应的电压为：

$$V_{\text{LSB}} = \frac{V_{\text{ref}}}{2^N}$$

- **量化误差（Quantization Error）**：理想ADC的量化误差为 $$\pm 0.5 \text{ LSB}$$。量化噪声功率为：

$$\sigma_q^2 = \frac{V_{\text{LSB}}^2}{12}$$

- **信噪比（SNR）**：对于满量程正弦波输入，理想N位ADC的SNR为：

$$\text{SNR} = 6.02N + 1.76 \text{ dB}$$

- **有效位数（ENOB, Effective Number of Bits）**：考虑噪声和失真后的实际分辨率：

$$\text{ENOB} = \frac{\text{SINAD} - 1.76}{6.02}$$

其中SINAD为信号与噪声加失真比。

**SAR ADC（逐次逼近型）**：采用二分搜索算法，通过DAC和比较器逐位逼近输入电压。N位转换需要N个时钟周期，转换时间典型值为 $$1\sim5\text{ }\mu\text{s}$$。适合中速（几百kSPS到几MSPS）、中等分辨率（10~16位）的应用。

**Sigma-Delta ADC**：通过过采样（oversampling）和噪声整形（noise shaping）实现高分辨率。过采样率OSR定义为：

$$\text{OSR} = \frac{f_s}{2f_{\text{max}}}$$

其中 $$f_s$$ 为采样频率，$$f_{\text{max}}$$ 为信号带宽。每增加4倍过采样率，ENOB增加1位（约6 dB SNR改善）。Sigma-Delta ADC的分辨率可达24位，但转换速率较低（几十SPS到几百kSPS），适合精密测量（称重传感器、热电偶等）。

### 12.2 DAC 基本原理

**R-2R梯形网络DAC**：使用仅两种阻值（R和2R）的电阻网络，通过数字开关将电流引导至输出端。N位R-2R DAC的输出电压为：

$$V_{\text{out}} = -V_{\text{ref}} \times \frac{D}{2^N}$$

其中D为数字输入码。R-2R DAC的优点是电阻种类少，易于在IC中实现。

**PWM-as-DAC**：利用PWM信号的平均值来模拟模拟电压。PWM信号经RC低通滤波器后，直流分量为：

$$V_{\text{out}} = V_{\text{DD}} \times D$$

其中 $$D$$ 为占空比。RC滤波器截止频率应远低于PWM频率（通常为PWM频率的1/100~1/1000），以充分衰减纹波。纹波峰峰值近似为：

$$V_{\text{ripple}} \approx \frac{V_{\text{DD}}}{\pi \cdot f_{\text{PWM}} \cdot R \cdot C}$$

PWM DAC的分辨率受限于PWM定时器分辨率（通常为8~16位），适合低速、低成本的应用（LED调光、电机控制、简单音频）。

### 12.3 采样定理与抗混叠

**Nyquist-Shannon采样定理**：要从采样数据中无失真地重建带限信号，采样频率必须大于信号最高频率的两倍：

$$f_s \geq 2f_{\text{max}}$$

其中 $$f_s$$ 为采样频率，$$f_{\text{max}}$$ 为信号的最高频率分量（Nyquist频率 $$f_{\text{Nyquist}} = f_s / 2$$）。

**混叠（Aliasing）**：当 $$f_s < 2f_{\text{max}}$$ 时，高于 Nyquist 频率的频率分量会"折叠"回低频区域，产生虚假信号。混叠频率 $$f_{\text{alias}}$$ 与原始频率 $$f_{\text{sig}}$$ 的关系为：

$$f_{\text{alias}} = |f_{\text{sig}} - k \cdot f_s|, \quad k = \lfloor f_{\text{sig}} / f_s + 0.5 \rfloor$$

**抗混叠滤波器（Anti-Aliasing Filter）**：在ADC前端放置低通滤波器，衰减高于Nyquist频率的分量。典型设计为二阶或四阶Sallen-Key有源滤波器，截止频率设为：

$$f_c \approx \frac{f_s}{2.56} \sim \frac{f_s}{5}$$

保留足够的过渡带以确保在Nyquist频率处有充足的衰减（通常要求40~60 dB以上）。

### 12.4 PID 控制

PID（比例-积分-微分）控制器是工业控制中最常用的反馈控制算法。时域表达为：

$$u(t) = K_p e(t) + K_i \int_0^t e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

其中 $$e(t) = r(t) - y(t)$$ 为设定值 $$r(t)$$ 与实际输出 $$y(t)$$ 之间的偏差。

- **比例项（P）**：$$K_p e(t)$$，对当前偏差做出即时响应。增大 $$K_p$$ 加快响应速度，但可能导致超调和振荡。
- **积分项（I）**：$$K_i \int e(\tau) d\tau$$，消除稳态误差（steady-state error）。只要有偏差存在，积分项持续增长，直到偏差为零。缺点是可能导致积分饱和（integral windup）。
- **微分项（D）**：$$K_d \frac{de(t)}{dt}$$，预测偏差趋势，提供阻尼，减小超调。对高频噪声敏感，实际应用中常配合低通滤波。

**离散化PID（位置式）**：

$$u(k) = K_p e(k) + K_i T_s \sum_{j=0}^k e(j) + \frac{K_d}{T_s}[e(k) - e(k-1)]$$

其中 $$T_s$$ 为采样周期。

**增量式PID**（避免积分饱和，常用于嵌入式）：

$$\Delta u(k) = K_p[e(k) - e(k-1)] + K_i T_s e(k) + \frac{K_d}{T_s}[e(k) - 2e(k-1) + e(k-2)]$$

**抗饱和（Anti-Windup）策略**：当执行器饱和时（输出达到物理极限），积分项不应继续累积。常用的方法包括：

1. **积分钳位（Clamping）**：当 $$u(k)$$ 超出范围时，停止积分项更新。
2. **回算（Back-Calculation）**：将饱和量与积分项关联，反馈修正积分值。

### 12.5 Ziegler-Nichols 参数整定

**临界比例度法（Ultimate Gain Method）**：
1. 置 $$K_i = 0$$, $$K_d = 0$$，仅用比例控制。
2. 增大 $$K_p$$ 直到系统出现持续等幅振荡（临界状态），记录此时的临界增益 $$K_u$$ 和振荡周期 $$T_u$$。
3. 按表整定：

| 控制类型 | $$K_p$$ | $$T_i$$ | $$T_d$$ |
|---------|---------|---------|---------|
| P | $$0.5 K_u$$ | - | - |
| PI | $$0.45 K_u$$ | $$T_u / 1.2$$ | - |
| PID | $$0.6 K_u$$ | $$T_u / 2$$ | $$T_u / 8$$ |

其中 $$K_i = K_p / T_i$$, $$K_d = K_p \cdot T_d$$。

### 12.6 数字滤波器

**FIR滤波器（有限脉冲响应）**：输出仅依赖于当前和过去的输入值，无反馈回路，始终稳定，具有线性相位。

$$y[n] = \sum_{k=0}^{M-1} h[k] \cdot x[n-k]$$

其中 $$h[k]$$ 为滤波器系数（脉冲响应），$$M$$ 为滤波器阶数。

**IIR滤波器（无限脉冲响应）**：具有反馈回路，输出依赖于过去的输入和输出。可以在较低阶数下实现陡峭的过渡带，但相位非线性，且可能不稳定。

$$y[n] = \sum_{k=0}^{M-1} b_k \cdot x[n-k] - \sum_{k=1}^{N-1} a_k \cdot y[n-k]$$

**移动平均滤波器（Moving Average）**：最简单的FIR滤波器，所有系数均为 $$1/M$$。计算效率高，对白噪声的抑制效果为：

$$\text{SNR}_{\text{improvement}} = 10 \log_{10}(M) \text{ dB}$$

即每增加4倍窗口长度，SNR改善约6 dB。

### 12.7 传感器融合

**互补滤波器（Complementary Filter）**：将两个传感器的测量值加权融合，一个提供高频可靠性（如陀螺仪），另一个提供低频可靠性（如加速度计）：

$$\hat{\theta} = \alpha \cdot (\hat{\theta} + \omega \cdot \Delta t) + (1 - \alpha) \cdot \theta_{\text{accel}}$$

其中 $$\alpha$$ 为高通滤波系数（通常0.95~0.98），$$\omega$$ 为陀螺仪角速度，$$\theta_{\text{accel}}$$ 为加速度计推算的角度。

**卡尔曼滤波器（Kalman Filter）**：最优线性状态估计器，由预测和更新两步组成：

预测步骤：
$$\hat{x}_{k|k-1} = A \hat{x}_{k-1} + B u_k$$
$$P_{k|k-1} = A P_{k-1} A^T + Q$$

更新步骤：
$$K_k = P_{k|k-1} H^T (H P_{k|k-1} H^T + R)^{-1}$$
$$\hat{x}_k = \hat{x}_{k|k-1} + K_k (z_k - H \hat{x}_{k|k-1})$$
$$P_k = (I - K_k H) P_{k|k-1}$$

## 算法与C/C++代码实现

### 12.8 ADC DMA驱动

```c
/* adc_dma.h */
#ifndef ADC_DMA_H
#define ADC_DMA_H

#include <stdint.h>
#include <stdbool.h>

#define ADC_NUM_CHANNELS  4
#define ADC_BUF_SIZE      256

typedef void (*adc_callback_t)(uint16_t *data, uint16_t len);

void adc_dma_init(uint8_t *channels, uint8_t num_channels);
void adc_dma_start(void);
void adc_dma_stop(void);
void adc_set_callback(adc_callback_t cb);
uint16_t adc_to_voltage_mv(uint16_t raw, uint16_t vref_mv);

#endif /* ADC_DMA_H */
```

```c
/* adc_dma.c */
#include "adc_dma.h"
#include <string.h>

/* ADC寄存器（简化） */
#define ADC_BASE        0x40012000
#define ADC_SR          (*(volatile uint32_t *)(ADC_BASE + 0x00))
#define ADC_CR1         (*(volatile uint32_t *)(ADC_BASE + 0x04))
#define ADC_CR2         (*(volatile uint32_t *)(ADC_BASE + 0x08))
#define ADC_SQR1        (*(volatile uint32_t *)(ADC_BASE + 0x2C))
#define ADC_SQR3        (*(volatile uint32_t *)(ADC_BASE + 0x34))
#define ADC_DR          (*(volatile uint32_t *)(ADC_BASE + 0x4C))

/* DMA寄存器（简化） */
#define DMA_BASE        0x40026000
#define DMA_S0CR        (*(volatile uint32_t *)(DMA_BASE + 0x10))
#define DMA_S0NDTR      (*(volatile uint32_t *)(DMA_BASE + 0x14))
#define DMA_S0PAR       (*(volatile uint32_t *)(DMA_BASE + 0x18))
#define DMA_S0M0AR      (*(volatile uint32_t *)(DMA_BASE + 0x1C))

static uint16_t g_adc_buffer[ADC_BUF_SIZE * ADC_NUM_CHANNELS];
static adc_callback_t g_adc_callback = NULL;
static volatile bool g_adc_done = false;

void adc_dma_init(uint8_t *channels, uint8_t num_channels)
{
    /* 配置ADC为扫描模式 + DMA模式 */
    /* 设置转换序列 */
    uint32_t sqr3 = 0;
    for (uint8_t i = 0; i < num_channels && i < 6; i++) {
        sqr3 |= (channels[i] << (i * 5));
    }
    ADC_SQR3 = sqr3;
    ADC_SQR1 = (num_channels - 1) << 20;  /* 转换序列长度 */

    /* 使能DMA连续请求 */
    ADC_CR2 |= (1U << 8) | (1U << 9);  /* DMA + 连续转换 */

    /* 配置DMA流 */
    DMA_S0PAR = ADC_BASE + 0x4C;        /* 外设地址 = ADC_DR */
    DMA_S0M0AR = (uint32_t)g_adc_buffer; /* 内存地址 */
    DMA_S0NDTR = ADC_BUF_SIZE * num_channels; /* 传输次数 */

    /* 使能DMA传输完成中断 */
    DMA_S0CR = (1U << 0)   /* 使能流 */
             | (1U << 4)   /* 传输完成中断 */
             | (1U << 10)  /* 内存递增 */
             | (0x2 << 13) /* 数据大小：半字(16位) */
             | (0x2 << 11) /* 外设大小：半字(16位) */
             | (0x1 << 16) /* 优先级：中 */
             | (0x1 << 6); /* 存储器到外设方向 */
}

void adc_dma_start(void)
{
    g_adc_done = false;
    ADC_CR2 |= (1U << 0);       /* ADC使能 */
    ADC_CR2 |= (1U << 30);      /* 启动转换 */
}

void adc_dma_stop(void)
{
    ADC_CR2 &= ~(1U << 0);      /* ADC禁用 */
    DMA_S0CR &= ~(1U << 0);     /* DMA禁用 */
}

void adc_set_callback(adc_callback_t cb)
{
    g_adc_callback = cb;
}

/* DMA传输完成中断 */
void DMA2_Stream0_IRQHandler(void)
{
    /* 清除传输完成标志 */
    DMA_S0CR &= ~(1U << 5);  /* 清除TCIF */
    g_adc_done = true;

    if (g_adc_callback != NULL) {
        g_adc_callback((uint16_t *)g_adc_buffer,
                       ADC_BUF_SIZE * ADC_NUM_CHANNELS);
    }
}

uint16_t adc_to_voltage_mv(uint16_t raw, uint16_t vref_mv)
{
    return (uint32_t)raw * vref_mv / 4095;  /* 12位ADC */
}
```

### 12.9 PID控制器实现

```c
/* pid_controller.h */
#ifndef PID_CONTROLLER_H
#define PID_CONTROLLER_H

#include <stdint.h>
#include <stdbool.h>

typedef struct {
    float kp;             /* 比例增益 */
    float ki;             /* 积分增益 */
    float kd;             /* 微分增益 */
    float ts;             /* 采样周期（秒） */

    float setpoint;       /* 设定值 */
    float output_min;     /* 输出下限 */
    float output_max;     /* 输出上限 */

    /* 内部状态 */
    float integral;       /* 积分累加项 */
    float prev_error;     /* 上一次偏差 */
    float prev2_error;    /* 上上次偏差（增量式用） */
    float prev_output;    /* 上一次输出 */
} pid_t;

void pid_init(pid_t *pid, float kp, float ki, float kd, float ts);
void pid_set_limits(pid_t *pid, float min, float max);
float pid_compute(pid_t *pid, float setpoint, float measurement);
float pid_compute_incremental(pid_t *pid, float setpoint,
                               float measurement);
void pid_reset(pid_t *pid);

#endif /* PID_CONTROLLER_H */
```

```c
/* pid_controller.c */
#include "pid_controller.h"
#include <math.h>

void pid_init(pid_t *pid, float kp, float ki, float kd, float ts)
{
    pid->kp = kp;
    pid->ki = ki;
    pid->kd = kd;
    pid->ts = ts;
    pid->setpoint = 0.0f;
    pid->output_min = -100.0f;
    pid->output_max = 100.0f;
    pid_reset(pid);
}

void pid_set_limits(pid_t *pid, float min, float max)
{
    pid->output_min = min;
    pid->output_max = max;
}

void pid_reset(pid_t *pid)
{
    pid->integral = 0.0f;
    pid->prev_error = 0.0f;
    pid->prev2_error = 0.0f;
    pid->prev_output = 0.0f;
}

/* 位置式PID + 抗饱和（钳位法） */
float pid_compute(pid_t *pid, float setpoint, float measurement)
{
    float error = setpoint - measurement;

    /* 比例项 */
    float p_term = pid->kp * error;

    /* 积分项 */
    pid->integral += pid->ki * pid->ts * error;

    /* 微分项（对测量值微分以减少微分冲击） */
    float d_term = pid->kd * (measurement - pid->prev_error) / pid->ts;

    /* 计算输出 */
    float output = p_term + pid->integral + d_term;

    /* 抗饱和：钳位输出并停止积分累积 */
    if (output > pid->output_max) {
        output = pid->output_max;
        /* 回算积分项使其刚好等于最大输出 */
        pid->integral = output - p_term - d_term;
    } else if (output < pid->output_min) {
        output = pid->output_min;
        pid->integral = output - p_term - d_term;
    }

    /* 更新状态 */
    pid->prev_error = measurement;
    pid->prev_output = output;

    return output;
}

/* 增量式PID */
float pid_compute_incremental(pid_t *pid, float setpoint,
                               float measurement)
{
    float error = setpoint - measurement;

    /* 增量式公式：
     * du = Kp*(e(k)-e(k-1)) + Ki*Ts*e(k) + Kd/Ts*(e(k)-2*e(k-1)+e(k-2))
     */
    float du = pid->kp * (error - pid->prev_error)
             + pid->ki * pid->ts * error
             + (pid->kd / pid->ts)
               * (error - 2.0f * pid->prev_error + pid->prev2_error);

    float output = pid->prev_output + du;

    /* 钳位 */
    if (output > pid->output_max) {
        output = pid->output_max;
    } else if (output < pid->output_min) {
        output = pid->output_min;
    }

    /* 更新状态 */
    pid->prev2_error = pid->prev_error;
    pid->prev_error = error;
    pid->prev_output = output;

    return output;
}
```

### 12.10 数字滤波器库

```c
/* digital_filter.h */
#ifndef DIGITAL_FILTER_H
#define DIGITAL_FILTER_H

#include <stdint.h>
#include <stdbool.h>

/* FIR滤波器 */
typedef struct {
    float *coeff;         /* 滤波器系数 */
    float *buffer;        /* 延迟线缓冲区 */
    uint16_t order;       /* 滤波器阶数 */
    uint16_t index;       /* 当前缓冲区写入位置 */
} fir_filter_t;

void fir_init(fir_filter_t *f, float *coeff, float *buf, uint16_t order);
float fir_process(fir_filter_t *f, float input);
void fir_reset(fir_filter_t *f);

/* 移动平均滤波器 */
typedef struct {
    float *buffer;
    uint16_t window_size;
    uint16_t index;
    float sum;
    bool filled;
} moving_avg_t;

void ma_init(moving_avg_t *ma, float *buf, uint16_t window_size);
float ma_process(moving_avg_t *ma, float input);
void ma_reset(moving_avg_t *ma);

/* IIR滤波器（双二阶，Biquad） */
typedef struct {
    float b0, b1, b2;     /* 前馈系数 */
    float a1, a2;         /* 反馈系数（a0归一化为1） */
    float x1, x2;         /* 输入延迟 */
    float y1, y2;         /* 输出延迟 */
} iir_biquad_t;

void iir_biquad_init(iir_biquad_t *iir, float b0, float b1, float b2,
                      float a1, float a2);
float iir_biquad_process(iir_biquad_t *iir, float input);

#endif /* DIGITAL_FILTER_H */
```

```c
/* digital_filter.c */
#include "digital_filter.h"
#include <string.h>

/* --- FIR 滤波器 --- */
void fir_init(fir_filter_t *f, float *coeff, float *buf, uint16_t order)
{
    f->coeff = coeff;
    f->buffer = buf;
    f->order = order;
    fir_reset(f);
}

void fir_reset(fir_filter_t *f)
{
    memset(f->buffer, 0, f->order * sizeof(float));
    f->index = 0;
}

float fir_process(fir_filter_t *f, float input)
{
    /* 写入新样本到延迟线 */
    f->buffer[f->index] = input;

    /* 卷积计算 */
    float output = 0.0f;
    uint16_t idx = f->index;

    for (uint16_t i = 0; i < f->order; i++) {
        output += f->coeff[i] * f->buffer[idx];
        if (idx == 0) {
            idx = f->order - 1;
        } else {
            idx--;
        }
    }

    /* 更新索引 */
    f->index++;
    if (f->index >= f->order) {
        f->index = 0;
    }

    return output;
}

/* --- 移动平均滤波器 --- */
void ma_init(moving_avg_t *ma, float *buf, uint16_t window_size)
{
    ma->buffer = buf;
    ma->window_size = window_size;
    ma_reset(ma);
}

void ma_reset(moving_avg_t *ma)
{
    memset(ma->buffer, 0, ma->window_size * sizeof(float));
    ma->index = 0;
    ma->sum = 0.0f;
    ma->filled = false;
}

float ma_process(moving_avg_t *ma, float input)
{
    /* 减去被替换的旧值 */
    ma->sum -= ma->buffer[ma->index];
    /* 加上新值 */
    ma->buffer[ma->index] = input;
    ma->sum += input;

    ma->index++;
    if (ma->index >= ma->window_size) {
        ma->index = 0;
        ma->filled = true;
    }

    /* 平均 */
    uint16_t count = ma->filled ? ma->window_size : ma->index;
    return ma->sum / (float)count;
}

/* --- IIR 双二阶滤波器 --- */
void iir_biquad_init(iir_biquad_t *iir, float b0, float b1, float b2,
                      float a1, float a2)
{
    iir->b0 = b0;
    iir->b1 = b1;
    iir->b2 = b2;
    iir->a1 = a1;
    iir->a2 = a2;
    iir->x1 = 0.0f;
    iir->x2 = 0.0f;
    iir->y1 = 0.0f;
    iir->y2 = 0.0f;
}

float iir_biquad_process(iir_biquad_t *iir, float input)
{
    /* 直接形式I (Direct Form I) */
    float output = iir->b0 * input
                 + iir->b1 * iir->x1
                 + iir->b2 * iir->x2
                 - iir->a1 * iir->y1
                 - iir->a2 * iir->y2;

    /* 更新延迟 */
    iir->x2 = iir->x1;
    iir->x1 = input;
    iir->y2 = iir->y1;
    iir->y1 = output;

    return output;
}
```

### 12.11 PWM DAC 驱动

```c
/* pwm_dac.h */
#ifndef PWM_DAC_H
#define PWM_DAC_H

#include <stdint.h>
#include <stdbool.h>

typedef struct {
    uint32_t timer_base;
    uint32_t channel;
    uint32_t pwm_freq_hz;
    uint32_t resolution_bits;
    uint32_t timer_clock_hz;
} pwm_dac_config_t;

bool pwm_dac_init(const pwm_dac_config_t *cfg);
void pwm_dac_set_voltage(const pwm_dac_config_t *cfg,
                          float voltage, float vref);
void pwm_dac_set_raw(const pwm_dac_config_t *cfg, uint16_t value);

#endif /* PWM_DAC_H */
```

```c
/* pwm_dac.c */
#include "pwm_dac.h"

/* 外部PWM函数声明 */
extern void pwm_init_channel(uint32_t timer_base, uint32_t channel,
                              uint32_t freq_hz, uint32_t resolution);
extern void pwm_set_compare(uint32_t timer_base, uint32_t channel,
                             uint32_t value);
extern void pwm_start(uint32_t timer_base);
extern void pwm_stop(uint32_t timer_base);

bool pwm_dac_init(const pwm_dac_config_t *cfg)
{
    if (cfg->resolution_bits < 1 || cfg->resolution_bits > 16) {
        return false;
    }

    /* 计算PWM频率和分辨率 */
    uint32_t max_val = (1U << cfg->resolution_bits) - 1;
    uint32_t required_freq = cfg->pwm_freq_hz;

    /* 验证：fpwm * 2^resolution <= timer_clock */
    uint32_t required_clock = required_freq * (max_val + 1);
    if (required_clock > cfg->timer_clock_hz) {
        return false;  /* 时钟频率不足 */
    }

    pwm_init_channel(cfg->timer_base, cfg->channel,
                     cfg->pwm_freq_hz, cfg->resolution_bits);
    pwm_start(cfg->timer_base);
    return true;
}

void pwm_dac_set_voltage(const pwm_dac_config_t *cfg,
                          float voltage, float vref)
{
    if (voltage < 0.0f) voltage = 0.0f;
    if (voltage > vref) voltage = vref;

    uint32_t max_val = (1U << cfg->resolution_bits) - 1;
    uint16_t raw = (uint16_t)((voltage / vref) * max_val + 0.5f);
    pwm_dac_set_raw(cfg, raw);
}

void pwm_dac_set_raw(const pwm_dac_config_t *cfg, uint16_t value)
{
    uint32_t max_val = (1U << cfg->resolution_bits) - 1;
    if (value > max_val) {
        value = (uint16_t)max_val;
    }
    pwm_set_compare(cfg->timer_base, cfg->channel, value);
}
```

## 核心Takeaway与延伸阅读

### 核心要点

1. **ADC选择取决于应用需求**：SAR ADC适合中速应用（1kSPS~5MSPS, 10~16位），Sigma-Delta ADC适合高精度低速测量（24位, 几十SPS）。过采样可以通过4倍增加1位有效分辨率。

2. **Nyquist采样定理是硬性约束**：$$f_s \geq 2f_{\text{max}}$$ 是避免混叠的必要条件。实际工程中，采样率通常取信号最高频率的5~10倍，并配合抗混叠滤波器使用。

3. **PID是工业控制的"80%解决方案"**：90%以上的工业控制器使用PID。理解P/I/D三项的物理意义和Ziegler-Nichols整定方法，可以解决大多数控制问题。抗饱和是PID实现中的关键细节。

4. **FIR vs IIR的权衡**：FIR滤波器始终稳定、线性相位，但需要更多阶数（计算量更大）来实现陡峭的过渡带；IIR滤波器阶数低、计算量小，但相位非线性且可能不稳定。嵌入式系统通常优先选择FIR或移动平均。

5. **数字滤波器是噪声抑制的基本工具**：移动平均滤波器实现最简单，N点平均使白噪声功率降低N倍。在ADC采样后加一个简单的移动平均，往往能显著改善测量质量。

6. **传感器融合提升系统鲁棒性**：互补滤波器是融合加速度计和陀螺仪的简单方法；卡尔曼滤波器提供最优估计但需要系统模型和噪声协方差信息。

### 延伸阅读

- Alan V. Oppenheim and Ronald W. Schafer, "Discrete-Time Signal Processing," 3rd Edition, Pearson, 2010. 数字信号处理的圣经。
- Karl J. Astrom and Tore Hagglund, "Advanced PID Control," ISA, 2006. PID控制的权威著作。
- Steven W. Smith, "The Scientist and Engineer's Guide to Digital Signal Processing," California Technical Publishing, 1997. 免费在线资源，DSP入门的最佳读物之一。
- Bonnie Baker, "A Baker's Dozen: Real Analog Solutions for Digital Designers," Newnes, 2005. ADC/DAC实践的精华。
- P. Koopman, "Better Embedded System Software," Chapter 28: 模拟I/O和信号处理。

## 练习与思考

1. **ADC参数计算**：某12位SAR ADC，参考电压3.3V，采样率1MSPS。计算：(a) 1 LSB对应的电压；(b) 理想SNR；(c) 若实际SINAD为68dB，计算ENOB；(d) 对10kHz正弦波做16倍过采样后，ENOB可以提高多少？

2. **抗混叠滤波器设计**：设计一个二阶Sallen-Key低通滤波器作为抗混叠滤波器，ADC采样率为100kSPS，信号带宽为10kHz。确定截止频率并计算在Nyquist频率（50kHz）处的衰减（dB）。

3. **PID参数整定**：使用Ziegler-Nichols临界比例度法整定一个温度控制系统。实验测得临界增益 $$K_u = 2.5$$，振荡周期 $$T_u = 120$$ 秒。计算PI控制和PID控制的参数（$$K_p, T_i, T_d$$）。

4. **FIR滤波器设计**：设计一个21阶FIR低通滤波器，截止频率为100Hz，采样率为1kHz。使用Hamming窗设计滤波器系数（可用Python/MATLAB辅助计算），并分析滤波器的幅频响应。

5. **PWM DAC分析**：使用16位PWM（$$f_{\text{PWM}} = 50\text{kHz}$$, $$V_{\text{DD}} = 3.3\text{V}$$）和RC低通滤波器实现DAC。要求输出纹波小于5mV。请计算：(a) RC滤波器的截止频率和R/C参数；(b) 输出电压的建立时间（达到99%最终值）；(c) 此DAC的有效分辨率（考虑纹波）。

6. **传感器融合**：使用互补滤波器融合陀螺仪和加速度计数据计算俯仰角。陀螺仪角速度 $$\omega = 5.2^\circ/\text{s}$$，加速度计推算角度 $$\theta_{\text{accel}} = 30.5^\circ$$，上一时刻估计角度 $$\hat{\theta}_{\text{prev}} = 30.0^\circ$$，$$\Delta t = 0.01\text{s}$$, $$\alpha = 0.98$$。计算当前时刻的融合角度。

---

**章节导航**：[上一章：并发与实时调度](ch11_并发与实时调度.md) | [下一章：嵌入式网络与鲁棒性](ch13_嵌入式网络与鲁棒性.md)