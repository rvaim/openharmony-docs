# net_trafficfilter.h

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=c8a485a8c95ad79391c034b731419a803eef4c29 translatedAt=2026-12-15T11:48:22.634Z pushedAt=2026-12-16T07:52:36.359Z nl=1 -->

## Overview

Declares the C APIs for network traffic filtering and redirect. This header file provides APIs for creating and destroying a packet controller, registering packet callbacks, adding and deleting filtering rules, creating and destroying a traffic redirector, and adding and deleting redirect rules.<br> It is applicable to scenarios where network packets need to be intercepted, filtered, and redirected at the system level.

**File to include:** <network/netmanager_ext/net_trafficfilter.h>

**Library:** libnet_trafficfilter.so

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Since**: 26.0.0

**Related module:** [TrafficFilter](capi-trafficfilter.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)](#oh_trafficfilter_createredirector) | Creates a traffic redirect instance for redirecting TCP traffic to a proxy server. [OH_TrafficFilter_DestroyRedirector](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector) must be called to release resources. If this function fails, no valid redirector is returned. |
| [int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)](#oh_trafficfilter_destroyredirector) | Destroys the redirect instance and releases related resources (including rules). The handle becomes invalid after the function is called. |
| [int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)](#oh_trafficfilter_addredirectrule) | Adds a TCP traffic redirect rule to redirect matching traffic to the specified proxy server. Starting from API version 26.1.0, UDP traffic redirect is supported. To clear redirect rules, call [OH_TrafficFilter_ClearRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule). |
| [int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)](#oh_trafficfilter_clearredirectrule) | Clears all redirect rules. |
| [int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)](#oh_trafficfilter_queryprocess) | Queries the process information based on network connection. This function queries the process that starts the connection using the five-tuple connection information, including the source IP address, destination IP address, source port, destination port, and protocol type. |
| [int32_t OH_TrafficFilter_CreatePacketController(uint32_t groupId, uint32_t priority, const OH_TrafficFilter_Config* config, OH_TrafficFilter_PacketController** controller)](#oh_trafficfilter_createpacketcontroller) | Creates a packet controller instance for intercepting and filtering network packets. Resource management: Must call [OH_TrafficFilter_DestroyPacketController](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller) to release resources. If this function fails, it does not return a valid controller. |
| [int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)](#oh_trafficfilter_destroypacketcontroller) | Destroys a packet controller instance and releases related resources (including rules). After this API is called, the handle becomes invalid. |
| [int32_t OH_TrafficFilter_RegisterPacketCallback(OH_TrafficFilter_PacketController* controller, OH_TrafficFilter_PacketCallback callback, void* userData)](#oh_trafficfilter_registerpacketcallback) | Registers a callback function to process intercepted packets. When a packet matches a filter rule, the callback is triggered. |
| [int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)](#oh_trafficfilter_unregisterpacketcallback) | Unregisters the packet callback function. |
| [int32_t OH_TrafficFilter_AddPacketRule(OH_TrafficFilter_PacketController* controller, const OH_TrafficFilter_FilterRule* rule)](#oh_trafficfilter_addpacketrule) | Adds a packet filter rule. When a packet matches the rule, the packet callback is triggered. To clear the filter rule, call [OH_TrafficFilter_ClearPacketRule](capi-net-trafficfilter-h.md#oh_trafficfilter_clearpacketrule). |
| [int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)](#oh_trafficfilter_clearpacketrule) | Clears packet filter rules. |
| [int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector *redirector, int32_t *fd)](#oh_trafficfilter_gettproxyfd) | Obtains the UDP transparent listening socket file descriptor of the specified redirect instance. |


## Function Description

### OH_TrafficFilter_CreateRedirector()

```c
int32_t OH_TrafficFilter_CreateRedirector(uint32_t group_id, uint32_t priority, OH_TrafficFilter_Redirector** redirector)
```

**Description**

Creates a traffic redirect instance for redirecting TCP traffic to a proxy server. [OH_TrafficFilter_DestroyRedirector](capi-net-trafficfilter-h.md#oh_trafficfilter_destroyredirector) must be called to release resources. If this function fails, no valid redirector is returned.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**

| Name | Description |
| -- | -- |
| uint32_t group_id | Redirection link ID, which is a logical group ID within an app. Different **group_id** values can be used for multiple redirectors within the same app. Redirectors with the same **group_id** in different apps are automatically isolated. The value range is [[OH_TRAFFICFILTER_MIN_GROUP_ID](capi-net-trafficfilter-type-h.md#macros), [OH_TRAFFICFILTER_MAX_GROUP_ID](capi-net-trafficfilter-type-h.md#macros)]. If the value is out of this range, the function returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). |
| uint32_t priority | Priority, which determines the execution order among links with different **group_id** values. A smaller value indicates a higher priority. Note: The redirector priority is higher than the packet filter priority. The value range is [[OH_TRAFFICFILTER_MIN_PRIORITY](capi-net-trafficfilter-type-h.md#macros), [OH_TRAFFICFILTER_MAX_PRIORITY](capi-net-trafficfilter-type-h.md#macros)]. If the value is out of range, the function returns [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode). |
| [OH_TrafficFilter_Redirector**](capi-trafficfilter-oh-trafficfilter-redirector.md) redirector | Output parameter. On success, it is the double pointer to the redirector handle. |

**Returns**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): **group_id** already exists.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Invalid parameter. |

### OH_TrafficFilter_DestroyRedirector()

```c
int32_t OH_TrafficFilter_DestroyRedirector(OH_TrafficFilter_Redirector* redirector)
```

**Description**

Destroys the redirect instance and releases related resources (including rules). The handle becomes invalid after the function is called.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |

**Returns**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Missing permissions.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The **redirector** value is **NULL**.<br>     [OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The specified redirector handle is not found. |

### OH_TrafficFilter_AddRedirectRule()

```c
int32_t OH_TrafficFilter_AddRedirectRule(OH_TrafficFilter_Redirector* redirector, const OH_TrafficFilter_RedirectRule* rule)
```

**Description**

Adds a TCP traffic redirect rule to redirect matched traffic to the specified proxy server. Starting from API version 26.1.0, UDP traffic redirect is supported. To clear redirect rules, you need to call [OH_TrafficFilter_ClearRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_clearredirectrule).

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |
| [const OH_TrafficFilter_RedirectRule](capi-trafficfilter-oh-trafficfilter-redirectrule.md)* rule | Pointer to the redirect rule. Cannot be NULL. |

**Returns**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **redirector** or **rule** is null, or the rule parameter is invalid.<br>     [OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified redirector handle is not found.<br>     [OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Too many rules added.<br>     [OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Failed to prepare UDP transparent proxy resources or deliver rules. |

### OH_TrafficFilter_ClearRedirectRule()

```c
int32_t OH_TrafficFilter_ClearRedirectRule(OH_TrafficFilter_Redirector* redirector)
```

**Description**

Clears all redirect rules.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |

**Returns**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Missing permissions.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): The **redirector** value is NULL. |

### OH_TrafficFilter_QueryProcess()

```c
int32_t OH_TrafficFilter_QueryProcess(const OH_TrafficFilter_ConnectionInfo* connection_info, OH_TrafficFilter_ProcessInfo* process_info)
```

**Description**

Queries the process information based on network connection. This function queries the process that starts the connection using the five-tuple connection information, including the source IP address, destination IP address, source port number, destination port number, and protocol type.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since**: 26.0.0

**Parameters**

| Name | Description |
| -- | -- |
| [const OH_TrafficFilter_ConnectionInfo](capi-trafficfilter-oh-trafficfilter-connectioninfo.md)* connection_info | Pointer to the input connection information. |
| [OH_TrafficFilter_ProcessInfo](capi-trafficfilter-oh-trafficfilter-processinfo.md)* process_info | Pointer to the output process information. |

**Returns**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Missing permissions.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Invalid input parameter.<br>     [OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode): Process not found. |

### OH_TrafficFilter_CreatePacketController()

```c
int32_t OH_TrafficFilter_CreatePacketController(
    uint32_t groupId,
    uint32_t priority,
    const OH_TrafficFilter_Config* config,
    OH_TrafficFilter_PacketController** controller
)
```

**Description**

Creates a packet controller instance for intercepting and filtering network packets. Resource management: This instance occupies system resources. You must call [OH_TrafficFilter_DestroyPacketController](capi-net-trafficfilter-h.md#oh_trafficfilter_destroypacketcontroller) to release the resources. If this function fails, it does not return a valid controller.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| uint32_t groupId | Filter chain identifier. Multiple controllers in the same application can use different **groupId** values. The same **groupId** in different applications is automatically isolated. The value range is [OH_TRAFFICFILTER_MIN_GROUP_ID, OH_TRAFFICFILTER_MAX_GROUP_ID]. |
| uint32_t priority | Priority, which determines the execution order among chains with different **groupId** values. A smaller value indicates a higher execution priority. The value range is [OH_TRAFFICFILTER_MIN_PRIORITY, OH_TRAFFICFILTER_MAX_PRIORITY]. |
| [const OH_TrafficFilter_Config](capi-trafficfilter-oh-trafficfilter-config.md)* config | Pointer to the configuration parameters. **NULL** indicates that the default configuration is used. |
| [OH_TrafficFilter_PacketController**](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) controller | Output parameter. On success, it is the double pointer to the packet controller handle. On failure, it is NULL and the handle is unavailable. |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Missing permission.<br>     [OH_TRAFFICFILTER_ERROR_GROUP_ID_IN_USE](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The group_id already exists.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The group_id or priority is invalid.<br>     [OH_TRAFFICFILTER_ERROR_NFQUEUE_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - NFQueue initialization failed. |

### OH_TrafficFilter_DestroyPacketController()

```c
int32_t OH_TrafficFilter_DestroyPacketController(OH_TrafficFilter_PacketController* controller)
```

**Description**

Destroys a packet controller instance. Destroys the controller instance and releases related resources (including rules). After the call, the handle becomes invalid.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)* controller | Pointer to the **OH_TrafficFilter_PacketController** handle. |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **controller** is NULL.<br>     [OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified controller handle is not found. |

### OH_TrafficFilter_RegisterPacketCallback()

```c
int32_t OH_TrafficFilter_RegisterPacketCallback(
    OH_TrafficFilter_PacketController* controller,
    OH_TrafficFilter_PacketCallback callback,
    void* userData
)
```

**Description**

Registers a packet callback function. Registers a callback function to process intercepted packets. When a packet matches a filter rule, the callback is triggered. To release the callback, call **OH_TrafficFilter_UnregisterPacketCallback**.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)* controller | Pointer to the handle to the **OH_TrafficFilter_PacketController**. |
| [OH_TrafficFilter_PacketCallback](capi-trafficfilter-oh-trafficfilter-packetcallback.md) callback | Callback function pointer. Cannot be NULL. |
| void* userData | Pointer to the user data (returned in the callback). |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **controller** or **callback** is NULL. |

### OH_TrafficFilter_UnregisterPacketCallback()

```c
int32_t OH_TrafficFilter_UnregisterPacketCallback(OH_TrafficFilter_PacketController* controller)
```

**Description**

Unregisters the packet callback function.

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)* controller | Pointer to the handle to the **OH_TrafficFilter_PacketController**. |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **controller** is NULL. |

### OH_TrafficFilter_AddPacketRule()

```c
int32_t OH_TrafficFilter_AddPacketRule(
    OH_TrafficFilter_PacketController* controller,
    const OH_TrafficFilter_FilterRule* rule
)
```

**Description**

Adds a packet filter rule. The conditions within a single [OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md) struct are in a logical AND relationship. Multiple rules added to the same [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md) are in a logical OR relationship. To clear the filter rules, call [OH_TrafficFilter_ClearPacketRule](capi-net-trafficfilter-h.md#oh_trafficfilter_clearpacketrule).

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)* controller | Pointer to the handle to the **OH_TrafficFilter_PacketController**. |
| [const OH_TrafficFilter_FilterRule](capi-trafficfilter-oh-trafficfilter-filterrule.md)* rule | Filter rule. Cannot be NULL. |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **controller** or **rule** is NULL.<br>     [OH_TRAFFICFILTER_ERROR_TOO_MANY_RULES](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - More than 2000 rules are added. |

### OH_TrafficFilter_ClearPacketRule()

```c
int32_t OH_TrafficFilter_ClearPacketRule(OH_TrafficFilter_PacketController* controller)
```

**Description**

Clears packet filter rules (clears all packet filter rules added to the controller handle).

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Since:** 26.0.1

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_PacketController](capi-trafficfilter-oh-trafficfilter-packetcontroller.md)* controller | Pointer to the handle to **OH_TrafficFilter_PacketController**. |

**Return**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **controller** is NULL. |

### OH_TrafficFilter_GetTproxyFd()

```c
int32_t OH_TrafficFilter_GetTproxyFd(OH_TrafficFilter_Redirector *redirector, int32_t *fd)
```

**Description**

Obtains the UDP transparent listening socket file descriptor of the specified redirect instance.

The listening socket is created only after the first UDP redirect rule is added successfully. If this API is called before that, [OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned. The returned fd is a copy of the listening socket and is owned by the caller. The caller must call **close()** to close it when it is no longer used. Destroying the redirect instance does not close the obtained fd copy. Only the process that creates the redirect instance can obtain its listening fd. If another process calls this API, [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) is returned.

**Since:** 26.1.0

**System capability:** SystemCapability.Communication.NetManager.NetFirewall

**Required permissions:** ohos.permission.kernel.TRAFFIC_FILTER

**Parameters**

| Name | Description |
| -- | -- |
| [OH_TrafficFilter_Redirector](capi-trafficfilter-oh-trafficfilter-redirector.md)* redirector | Pointer to the handle to **OH_TrafficFilter_Redirector**. |
| int32_t* fd | [out] On success, it is the UDP transparent listening socket file descriptor. On failure, it is -1. |

**Returns:**

| Type | Description |
| -- | -- |
| int32_t | [OH_TRAFFICFILTER_OK](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Success.<br>     [OH_TRAFFICFILTER_ERROR_PERMISSION_DENIED](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - Permission denied, or the redirect instance does not belong to the caller.<br>     [OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - **redirector** or **fd** is null.<br>     [OH_TRAFFICFILTER_ERROR_NOT_FOUND](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - The specified redirector handle is not found.<br>     [OH_TRAFFICFILTER_ERROR_TPROXY_ERROR](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode) - No UDP rule has been added (the listening socket is not ready), fd copy failed, or the service is unavailable. |
