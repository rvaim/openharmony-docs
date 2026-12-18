# OH_Http_ConnectionExtraInfo
<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=16d13a85e860ccb16cd95bc391a556aec21227a7 translatedAt=2026-12-14T11:42:31.145Z pushedAt=2026-12-16T07:53:35.309Z nl=2 -->

```c
typedef struct OH_Http_ConnectionExtraInfo {
    char networkProtocolName[32];
    int32_t tlsVersion;
    char cipherSuite[64];
    char localAddress[48];
    char remoteAddress[48];
    int32_t localPort;
    int32_t remotePort;
    int32_t isReusedConnection;
    int32_t isProxyConnection;
    int32_t isCacheHit;
    int32_t redirectCount;
} OH_Http_ConnectionExtraInfo;
```

## Overview

Defines the extended connection information of an HTTP response, including the network protocol, TLS version, cipher suite, IP address and port, connection reuse, proxy, and redirect. It can be obtained through the [OH_Http_GetResponseConnectionExtraInfo](capi-net-http-interceptor-h.md#oh_http_getresponseconnectionextrainfo) API in the interceptor processing function callback. When a redirect occurs, the preceding connection information is that of the final hop connection.

**Since:** 26.1.0

**Related module**: [netstack](capi-netstack.md)

**File to include:** [http_interceptor_type.h](capi-net-http-interceptor-type-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| char networkProtocolName[32] | Name of the network protocol, for example, HTTP/1.1, HTTP/2, HTTP/3, or Unknown/Non-HTTP. |
| int32_t tlsVersion | TLS version. For details, see the [OH_netstack_TlsVersion](capi-net-http-interceptor-type-h.md#oh_netstack_tlsversion) enum definition. For a plaintext HTTP connection, the value is [OH_NETSTACK_TLS_VERSION_DEFAULT](capi-net-http-interceptor-type-h.md#oh_netstack_tlsversion). |
| char cipherSuite[64] | IANA standard name of the negotiated cipher suite (for example, "TLS_AES_128_GCM_SHA256"). For a plaintext HTTP connection, the value is an empty string. |
| char localAddress[48] | Local IP address. When the connection fails, the value is an empty string. |
| char remoteAddress[48] | Remote IP address. When the connection fails, the value is an empty string. When a proxy connection is used, this field returns the IP address of the proxy server, which can be determined together with isProxyConnection. |
| int32_t localPort | Local port. When the connection fails, the value is -1. |
| int32_t remotePort | Remote port. When the connection fails, the value is -1. |
| int32_t isReusedConnection | Whether the connection is reused. The value 1 indicates reuse, and 0 indicates no reuse. |
| int32_t isProxyConnection | Whether a proxy connection is used. The value 1 indicates that a proxy is used, and 0 indicates that no proxy is used. |
| int32_t isCacheHit | Whether the response hits the cache. The value 1 indicates a cache hit, and 0 indicates a cache miss. Because a cache-hit response is not intercepted, this field is currently fixed to 0. |
| int32_t redirectCount | Number of redirects of the request. |
