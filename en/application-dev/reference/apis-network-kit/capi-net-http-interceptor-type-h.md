# http_interceptor_type.h
<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=16d13a85e860ccb16cd95bc391a556aec21227a7 translatedAt=2026-12-15T11:46:05.421Z pushedAt=2026-12-16T07:52:36.352Z nl=1 -->

## Overview

Defines the data structures for the C APIs of the global HTTP interceptor module, including the interceptor request/response header information, HTTP request/response data packet structure, interceptor configuration information, performance time information, connection information, and related enum types and function pointers.

**Header file**: <network/netstack/http_interceptor_type.h>

**Library**: libhttp_interceptor.so

**System capability**: SystemCapability.Communication.NetStack

**Since**: 24

**Related module**: [netstack](capi-netstack.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_Http_Interceptor_Headers](capi-netstack-http-interceptor-headers.md) | OH_Http_Interceptor_Headers | Defines a struct for the request/response header information of the interceptor.|
| [OH_Http_Interceptor_Request](capi-netstack-http-interceptor-request.md) | OH_Http_Interceptor_Request | Defines a struct for the HTTP request data packet of the interceptor.|
| [OH_Http_Interceptor_Response](capi-netstack-http-interceptor-response.md) | OH_Http_Interceptor_Response | Defines a struct for the HTTP response data packet of the interceptor.|
| [OH_Http_Interceptor](capi-netstack-http-interceptor.md) | OH_Http_Interceptor | Defines a struct for the configuration information of the HTTP global interceptor.|
| [OH_Http_PerformanceTimingInfo](capi-netstack-http-performancetiminginfo.md) | OH_Http_PerformanceTimingInfo | Defines the performance time information of each stage of an HTTP response. |
| [OH_Http_ConnectionExtraInfo](capi-netstack-http-connectionextrainfo.md) | OH_Http_ConnectionExtraInfo | Defines the extended connection information of an HTTP response. |

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_netstack_TlsVersion](#oh_netstack_tlsversion) | OH_netstack_TlsVersion | Defines the connection's TLS version. |
| [OH_Interceptor_Stage](#oh_interceptor_stage) | OH_Interceptor_Stage | Defines an enum for the interceptor stages.|
| [OH_Interceptor_Type](#oh_interceptor_type) | OH_Interceptor_Type | Defines an enum for the interceptor types.|
| [OH_Interceptor_Result](#oh_interceptor_result) | OH_Interceptor_Result | Defines an enum for the interceptor results.|

### Functions

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [typedef OH_Interceptor_Result (*OH_Http_InterceptorHandler)(OH_Http_Interceptor_Request *request, OH_Http_Interceptor_Response *response, int32_t *isModified)](#oh_http_interceptorhandler) | OH_Http_InterceptorHandler | Pointer to the HTTP interceptor handler.|

## Enum Description

### OH_netstack_TlsVersion

```c
enum OH_netstack_TlsVersion
```

**Description**

Defines the connection's TLS version.

**Since:** 26.1.0

| Enum Item | Description |
| -- | -- |
| OH_NETSTACK_TLS_VERSION_DEFAULT = 0 | Unknown TLS version, indicating that the TLS version has not been negotiated or cannot be determined, and the system default value is used. For a plaintext HTTP connection, the TLS version returns 0 by default. |
| OH_NETSTACK_TLS_VERSION_1_0 = 4 | TLS 1.0. |
| OH_NETSTACK_TLS_VERSION_1_1 = 5 | TLS 1.1. |
| OH_NETSTACK_TLS_VERSION_1_2 = 6 | TLS 1.2. |
| OH_NETSTACK_TLS_VERSION_1_3 = 7 | TLS 1.3. |

### OH_Interceptor_Stage

```c
enum OH_Interceptor_Stage
```

**Description**

Defines an enum for the interceptor stages.

**Since**: 24

| Enum Item| Description|
| -- | -- |
| OH_STAGE_REQUEST | The interceptor processes the request.|
| OH_STAGE_RESPONSE | The interceptor processes the response.|

### OH_Interceptor_Type

```c
enum OH_Interceptor_Type
```

**Description**

Defines an enum for the interceptor types.

| Enum Item| Description|
| -- | -- |
| OH_TYPE_READ_ONLY | Read-only interceptor.<br>**Since:** 24 |
| OH_TYPE_MODIFY_NETWORK_KIT | Modifiable interceptor. Takes effect only for Network Kit HTTP requests.<br>**Since:** 26.0.0 |

### OH_Interceptor_Result

```c
enum OH_Interceptor_Result
```

**Description**

Defines an enum for the interceptor results.

**Since**: 24

| Enum Item| Description|
| -- | -- |
| OH_CONTINUE | The processing continues.|
| OH_ABORT | The processing is aborted.|

## Function Description

### OH_Http_InterceptorHandler()

```c
typedef OH_Interceptor_Result (*OH_Http_InterceptorHandler)(
    OH_Http_Interceptor_Request *request,
    OH_Http_Interceptor_Response *response,
    int32_t *isModified)
```

**Description**

Defines the HTTP interceptor handler function.

**Since**: 24

**Parameters**
| Name| Description|
| -- | -- |
| [OH_Http_Interceptor_Request](capi-netstack-http-interceptor-request.md) *request| Pointer to the HTTP request packet (valid only during the request phase). |
| [OH_Http_Interceptor_Response](capi-netstack-http-interceptor-response.md) *response| Pointer to the HTTP response packet (valid only during the response phase). |
| int32_t *isModified | Pointer to whether the interceptor has modified the packet. This is invalid for **OH_TYPE_READ_ONLY** interceptors and can be set to **nullptr**.<br>- **0** indicates that no modification has been performed on the data.<br>- Non-0 values indicate that modification has been performed on the data. |

**Returns**

| Type                                            | Description                                                  |
| ----------------------------------------------- | ------------------------------------------------------------ |
| [OH_Interceptor_Result](#oh_interceptor_result) | Interceptor processing result.<br>- **OH_CONTINUE**: continue processing<br>- **OH_ABORT**: abort processing |