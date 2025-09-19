---
title: CANBus使用说明
---
## 说明
KiriPNP支持多个控制板协同工作，KiriPNP推荐通过单条`CAN`和各个控制板进行连接，CANBus具有良好的抗干扰性和稳定性，非常适合贴片机会受到电机、气泵、电磁阀等电磁干扰，且存在多个控制板需要连接的场景。
## 限制
在Windows上，通常使用USB转CAN设备提供一个CAN总线网络，我们建议使用独立的USB转CAN设备，而不是使用Klipper自带的`CAN Bridge`，因为目前KiriPNP使用的上游库[libusb](https://github.com/libusb/libusb)并不支持Windows上的热插拔事件监听，而Klipper自带的CAN桥会在重启时丢失设备。

## 验证CANBus
KiriPNP遵循Linux的`gs_usb`规范且仅识别`VID=0x1d50, PID=0x606f`的设备，通常遵循该规范的USB To CAN设备都能正常运行，但KiriPNP会优先确保和适配 [candleLight_fw](https://github.com/candle-usb/candleLight_fw) 的固件设备。

要验证是否正常识别USB To CAN设备，请打开Windows`设备管理器`，找到`通用串行总线设备`，查看是否存在相应设备，且验证PID和VID是否匹配。

![[Pasted image 20250822064957.png]]
![[Pasted image 20250822065016.png]]


## 注意事项

### 1. CANBus接线方式
>如果您使用的控制板是按照KiriPNP控制板规范设计的，则接线端子有CAN_IN和CAN_OUT，按照通用接线指导所述接线即可

正如KiriPNP控制板设计指导中所述，KiriPNP使用的CANBus通过菊花链形式进行连接，而非简单的随意并线。

通常的资料所述的CAN连接方式如下图所示
![[Pasted image 20250822060444.png]]
该图仅标识逻辑链接，而非真实的物理连接，物理连接应遵守以下示意图：
![[Pasted image 20250822060930.png]]
在技术手册中通常要求CAN分支不得超过0.3m(30cm)，考虑到PCB内走线和留有余量，外部分支线缆长度不推荐超过15cm。
![[Pasted image 20250822061809.png]]

⚠ **你不应该使用任何如下图所示的CAN Hub器件，其会严重影响CAN信号质量，KiriPNP不接受使用了任何此类设备的通信相关异常反馈。**
![[Pasted image 20250822061414.png]]
![[Pasted image 20250822063941.png]]
其等效电路变为了，而CANBus规范规定支路信号线长不得超过0.3m(30cm)
![[Pasted image 20250822061720.png]]


### 2. 使用屏蔽双绞线
CANBus传输的信号为差分信号，而差分信号对于共模干扰有非常好的抑制效果，而相互缠绕的导线（双绞线）可以有效抵消外部电磁干扰，因为干扰信号在两根导线上产生的效果几乎相等，并且可以被差分电路识别和消除。

通常来说，遵循KiriPNP控制板设计规范的控制板使用的为8芯网线，如果需要手动走线建议选择4芯的屏蔽双绞线。

> 如果考虑经济方面的话，使用不带屏蔽层的平行线（如FPC排线、护套线、普通的双芯电缆线等）通常也可以正常使用。

### 3. 远离感性设备
通常贴片机中，常见的比较大的干扰源有：
* 步进电机或伺服电机
* 步进电机或伺服电机驱动器
* 真空气泵
* 飞达电机
* 电磁阀
CANBus的走线应尽量远离上述设备。

