![](../image/XRADIOTECHLOGO.png)

 中文 | EN

[主页](./Home) | [产品](./Products) | [下载](./Download) | [开发指南](./Developer) | [FAQ](./FAQ) | [联系我们](./Home#联系我们) | [购买样品](./Store)

---
[模组](./Products-Module) > XR809MD01

# XR809MD01<br>- 单WiFi 2.4GHz无线模块
* [概述](#概述)
* [管脚定义](#管脚定义)
* [资料下载](#资料下载)
---
## 概述
XR809MD01模组是基于XR809芯片设计开发的物联网无线模组，它集成了ARM Cortex-M4F CPU内核，主频高达160MHz，集成384KB SRAM及16Mbit FLASH，其还集成TCP/IP网络协议栈，并带有UART, SPI, I2C, PWM, ADC, SDIO, IR等多种外设接口。XR809MD01可以广泛应用于电工，照明，小家电及智慧家居中的各种应用。

> 注意：XR809更多特性请参考[XR809技术资料](./doc-xr809)

XR809MD01贴片式模组外观尺寸为18mm x 20mm x 0.8mm，集成板载天线。
![](./image/XR809MD01-ZF.png)
<p align="center">模块实物图</p>

|**类别**&emsp;&emsp;|**参数**&emsp;&emsp;&emsp;&emsp;|**说明**&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|
|:---|:---|:---|
|无线参数|标准认证|SRRC|
||WiFi协议|802.11b/g/n|
||频率范围|2400M ~ 2483.5M|
|硬件参数|工作电压|输入VBAT 2.7 ~ 5.5V，输出VCC3V3，3.3V 200mA|
||工作电流|连网平均电流30mA， 200uA@DTIM10|
||工作温度|-40℃ ~ 85℃|
||存储温度|-40℃ ~ 125℃|
||封装尺寸|18mm x 20mm|
||接口功能|UART，SPI，PWM，ADC|
|功能参数|无线网络|STA/AP/MONITOR支持，WPS支持|
||安全机制|WPA/WPA2|
||操作系统|FreeRTOS、AliOS-Things、RT-Thread|

## 管脚定义
![](./image/XR809MD01-SIZE.png)  

|**序号**|**管脚名**|**GPIO**|**说明**&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;|
|:---|:---|:---|:---|
|1|VCC|-|2.7-5.5V供电，建议外部电源输出电流最小500mA|
|2|NC|-|-|
|3|SCK|PA21|SPI-SCK/PWM2|
|4|MISO|PA19|SPI-MOSI/PWM0|
|5|MOSI|PA20|SPI-MISO/PWM1|
|6|CS|PA22|SPI-CS/PWM3|
|7|UART1-TX|PA17|UART1-TX/I2C_SCL|
|8|IO1|PB03|STRAPIO|
|9|GND|-|接地|
|10|IO2|PA16|UART1-RTS/IRTX/IRRX|
|11|UART0-RX|PB01|UART0-RX, 调试串口|
|12|UART0-TX|PB00|UART0-TX, 调试串口|
|13|GND|-|接地|
|14|UART1-RX|PA18|UART1-RX/I2C_SDA|
|15|RST|-|复位信号，低有效|
|16|IO3|PA14|ADC6/IRRX|
|17|IO4|PA07|WAKEUPIO|
|18|GND|-|接地|

## 资料下载
* 模块规格书  
[XR809MD01模块规格书(待定)](./doc/XR809/XR809MD01_Spec_V1.0.pdf)  
[XR809MD01原理图&PCB](./doc/XR809/hdk/XR809MD-01_SCH&PCB.zip)  
 
* 芯片资料  
[XR809_Product_Brief_V1.0.pdf](./doc/XR809/XR809_Product_Brief_V1.0.pdf)  
[XR809_Datasheet_V1.1.pdf](./doc/XR809/XR809_Datasheet_V1.1.pdf)  
[XR809_PIN_Multiplexing.pdf](./doc/XR809/XR809_PIN_Multiplexing.pdf)  
* 证书/报告  
[XR809_阿里IoT技术认证证书.pdf](./doc/XR809/XR809_AliOS-Things.pdf)  
[XR809_ROHS2.0_20181206.pdf](./doc/XR809/XR809_ROHS2.0_20181206.pdf)

* SDK  
**官方SDK:** [https://github.com/XradioTech/XR809SDK](https://github.com/XradioTech/XR809SDK)  
**AliOS-Things:** [https://github.com/alibaba/AliOS-Things](https://github.com/alibaba/AliOS-Things)

