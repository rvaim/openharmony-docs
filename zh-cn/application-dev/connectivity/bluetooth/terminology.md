---
kits: ["Connectivity Kit / 短距通信服务"]
description: "汇总蓝牙开发常用术语的中英文对照与释义，覆盖A2DP、HFP、HID、MAP、PBAP等Profile，以及BR/EDR、BLE、GATT、RFCOMM、RSSI、MTU等基础概念。"
keywords: [蓝牙术语, Profile, A2DP, HFP, HID, GATT, RFCOMM, RSSI, MTU]
doctype: glossary
status: active
---

# 蓝牙术语

<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @enjoy_sunshine-->
<!--Designer: @tangjia15-->
<!--Tester: @wangfeng517-->
<!--Adviser: @zhang_yixin13-->

## A

### Advanced Audio Distribution Profile (A2DP)；增强音频分发协议

支持传输高品质音频，适用于蓝牙耳机、音箱等设备的音乐播放场景。该协议定义了2种角色：[A2DP Source](#a2dp-source音频源端)和[A2DP Sink](#a2dp-sink音频接收端)。

### A2DP Sink；音频接收端

[A2DP](#advanced-audio-distribution-profile-a2dp增强音频分发协议)协议中的音频接收设备，负责解码并播放音频。典型设备如：蓝牙耳机、音箱等。

### A2DP Source；音频源端

[A2DP](#advanced-audio-distribution-profile-a2dp增强音频分发协议)协议中的音频源设备端，负责编码并发送音频数据。典型设备如：手机、平板等。

### Asynchronous Connectionless Link (ACL)；异步无连接链路

在蓝牙子系统中，表示设备间物理链路的连接情况。

## B

### Basic Rate (BR)；蓝牙基础速率

是一种蓝牙无线通信技术，用来表示传统蓝牙，主要用于文件和音频流的传输场景。

### Bluetooth Low Energy (BLE)；低功耗蓝牙

从蓝牙4.0开始支持的协议，相比于传统蓝牙，是支持低功耗、长续航的蓝牙通信技术。

### Bluetooth Special Interest Group (SIG)；蓝牙技术联盟

发布蓝牙技术规范的组织。开发者可以在其官网获取详细的蓝牙技术文档。

## C

### Characteristic；特征值

[GATT](#generic-attribute-profile-gatt通用属性协议)服务（[Service](#service服务)）的核心数据单元，是GATT通信中数据读写和通知的基本单位，通过[UUID](#universally-unique-identifier-uuid通用唯一标识符)唯一标识。

## D

### Descriptor；描述符

[GATT](#generic-attribute-profile-gatt通用属性协议)特征值（[Characteristic](#characteristic特征值)）的数据单元，用于描述特征值的附加信息和属性，可进行数据读写，通过[UUID](#universally-unique-identifier-uuid通用唯一标识符)标识。

## E

### Enhanced Data Rate (EDR)；蓝牙增强数据速率

是蓝牙[BR](#basic-rate-br蓝牙基础速率)的增强版本，具有更高的数据传输速率，和BR统称为传统蓝牙。

## G

### Generic Attribute Profile (GATT)；通用属性协议

是[BLE](#bluetooth-low-energy-ble低功耗蓝牙)的核心协议，定义了基于服务（[Service](#service服务)）、特征值（[Characteristic](#characteristic特征值)）和描述符（[Descriptor](#descriptor描述符)）进行蓝牙通信和传输数据的机制。

## H

### Hands-Free Unit (HF)；免提设备

[HFP](#hands-free-profile-hfp免提协议)协议中的免提设备，是蓝牙通话音频中的远程控制端‌，提供物理交互界面（如按钮）及音频输入/输出（如麦克风、扬声器）。典型设备如：蓝牙耳机、车载蓝牙等。

### Hands-Free Profile (HFP)；免提协议

用于实现蓝牙设备间的免提通话，支持双向语音通话和控制等功能。该协议定义了2种角色：[HFP AG](#hands-free-audio-gateway-hfp-ag音频网关)和[HF](#hands-free-unit-hf免提设备)。

### Hands-Free Audio Gateway (HFP AG)；音频网关

[HFP](#hands-free-profile-hfp免提协议)协议中的音频网关，是蓝牙通话音频中的音频处理中心，负责通话控制（如执行接听/挂断指令）、管理音频输入/输出等功能。典型设备如：手机、平板等。

### Human Interface Device Profile (HID)；人机接口协议

为传统蓝牙设计。可用于实现蓝牙无线人机交互设备连接间的低延迟双向通信。例如：键盘、鼠标、游戏手柄等设备与主机（如手机、平板）间传输数据。该协议定义了2种角色：[HID Host](#hid-host人机接口主机)和[HID Device](#hid-device人机接口设备)。

在HID协议中，数据传输通道分为2种，分别是中断通道和控制通道。其中中断通道用于传输单向低延迟实时数据；控制通道用于传输双向可靠实时数据，包含以下三种请求：
- GET_REPORT：表示HID主机发起的数据读取请求，用于获取HID设备的状态信息。
- SET_REPORT：表示HID主机发起的数据写入请求，用于向HID设备发送控制指令。
- SET_PROTOCOL：表示HID主机发起的协议模式切换请求。

### HID Device；人机接口设备

[HID](#human-interface-device-profile-hid人机接口协议)设备，是向[HID Host](#hid-host人机接口主机)设备提供人机数据输入/输出的设备。典型设备如：鼠标、键盘等。

### HID Host；人机接口主机

[HID](#human-interface-device-profile-hid人机接口协议)主机设备，负责接收和处理[HID Device](#hid-device人机接口设备)的输入数据，并执行对应操作。典型设备如：手机、平板等。

### HID over GATT Profile (HOGP)；基于GATT协议的人机接口规范

基于低功耗蓝牙的GATT协议实现的[HID](#human-interface-device-profile-hid人机接口协议)规范，将传统[HID](#human-interface-device-profile-hid人机接口协议)功能移植到[BLE](#bluetooth-low-energy-ble低功耗蓝牙)设备上复用，兼容键盘、鼠标、自拍杆等[BLE](#bluetooth-low-energy-ble低功耗蓝牙)设备的[HID](#human-interface-device-profile-hid人机接口协议)交互逻辑。

## L

### Logical Link Control and Adaptation Protocol (L2CAP)；逻辑链路控制和适配协议

可支持上层协议和应用的多种传输需求，提供面向连接和无连接的数据服务，并提供多路复用，分段和重组操作。

## M

### Message Access Profile (MAP)；消息访问协议

可用于实现蓝牙设备间的消息同步，支持短信、邮件等数据传输。该协议定义了2种角色：[MCE](#message-client-equipment-mce消息客户端)和[MSE](#message-server-equipment-mse消息服务端)。

### Message Client Equipment (MCE)；消息客户端

[MAP](#message-access-profile-map消息访问协议)协议中的消息客户端，可查看和管理[MSE](#message-server-equipment-mse消息服务端)的消息。典型设备如：车载蓝牙。

### Message Server Equipment (MSE)；消息服务端

[MAP](#message-access-profile-map消息访问协议)协议中的消息服务端，存储原始消息数据（如短信或邮件）。典型设备如‌：手机。

### Maximum Transmission Unit (MTU)；最大传输单元

表示网络中单次传输的最大数据包大小，单位是字节。

## N

### Network Access Point (NAP)；网络接入点

[PAN](#personal-area-network-pan蓝牙个人局域网协议)协议中的网络接入点，充当网关设备，提供互联网接入或本地网络共享功能。典型设备如：手机、平板等。

## O

### Out of Band (OOB)；带外通信

使用独立于主数据通道的其他信道进行信息传输。例如蓝牙设备在配对过程中可以通过WiFi网络或NFC等非蓝牙信道交换安全密钥，从而提升配对的安全性。

### Object Push Profile (OPP)；对象推送协议

基于通用对象交换协议（Generic Object Exchange Profile，GOEP）构建，可用于实现设备间数据（如图片、文档等）传输。

## P

### Personal Area Network (PAN)；蓝牙个人局域网协议

支持设备间网络共享。在该协议中，[NAP](#network-access-point-nap网络接入点)和[PANU](#personal-area-network-user-panu个人局域网用户)是两种核心角色。

### Personal Area Network User (PANU)；个人局域网用户

[PAN](#personal-area-network-pan蓝牙个人局域网协议)协议中的个人局域网用户，作为客户端设备，主动连接[NAP](#network-access-point-nap网络接入点)以获取网络服务。

### Phone Book Access Profile (PBAP)；蓝牙电话簿访问协议

可用于实现蓝牙设备间的电话簿数据同步，支持联系人、通话记录等数据传输。该协议定义了2种角色：[PCE](#phone-book-client-equipment-pce电话簿客户端)和[PSE](#phone-book-server-equipment-pse电话簿服务端)。

### Phone Book Client Equipment (PCE)；电话簿客户端

[PBAP](#phone-book-access-profile-pbap蓝牙电话簿访问协议)协议中的电话簿客户端，作为数据请求方，可获取[PSE](#phone-book-server-equipment-pse电话簿服务端)的电话簿数据。典型设备如：车载蓝牙。

### Phone Book Server Equipment (PSE)；电话簿服务端

[PBAP](#phone-book-access-profile-pbap蓝牙电话簿访问协议)协议中的电话簿服务端，存储原始电话簿数据（如联系人和通话记录）。典型设备如：手机。

### Profile；规范

在蓝牙子系统中，一般特指某种蓝牙技术协议或者能力。例如：[A2DP](#advanced-audio-distribution-profile-a2dp增强音频分发协议)、[HFP](#hands-free-profile-hfp免提协议)和[HID](#human-interface-device-profile-hid人机接口协议)协议等。

### Protocol/Service Multiplexer (PSM)；协议/服务多路复用器

作为[L2CAP](#logical-link-control-and-adaptation-protocol-l2cap逻辑链路控制和适配协议)链路中的参数，用于标识特定服务的数据传输通道。通过PSM区分不同的上层服务，实现一条L2CAP链路上多个服务数据的复用传输。

## R

### Radio Frequency Communication (RFCOMM)；射频通信协议

用于模拟传统的RS232串行通信（一种常见的有线数据传输标准），为上层应用提供一种简单可靠的数据传输方式，支持多个同时连接的通道。

### Received Signal Strength Indicator (RSSI)；接收信号强度指示

通过一个相对值量化无线通信中接收端的信号强度，单位是dBm。可用于评估设备间距离和信号质量。

## S

### Synchronous Connection-Oriented (SCO)；同步面向连接链路

蓝牙协议栈中面向连接的同步数据链路，主要用于传输对时间敏感的音频数据，如语音通话等场景。

### Service Discovery Protocol (SDP)；服务发现协议

蓝牙协议栈中用于服务发现的协议，用于发现和识别其他蓝牙设备支持的服务和能力，在蓝牙配对和连接过程中用于协商通信参数。

### Service；服务

在蓝牙协议中，一般特指[GATT](#generic-attribute-profile-gatt通用属性协议)协议中的服务。是一种包含多个[Characteristic](#characteristic特征值)特征值和所依赖的其他服务的数据结构，表示[BLE](#bluetooth-low-energy-ble低功耗蓝牙)设备的一种能力，通过[UUID](#universally-unique-identifier-uuid通用唯一标识符)唯一标识。

### Serial Port Profile (SPP)；串口通信协议

蓝牙协议栈中基于[RFCOMM](#radio-frequency-communication-rfcomm射频通信协议)提供串口仿真服务的协议，可用于实现蓝牙设备间通信连接和传输数据。

## U

### Universally Unique Identifier (UUID)；通用唯一标识符

是一个128位（16字节）的标准化字符串。在蓝牙技术中，可用于标识不同的[Profile](#profile规范)协议，也可用于[GATT](#generic-attribute-profile-gatt通用属性协议)协议中的服务（[Service](#service服务)）、特征值（[Characteristic](#characteristic特征值)）和描述符（[Descriptor](#descriptor描述符)）。