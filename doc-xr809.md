![](../image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | [产品](./Products) | [下载](./Download) | [开发指南](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们) | [购买样品](./Store)

---
[芯片](./Products) > XR809

# XR809<br>- IEEE 802.11b/g/n 2.4G WLAN MCU<br>- 应用于IoT领域MCU的网络连接
* [概述](#概述)
* [亮点](#亮点)
* [特性](#特性)
* [框图](#框图)
* [应用](#应用)
* [资料下载](#资料下载)
---
## 概述
XR809是一个全集成单芯片2.4GHz WLAN 微处理器，其内部集成ARM Cortex-M4F CPU，低功耗802.11b/g/n无线网络子系统及低功耗电源管理系统。其可被用于MCU的网络连接应用，其内部集成一个网络处理器，实现TCP/IP网络协议栈，并通过高速UART或SPI接口实现与外部主端CPU通信。

## 亮点
* 集成高性能MCU内核，并配备384KB SRAM和16Mbit Flash
* 集成硬件加解密引擎，保障数据传输与存储的安全
* 外围BOM精简让产品设计更简单
* 领先的低功耗水平使得应用电池周期更持久
* 支持FreeRTOS/AliOS-Things/RT-Thread多种操作系统
* 支持多云在线
* 支持快速启动连接网络

## 特性
* 平台
  * ARM Cortex-M4F内核，最高160MHz运行频率
  * 内置384KB SRAM和16Mbit Flash
  * 集成4通道DMA
  * 支持低功耗RTC模式
  * 集成2Kbit efuse
  * 6mm x 6mm 52pin QFN封装
* 加解密引擎
  * 支持AES ECB/CBC/CTR，128/192/256位秘钥
  * 支持DES/3DES
  * 支持MD5/SHA/SHA256/CRC16/CRC32/PRNG
* 外设
  * 2路SPI，2路UART，1路I2C，1路SDIO，IrDA
  * 4路PWM，3路ADC，GPIO若干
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
* 其他
  * 工作温度-40\~85℃， 存储温度-40\~135℃
  * ESD HBM ±4000V，CDM ±800V

## 框图
![](./image/XR809_BD.jpg)

## 应用
* 串口WiFi应用
* BLE，ZigBee网关
* 物联网智能灯，开关等

## 资料下载
* 芯片资料  
[XR809_Product_Brief_V1.0.pdf](./doc/XR809/XR809_Product_Brief_V1.0.pdf)  
[XR809_Datasheet_V1.1.pdf](./doc/XR809/XR809_Datasheet_V1.1.pdf)  
[XR809_PIN_Multiplexing.pdf](./doc/XR809/XR809_PIN_Multiplexing.pdf)  
[XR809参考设计](./doc/XR809/hdk/XR809_Ref_Design.zip)  

* 证书/报告  
[XR809_阿里IoT技术认证证书.pdf](./doc/XR809/XR809_AliOS-Things.pdf)  
[XR809_ROHS2.0_20181206.pdf](./doc/XR809/XR809_ROHS2.0_20181206.pdf)

* SDK  
**官方SDK:** [https://github.com/XradioTech/XR809SDK](https://github.com/XradioTech/XR809SDK)  
**AliOS-Things:** [https://github.com/alibaba/AliOS-Things](https://github.com/alibaba/AliOS-Things)

