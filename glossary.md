# 中英术语对照表 (Glossary)

## 嵌入式系统基础

| English | 中文 |
|----------|------|
| embedded system | 嵌入式系统 |
| microcontroller (MCU) | 微控制器 |
| microprocessor | 微处理器 |
| system on chip (SoC) | 片上系统 |
| real-time system | 实时系统 |
| firmware | 固件 |
| bootloader | 引导加载程序 |
| watchdog timer | 看门狗定时器 |
| interrupt | 中断 |
| interrupt service routine (ISR) | 中断服务例程 |
| interrupt vector | 中断向量 |
| interrupt latency | 中断延迟 |
| direct memory access (DMA) | 直接内存访问 |
| memory-mapped I/O | 内存映射I/O |
| GPIO | 通用输入输出 |
| ADC (analog-to-digital converter) | 模数转换器 |
| DAC (digital-to-analog converter) | 数模转换器 |
| PWM (pulse width modulation) | 脉宽调制 |
| UART | 通用异步收发传输器 |
| SPI | 串行外设接口 |
| I2C | 集成电路间总线 |
| CAN (controller area network) | 控制器局域网 |
| FlexRay | FlexRay 总线 |
| JTAG | 联合测试行动组接口 |
| register | 寄存器 |
| program counter (PC) | 程序计数器 |
| stack pointer (SP) | 栈指针 |
| heap | 堆 |
| static analysis | 静态分析 |

## 内存层次结构

| English | 中文 |
|----------|------|
| memory hierarchy | 内存层次结构 |
| cache | 缓存 |
| cache line | 缓存行 |
| cache hit | 缓存命中 |
| cache miss | 缓存未命中 |
| associativity | 关联性 |
| direct-mapped cache | 直接映射缓存 |
| set-associative cache | 组关联缓存 |
| fully associative cache | 全关联缓存 |
| virtual memory | 虚拟内存 |
| TLB (translation lookaside buffer) | 快表/页表缓存 |
| page table | 页表 |
| page fault | 缺页异常 |
| MMU (memory management unit) | 内存管理单元 |
| write-back | 写回 |
| write-through | 写穿 |
| write-allocate | 写分配 |
| LRU (least recently used) | 最近最少使用 |
| prefetch | 预取 |
| coherence | 一致性 |
| DRAM | 动态随机存取存储器 |
| SRAM | 静态随机存取存储器 |
| flash memory | 闪存 |
| ECC (error correcting code) | 纠错码 |
| burst mode | 突发模式 |
| interleaving | 交错 |
| memory bandwidth | 内存带宽 |
| memory latency | 内存延迟 |

## 软件工程

| English | 中文 |
|----------|------|
| software quality | 软件质量 |
| code review / peer review | 代码审查/同行评审 |
| Fagan inspection | Fagan 检查法 |
| unit testing | 单元测试 |
| integration testing | 集成测试 |
| system testing | 系统测试 |
| regression testing | 回归测试 |
| code coverage | 代码覆盖率 |
| static analysis | 静态分析 |
| dynamic analysis | 动态分析 |
| traceability | 可追溯性 |
| requirements engineering | 需求工程 |
| software architecture | 软件架构 |
| statechart | 状态图 |
| spaghetti code | 意大利面条代码 |
| global variable | 全局变量 |
| stack overflow | 栈溢出 |
| buffer overflow | 缓冲区溢出 |
| race condition | 竞态条件 |
| deadlock | 死锁 |
| priority inversion | 优先级反转 |
| mutex (mutual exclusion) | 互斥锁 |
| semaphore | 信号量 |
| rate monotonic scheduling (RMS) | 速率单调调度 |
| EDF (earliest deadline first) | 最早截止时间优先 |
| context switch | 上下文切换 |
| preemptive scheduling | 抢占式调度 |
| cooperative scheduling | 协作式调度 |
| floating point | 浮点数 |
| fixed point | 定点数 |
| checksum | 校验和 |
| CRC (cyclic redundancy check) | 循环冗余校验 |
| endianness | 字节序 |

## 安全与安防

| English | 中文 |
|----------|------|
| safety | 安全（功能安全） |
| security | 安防（信息安全） |
| hazard | 危险 |
| risk | 风险 |
| mishap | 事故 |
| fault | 故障 |
| failure | 失效 |
| error | 错误 |
| SIL (safety integrity level) | 安全完整性等级 |
| HAZOP | 危险与可操作性分析 |
| FMEA (failure mode and effects analysis) | 失效模式与影响分析 |
| FTA (fault tree analysis) | 故障树分析 |
| single point of failure | 单点故障 |
| redundancy | 冗余 |
| fail-safe | 故障安全 |
| fail-operational | 故障运行 |
| defense in depth | 纵深防御 |
| IEC 61508 | IEC 61508 功能安全标准 |
| ISO 26262 | ISO 26262 汽车功能安全标准 |
| UL 4600 | UL 4600 自动驾驶安全标准 |
| SOTIF | 预期功能安全 |
| safety case | 安全案例 |
| security plan | 安全计划 |
| threat model | 威胁模型 |
| vulnerability | 漏洞 |
| cryptography | 密码学 |
| authentication | 认证 |
| least privilege | 最小权限 |
| secure boot | 安全启动 |
| secure update | 安全更新 |

## 自动驾驶

| English | 中文 |
|----------|------|
| autonomous vehicle (AV) | 自动驾驶车辆 |
| SAE J3016 | SAE J3016 自动驾驶分级 |
| ODD (operational design domain) | 运行设计域 |
| perception | 感知 |
| planning | 规划 |
| control | 控制 |
| sensor fusion | 传感器融合 |
| LiDAR | 激光雷达 |
| edge case | 边缘案例 |
| disengagement | 脱离 |
| robotaxi | 机器人出租车 |
| embodied AI | 具身人工智能 |
| sim-to-real | 仿真到真实 |