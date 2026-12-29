# 系统账号特权列表

<!--Kit: Basic Services Kit-->
<!--Subsystem: Account-->
<!--Owner: @steven-q-->
<!--Designer: @JiDong-CS1-->
<!--Tester: @pan9f-->
<!--Adviser: @zengyawen-->

下表内容为系统账号授权模块可授权的特权。

> **说明：**
>
> 特权的可用性取决于当前系统版本是否已部署该特权的配置。若系统版本未包含该特权配置，调用[authorization.getAuthorizationManager().requestAuthorization](js-apis-osAccount-authorization.md#requestauthorization)时将返回[AUTHORIZATION_NOT_SUPPORTED](js-apis-osAccount-authorization.md#authorizationresultcode)。

| 特权                                      | 特权值                                   | 说明                           |有效期                           |关联的权限                           |
| ----------------------------------------- | ---------------------------------------- | ------------------------------ |------------------------------ |------------------------------ |
| ohos.privilege.operate_raw_net_packets | PRIVILEGE_OPERATE_RAW_NET_PACKETS        | 操作原始网络包的特权。 |与被授权进程的生命周期相绑定| ohos.permission.kernel.NET_RAW|
| ohos.privilege.monitor_raw_usb_packets | PRIVILEGE_MONITOR_RAW_USB_PACKETS        | 监听原始USB数据包的特权。 |与被授权进程的生命周期相绑定| ohos.permission.kernel.USB_CAPTURE|
| ohos.privilege.monitor_raw_bluetooth_packets | PRIVILEGE_MONITOR_RAW_BLUETOOTH_PACKETS | 监控原始蓝牙报文的特权。授权后，允许应用直接监听本机蓝牙数据包的收发，包括读取蓝牙端点数据、监控蓝牙总线流量。该能力可用于蓝牙抓包、协议分析和性能测试。<br>**说明：** 该特权允许应用读取本机全部蓝牙设备的通信数据，请谨慎授权。<br> **起始版本：** 26.1.0  |与被授权进程的生命周期相绑定| ohos.permission.ACCESS_BLUETOOTH|
