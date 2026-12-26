# OH_Http_PerformanceTimingInfo
<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=16d13a85e860ccb16cd95bc391a556aec21227a7 translatedAt=2026-12-14T11:43:24.641Z pushedAt=2026-12-16T07:53:35.311Z nl=2 -->

```c
typedef struct OH_Http_PerformanceTimingInfo {
    double dnsTiming;
    double tcpTiming;
    double tlsTiming;
    double firstSendTiming;
    double firstReceiveTiming;
    double totalFinishTiming;
    double redirectTiming;
    double responseHeaderTiming;
    double responseBodyTiming;
    double totalTiming;
} OH_Http_PerformanceTimingInfo;
```

## Overview

Defines the performance timing information of each phase of an HTTP response, in milliseconds (ms). It can be obtained through the [OH_Http_GetResponsePerformanceTimingInfo](capi-net-http-interceptor-h.md#oh_http_getresponseperformancetiminginfo) API in the interceptor processing function callback.<br>Value range: all member variables are of the double type, the time unit is millisecond (ms), and the value range is a real number greater than or equal to 0. The actual value depends on the request duration.

**Since:** 26.1.0

**Related module**: [netstack](capi-netstack.md)

**File to include:** [http_interceptor_type.h](capi-net-http-interceptor-type-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| double dnsTiming | Duration from the start of the **request** function to the completion of DNS resolution. |
| double tcpTiming | Duration from the start of the **request** function to the completion of the TCP connection. |
| double tlsTiming | Duration from the start of the **request** function to the completion of the TLS handshake. |
| double firstSendTiming | Duration from the start of the **request** function to the moment when data transmission is about to begin. |
| double firstReceiveTiming | Duration from the start of the **request** function to the reception of the first byte. |
| double totalFinishTiming | Duration from the start of the **request** function to the completion of HTTP transmission. |
| double redirectTiming | Duration from the start of the **request** function to the completion of all redirection steps. |
| double responseHeaderTiming | Duration from the start of the **request** function to the completion of response header reception. It is timed by Network Kit during the callback. The value is 0 if the response interceptor is not enabled when the request is initiated. |
| double responseBodyTiming | Duration from the start of the **request** function to the completion of response body reception. It is timed by Network Kit during the callback. The value is 0 if the response interceptor is not enabled when the request is initiated. |
| double totalTiming | Duration from the start of the **request** function to the time point when the interceptor obtains the response snapshot. It is timed by Network Kit during the callback. The value is 0 if the response interceptor is not enabled when the request is initiated. |
