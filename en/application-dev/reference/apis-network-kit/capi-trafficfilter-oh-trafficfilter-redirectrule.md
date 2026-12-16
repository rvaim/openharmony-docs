# OH_TrafficFilter_RedirectRule

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=c8a485a8c95ad79391c034b731419a803eef4c29 translatedAt=2026-12-15T11:49:48.933Z pushedAt=2026-12-16T07:52:36.363Z nl=1 -->

```c
typedef struct OH_TrafficFilter_RedirectRule {...} OH_TrafficFilter_RedirectRule
```

## Overview

Defines the traffic redirection rule. Defines a TCP traffic redirection rule to redirect matching traffic to a specified proxy server.

Initialization rule: Before calling [OH_TrafficFilter_AddRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule), the caller must clear this struct to zero (for example, using **memset**), and then set [size](#member-variables) to the actual size of the struct allocated by the caller, usually **sizeof(OH_TrafficFilter_RedirectRule)**.

Binary compatibility rule (ABI, that is, application binary interface, which ensures that code compiled by old and new versions can recognize each other's struct layout): The system determines which fields can be safely read based on [size](#member-variables). If [size](#member-variables) is smaller than the minimum size required by the current API, the API returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). If [size](#member-variables) is larger than the size known to the system, the extra fields are ignored.

Failure rule: If [OH_TrafficFilter_AddRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule) returns an error, it is not guaranteed that the rule has been added or taken effect. The caller should check the return value before assuming that the rule has taken effect.

**Since:** 26.0.0

**Related module:** [TrafficFilter](capi-trafficfilter.md)

**File to include:** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| uint32_t size | Actual size of the struct allocated by the caller.<br>**Since:** 26.0.0 |
| uint32_t priority | Priority. A smaller value indicates a higher priority. The rule is the same as that of the packet filter.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) hookPoint | Hook point, which specifies where the rule takes effect in the network protocol stack. Only **PREROUTING** and **OUTPUT** are supported. For details, see [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint).<br>**Since:** 26.0.0 |
| uint8_t protocol | Protocol type. Before API version 26.1.0, it is fixed to TCP=6. Starting from API version 26.1.0, UDP=17 is added. For TCP rules, proxyIp and proxyPort must be filled in. For UDP rules, traffic redirection is implemented through the TPROXY transparent proxy, and proxyIp and proxyPort do not need to be filled in.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) srcIp | Source IP matching condition.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) srcPort | Source port matching condition.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) dstIp | Destination IP matching condition.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) dstPort | Destination port matching condition.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) inInterface | Inbound interface matching condition.<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) outInterface | Outbound interface matching condition.<br>**Since:** 26.0.0 |
| uint32_t uidStart | Start value of the app UID range. The value range is [0, UINT32_MAX], where **UINT32_MAX** indicates any UID.<br>**Since:** 26.0.0 |
| uint32_t uidEnd | End value of the app UID range. The value range is [0, UINT32_MAX], where **UINT32_MAX** indicates any UID. Generally, this value must be greater than or equal to **uidStart** (the start value of the app UID range).<br>**Since:** 26.0.0 |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) proxyIp | IP address of the proxy server (IPv4 and IPv6 supported). This field needs to be filled in only for TCP rules. For UDP rules, traffic redirection is implemented through the TPROXY transparent proxy, and this field does not need to be filled in. The default value is 0.<br>**Since:** 26.0.0 |
| uint16_t proxyPort | Port of the proxy server. This field needs to be filled in only for TCP rules. For UDP rules, traffic redirection is implemented through the TPROXY transparent proxy, and this field does not need to be filled in. The default value is 0.<br>**Since:** 26.0.0 |
| uint8_t srcMac[6] | Source MAC address to match. This field takes effect only when **srcMacEnabled** is non-zero.<br>**Since:** 26.1.0 |
| uint8_t srcMacEnabled | Whether to enable source MAC address matching. 0 indicates disabled, and non-zero indicates enabled.<br>**Since:** 26.1.0 |
| uint16_t tproxyLocalPort | TPROXY listening port. The value range is [0, 65535]. The default value is 0, which indicates that the port is automatically allocated by the system. When automatically allocated, the actual port can be queried by calling getsockname() after obtaining the fd through [OH_TrafficFilter_GetTproxyFd](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd).<br>**Since:** 26.1.0 |
| uint32_t tproxyMark | TPROXY firewall mark (fwmark). The default value is 0, which indicates that the mark is automatically allocated by the system. When non-zero, it must be a valid mark value N shifted left by 21 bits (N<<21, where N ranges from [1, 255]), that is, the value must be within [0x00200000, 0x1FE00000]. Otherwise, rule addition fails and [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned.<br>**Since:** 26.1.0 |
| uint32_t tproxyTableId | TPROXY policy routing table ID. The default value is 0, which indicates that the table ID is automatically allocated by the system. When non-zero, the value range is [900, 1155]. Otherwise, rule addition fails and [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned.<br>**Since:** 26.1.0 |


