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
- CVSD+SBC音频编解码
- Piconet(蓝牙微微网)
- 散射网
- 传统蓝牙+BLE多设备连接
- 通过广播+扫描


