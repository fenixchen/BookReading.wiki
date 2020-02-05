# 一. 蓝牙

## 应用结构

- 短距离通信系统
- 特性
  - 鲁棒性
  - 低功耗
  - 低成本
- 两种技术
  - 经典蓝牙
  - 蓝牙低功耗
- ESP32 同时支持

## 整体结构

### 控制器(Controller)

- PHY
- Baseband
- Link Controller
- Link Manager
- Device Manager
- HCI
- 硬件接口管理
- 链路管理

### 主机(Host)

- L2CAP
- SMP
- SDP
- ATT
- GATT
- GAP
- 构建了了向应⽤用层提供接⼝口的基础
- 方便应⽤层对蓝⽛牙系统的访问

## 关系结构

- 主机和控制器在统一宿主

  - 在 ESP32 的系统上，选择 BLUEDROID 为蓝牙主机，并通过 VHCI（软件实现的虚拟 HCI 接⼝口）接口，访问控制器
  - 不需要额外连接运行蓝牙主机的  PC 或其它主机设备

- 主机和控制器在不同宿主

  - 此时设备将单纯作为蓝⽛牙控制器器使⽤用
  - 一个运行行蓝⽛牙主机的设备（如运⾏行  BlueZ 的 Linux PC、运⾏行行 BLUEDROID 的 Android 等）

- 认证模式

  - 使用BQB的控制器测试

  - 作为DUT

  - 通过UART作为IO口

  - 接上认证PC, 完成认证

    

## 蓝牙运⾏环境  

### 蓝牙任务

- BTC
- BTU
- HCI UPWARD
- HCI DOWNWARD

## 框架

### 控制器

- 支持4.2版本
- H4协议
- HCI
- Link Manager
- Link Controller
- Device Manager
- HW Interface

![image-20200204210723746](BT%20Arch.assets/image-20200204210723746.png)

## BLUEDROID

- 蓝⽛主机 
- Classic BT + BLE
- BTU层:蓝牙底层协议栈处理(L2CAP, GATT/ATT, SMP, GAP)
- BTC层: 向应用层提供结构支持, GATT规范

# 经典蓝牙

- 协议栈源自BLUEDROID

## 架构

- 底层: 主机协议栈通过HCI接口, 与双模控制器通信
- 上层:主机协议栈提供协议栈管理和规范的API
- 规范: GAP, A2DP(SNK), AVRCP(CT)
- 协议: L2CAP, SDP, ADVTP, AVCTP

![image-20200204211147546](BT%20Arch.assets/image-20200204211147546.png)

## L2CAP

- 蓝⽛逻辑链路路控制和适配协议 
- OSI 2层协议
- 支持上层

