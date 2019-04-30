![](../image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | [产品](./Products) | [下载](./Download) | [开发指南](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们) | [购买样品](./store)

---
[芯片](./Products) > XR871GT

# XR871GT<br>- IEEE 802.11b/g/n 2.4G WLAN SoC<br>- 超低功耗无线MCU
* [概述](#概述)
* [亮点](#亮点)
* [特性](#特性)
* [框图](#框图)
* [应用](#应用)
* [资料下载](#资料下载)
---
## 概述
XR871GT是一个全集成单芯片2.4GHz WLAN 微处理器，其内部集成ARM Cortex-M4F CPU，低功耗802.11b/g/n无线网络子系统及低功耗电源管理系统。其可被用于MCU的网络连接应用，其内部集成一个网络处理器，实现TCP/IP网络协议栈。**其低功耗设计能够让XR871GT实现超低功耗连接网络待机(<500uA)应用**。

## 亮点
* 集成高性能MCU内核，并配备448KB SRAM，满足多种复杂场景应用
* 集成硬件加解密引擎，保障数据传输与存储的安全
* 超低功耗待机和联网表现
* 支持快速启动连接网络
  
## 特性
* 平台
  * ARM Cortex-M4F内核，最高**192MHz**运行频率
  * 内置**448KB SRAM**
  * 支持低功耗RTC模式
  * 集成2Kbit efuse
  * 6mm x 6mm 52pin QFN封装
* 加解密引擎
  * 支持AES ECB/CBC/CTR，128/192/256位秘钥
  * 支持DES/3DES
  * 支持MD5/SHA/SHA256/CRC16/CRC32/PRNG
* 外设
  * 2路SPI，3路UART，2路I2C，1路SDIO，IrDA
  * 8路PWM，8路ADC，GPIO若干
  * **1xI2S，1xDMIC，1xCSI**
* WLAN
  * 兼容802.11b/g/n标准
  * 2.4G 1T1R，最高速率72Mbps
  * 支持WPA/WPA2 personal，支持WPS2.0
  * 集成LNA, PA和T/R Switch
  * 支持STA，AP，Mornitor模式
  * 集成TCP/IP协议栈，集成supplicant工具
* 电源
  * 单电源输入，宽电压范围2.7V-5.5V支持
  * 集成200mA 3.3VLDO，可用于外设供电
  * 内置DC-DC和LDO供内部电路使用
  * 支持低电检测
  * 支持系统关机/休眠状态唤醒
* 时钟
  * 24MHz XTAL
  * 32768低频时钟
* 功耗
  * **RX 22mA@3.6V， TX 131mA@3.6V**
  * **DTIM10 200uA@3.6V**
  * **Deepsleep 10uA@3.6V**

* 其他
  * 工作温度-40\~85℃， 存储温度-40\~135℃
  * ESD HBM ±4000V，CDM ±800V

## 框图
![](./image/XR871_BD.jpg)

## 应用
* 电池类低功耗IPC
![](./image/XR871GT-LPIPC.png)
* 电池类低功耗传感器
* 低功耗网关

## 资料下载
* 芯片资料  
[XR871_Product_Brief_V1.0.pdf](./doc/XR871/XR871_Product_Brief_V1.0.pdf)  
[XR871_Datasheet_V1.21.pdf](./doc/XR871/XR871_Datasheet_V1.21.pdf)  
[XR871_User_Manual_V1.0.pdf](./doc/XR871/XR871_User_Manual_V1.0.pdf)  
[XR871_PIN_Multiplexing.pdf](./doc/XR871/XR871_PIN_Multiplexing.pdf)  
[XR871GT参考设计](./doc/XR871/hdk/XR871GT_Ref_Design.zip)  

* 证书/报告  
[XR871_阿里IoT技术认证证书](./doc/XR871/XR871_AliOS-Things.pdf)  
[XR871GT-ROHS2.0-EN-20180523.pdf](./doc/XR871/XR871GT-ROHS2.0-EN-20180523.pdf)  
[XR871GT-ROHS2.0-CN-20180523.pdf](./doc/XR871/XR871GT-ROHS2.0-CN-20180523.pdf) 

* 参考设计
  
* SDK  
**官方SDK:** [https://github.com/XradioTech/XR871SDK](https://github.com/XradioTech/XR871SDK)  
**AliOS-Things:** [https://github.com/alibaba/AliOS-Things](https://github.com/alibaba/AliOS-Things)

