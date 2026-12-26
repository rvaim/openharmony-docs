# OH_TrafficFilter_UdpTproxyRule

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

```c
typedef struct OH_TrafficFilter_UdpTproxyRule {...} OH_TrafficFilter_UdpTproxyRule
```

## 概述

UDP透明代理重定向规则。将匹配的UDP报文透明重定向到本地监听Socket。规则添加成功后，使用[OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd)获取监听Socket fd并接收被重定向的报文。

初始化规则：调用[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)之前，调用者必须将该结构体清零（例如使用memset），然后将[size](#成员变量)设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_UdpTproxyRule)。

二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）：系统通过[size](#成员变量)来确定哪些字段可以被安全读取。如果[size](#成员变量)小于当前接口所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果[size](#成员变量)大于系统已知的大小，多余的字段将被忽略。

失败规则：如果[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)返回错误，不保证规则已被添加或生效。调用者应在假设规则生效之前检查返回值。

**起始版本：** 26.1.0

**相关模块：** [TrafficFilter](capi-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t size | 调用者分配的结构体实际大小。<br>**起始版本：** 26.1.0 |
| uint32_t priority | 优先级（数值越小优先级越高，规则与报文过滤器相同）。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) hookPoint | 钩子点，指定规则在网络协议栈中生效的位置（仅支持PREROUTING和OUTPUT），参见[OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) srcIp | 源IP匹配条件。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) srcPort | 源端口匹配条件。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) dstIp | 目的IP匹配条件。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) dstPort | 目的端口匹配条件。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) inInterface | 入接口匹配条件。<br>**起始版本：** 26.1.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) outInterface | 出接口匹配条件，仅当钩子点为OUTPUT时有效。<br>**起始版本：** 26.1.0 |
| uint32_t uidStart | 应用UID范围起始值，取值范围为[0, UINT32_MAX]（UINT32_MAX表示任意UID）。仅当钩子点为OUTPUT时支持UID匹配。<br>**起始版本：** 26.1.0 |
| uint32_t uidEnd | 应用UID范围结束值，取值范围为[0, UINT32_MAX]（UINT32_MAX表示任意UID），通常需大于等于uidStart（应用UID范围起始值）。<br>**起始版本：** 26.1.0 |
| uint8_t srcMac[6] | 匹配源MAC地址，仅当srcMacEnabled非零时有效。仅当钩子点为PREROUTING时支持。<br>**起始版本：** 26.1.0 |
| uint8_t srcMacEnabled | 是否启用源MAC地址匹配。0表示禁用，非0表示启用。<br>**起始版本：** 26.1.0 |
| uint16_t tproxyLocalPort | 透明代理监听端口。0表示由系统自动分配；自动分配时，可通过[OH_TrafficFilter_GetTproxyFd()](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd)获取fd后调用getsockname()查询实际端口。<br>**起始版本：** 26.1.0 |
| uint32_t tproxyMark | 透明代理标记，用于唯一标识一条UDP透明代理重定向规则。系统内部将该编号映射为防火墙标记（fwmark）值，调用者无需关注。<br>- 取值范围为[0, 255]，默认值为0，表示由系统自动分配。同时配置多条规则时，索引需互不相同。<br>- 当索引已被占用或透明代理规则数量已达上限时，调用[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)返回[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)；当索引不在[0, 255]范围内时返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0 |
| uint32_t tproxyTableId | 透明代理路由表编号，用于唯一标识一条UDP透明代理重定向规则的路由表。系统内部将该编号映射为路由表ID，调用者无需关注。<br>- 取值范围为[0, 255]，默认值为0，表示由系统自动分配。同时配置多条规则时，索引需互不相同。<br>- 当索引已被占用或透明代理规则数量已达上限时，调用[OH_TrafficFilter_AddUdpTproxyRule()](capi-net-trafficfilter-h.md#oh_trafficfilter_addudptproxyrule)返回[OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)；当索引不在[0, 255]范围内时返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0 |
