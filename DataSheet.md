# 概述

- 集成2.4GHz WiFI + BT
- 超低功耗, 周期唤醒
- 高集成度, WiFi+BT, 集成了天线, 射频, 功率放大器, 低噪声放大器, 滤波器, 电源管理
- CMOS工艺, 自校准电路

## WiFi特性

- 802.11 bgn
- 802.11n 150Mhz
- WMM
-- Wi-Fi网络中的多媒体应用要求服务质量(QoS)功能
-- 802.11e
-- 接入类型: 语音, 视频, 尽力, 低优先级
- TX/RX A-MPDU, RX A-MSDU
- Immediate Block ACK
- Defragmentation
- Beacon 自动检测
- 4 x Virtual Wi-Fi Interface
- Station/Soft AP/混杂
- 天线分集

## 蓝牙特性

http://www.baluntek.com/news/news.asp?pk=146                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
- 蓝牙4.2(BR/EDR + BLE)
- Class-1/2/3
  - class 1: 100mW, 10m-100m
  - class 2: 2.5mW, 1m-10m
  - class 3: 1mW, 0 - 1m
- EPC(增强型功率控制)
  - 功率控制的调整依据为其RSSI(接收信号强度指示器)值
  - 如果RSSI值降低至一个或多个指定的阀值，功率控制机制会向对方发送增大输出信号强度的请求，以便通信的顺利进行。
  - 反之，则会向对方发送减小输出信号强度的请求，在保证通信正常进行的同时降低功耗。
- 输出功率: +12dBM
  - [DB_AND_DBM](DB_AND_DBM.md)
- NZIF, -97 dBM BLE接收
- 自适应调频AFH
  - 建立在自动信道质量分析基础上的一种频率自适应和功率自适应控制相结合的技术。他能使跳频通信过程自动避开被干扰的跳频频点，并以最小的发射功率、最低的被截获概率，达到在无干扰的跳频信道上长时间保持优质通信的目的
- SDIO/SPI/UART HCI
- UART HCI, 4 Mbps
- 4.2 BR/EDR + BLE双模
- 同步面向连接/扩展同步面向连接(SCO/eSCO)
  - Synchronous Connection Oriented link(SCO)
  - 用保留带宽进行[同步通信](https://baike.baidu.com/item/同步通信/2550433)（[电路交换](https://baike.baidu.com/item/电路交换/2472932)），即两台设备在[LMP](https://baike.baidu.com/item/LMP/8634739)层利用保留[时隙](https://baike.baidu.com/item/时隙/8950864)在[物理信道](https://baike.baidu.com/item/物理信道/3288982)上周期传送传送数据包
- CVSD+SBC音频编解码
  - CVSD(连续可变斜率增量调制)
  - https://blog.csdn.net/wzz4420381/article/details/49330835
  - SBC是sub band code的缩写，也可称为子带编码
  - 在A2DP协议中，SBC算法是默认支持的
  - 蓝牙SBC算法是一种以中等比特率传递高质量音频数据的低计算复杂度的音频编码算法
  - https://blog.csdn.net/ceetoo/article/details/80270574
- Piconet(蓝牙微微网)
  - 用蓝牙(Blue tooth)技术把小范围(10-100m)内装有蓝牙单元(即在支持蓝牙技术的各种电器设备中嵌入的蓝牙模块)的各种电器组成的微型网络，俗称微微网。
  - 一个微微网由2-8个蓝牙单元组成，即可以组成以一个为主、其他2-7个为副的电器组成的微微网。这些电器可以是PC机、打印机、传真机、数码相机、移动电话、笔记本电脑等等。
- 散射网
  - 多个微微网之间还可以互联形成散射网(Scatternet)，从而方便快捷地实现各类设备之间随时随地的通信。
- 传统蓝牙+BLE多设备连接
- 同时广播+扫描

## MCU特性

### CPU和存储

- Xtensa LX6 双核
- 600MIPS
- 448K ROM
- 520K SRAM
- 16KB RTC SRAM
- QSPI支持多个Flash, SRAM
- 始终

### 时钟和定时器

- 8MHz 振荡器, 支持自校准
- RC振荡器, 支持自校准
- 支持外置 2 MHz 至 60 MHz 的主晶振（如果使用 Wi-Fi/蓝牙功能，则目前仅支持 40 MHz 晶振）
- 支持外置 32 kHz 晶振，用于 RTC，支持自校准
- 2 个定时器群组，每组包括 2 个 64-bit 通用定时器和 1 个主系统看门狗
- 1 个 RTC 定时器
- RTC 看门狗

### 外设

- 34 个 GPIO 口
- 12-bit SAR ADC，多达 18 个通道
  - 逐次逼近寄存器型(SAR)模数转换器(ADC)占据着大部分的中等至高分辨率ADC市场。
  - SAR ADC的采样速率最高可达5Msps，分辨率为8位至18位。
  - SAR架构允许高性能、低功耗ADC采用小尺寸封装，适合对尺寸要求严格的系统。
  - 实质上是实现一种二进制搜索算法。所以，当内部电路运行在数兆赫兹(MHz)时，由于逐次逼近算法的缘故，ADC采样速率仅是该数值的几分之一。
  - [SAR ADC简介](SAR_ADC)
  - 2 个 8-bit D/A 转换器
  - 10 个触摸传感器
  - 4 个 SPI
  - 2 个 I²S
  - 2 个 I²C
  - 3 个 UART
  - 1 个 Host SD/eMMC/SDIO
  - 1 个 Slave SDIO/SPI
  - 带有专用 DMA 的以太网 MAC 接口，支持 IEEE 1588
  - CAN2.0
  - IR (TX/RX)
  - 电机 PWM
  - LED PWM，多达 16 个通道
  - 霍尔传感器

### 安全机制

- 安全启动
- flash 加密
- 1024-bit OTP，用户可用的高达 768 bit
- 加密硬件加速器：
  - AES
  - Hash (SHA-2)
  - RSA
  - ECC
    - 基于离散对数的椭圆曲线密码系统提供与RSA类似的安全性，但是具有相对较短的密钥大小
  - 随机数生成器 (RNG)

## 功能框图

![image-20200204201719432](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20200204201719432.png)

# 功能描述

## CPU

- 7 级流水线架构，支持高达 240 MHz 的时钟频率
- 2 byte/3byte 指令
- FPU
- DSP(MAC)
- 70 Interrupt, 32 int vector

## 内部存储

-  448 KB 的 ROM
- 520K IRAM+DRAM
- 8K RTC SRAM. for Deep Sleep, CPU access
- 8K慢速SRAM, for Deep Sleep ULP
- 1K EFuse
- EFlash(16M)

## 外部存储

- 外接多个QSPI Flash
- 外接SRAM
- 支持HW AES, 保护Flash数据
- Cache
- 最大外挂8M SRAM
- 软件修改SRAM和Flash的映射

## 存储器映射

![image-20200204201944070](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20200204201944070.png)

## 通用定时器

- 4  x 64bit

## 看门狗

- 三个定时器
- 2个定时器模块有(MWDT), RTC模块有(RWDT)
- RWDT可以系统复位
-  SPI flash 启动保护；如果在预定时间内，来自 SPI flash 的启动过程没有完成，看门狗会重启整个系统

## 系统时钟

### CPU时钟



## 低功耗设计

### Active 模式

芯片射频处于工作状态。芯片可以接收、发射和侦听信号。

### Modem-sleep 模式

CPU 可运行，时钟可被配置。Wi-Fi/蓝牙基带和射频关闭。

### Light-sleep 模式

CPU 暂停运行。RTC 存储器和外设以及 ULP 协处理器运行。任何唤醒事件（MAC、主机、RTC 定时器或外部中断）都会唤醒芯片。

### Deep-sleep 模式

CPU 和大部分外设都会掉电，只有 RTC 存储器和 RTC 外设处于工作状态。Wi-Fi和蓝牙连接数据存储在 RTC 中。ULP 协处理器可以工作。

### Hibernation 模式

内置的 8 MHz 振荡器和 ULP 协处理器均被禁用。RTC 内存恢复电源被切断。只有1 个位于低速时钟上的 RTC 时钟定时器和某些 RTC GPIO 在工作。RTC 时钟定时器或 RTC GPIO 可以将芯片从 Hibernation 模式中唤醒。

## 超低功耗协处理器 (ULP)

- ULP 处理器和 RTC 存储器在 Deep-sleep 模式下仍保持工作状态。
- 开发者可以将 ULP 协处理器的程序存放在 RTC 慢速存储器中，使其能够在 Deep-sleep 模式下访问外设、内置定时器和内置传感器。
- 在 CPU 需要由外部事件、定时器或者这些事件的组合来唤醒的应用中，可用于保持最低的功耗。