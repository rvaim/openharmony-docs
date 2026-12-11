# Device Risk Management Error Codes (System API Error Codes)

<!--Kit: Security Guard Kit-->
<!--Subsystem: Security-->
<!--Owner: @sunyibo-->
<!--Designer: @shipengfei-->
<!--Tester: @songjinke-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=3817d3d857423644e93c093252cddec5ede6f172 translatedAt=2026-12-09T02:27:10.637Z pushedAt=2026-12-11T01:55:33.614Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 27000001 Internal System Error

**Error Message**

Internal system error.

The possible causes are as follows:

1. The inter-process IPC call fails.
2. The system service process is faulty.

**Description**

An internal system error occurs when the blocking service related interfaces ([createAuthProvider](js-apis-security-guard-sys.md#securityguardcreateauthprovider)(), [destroyAuthProvider](js-apis-security-guard-sys.md#securityguarddestroyauthprovider)(), and [requestAuthResult](js-apis-security-guard-sys.md#requestauthresult)()) are called, and the corresponding operation cannot be completed.

**Possible Causes**

- The system service is abnormal or not running properly.
- The internal state of the blocking framework is abnormal, for example, the session has expired or the underlying communication has failed.

**Solution**

1. Check whether the system service is running properly. If it is not running properly and does not recover after a period of waiting, restart the device and try again.
2. Confirm that the Provider instance is still valid. If the instance has been destroyed by calling [destroyAuthProvider](js-apis-security-guard-sys.md#securityguarddestroyauthprovider)(), call [createAuthProvider](js-apis-security-guard-sys.md#securityguardcreateauthprovider)() again to create a new one before use.

## 27000002 Number of Blocking Service Provider Instances in the Same Process Has Reached the Upper Limit

**Error Message**

Provider count of the current process has reached the upper limit.

**Description**

When [createAuthProvider](js-apis-security-guard-sys.md#securityguardcreateauthprovider)() is called to create a blocking service provider session, the number of Provider instances in the current process has reached the upper limit, and creation failed.

**Possible Causes**

A maximum of 1 Provider instance is allowed in the same process. When an undestroyed Provider instance already exists in the current process, creating another one triggers this error.

**Solution**

If a new instance is required, call [destroyAuthProvider](js-apis-security-guard-sys.md#securityguarddestroyauthprovider)() to destroy the existing instance first, and then call [createAuthProvider](js-apis-security-guard-sys.md#securityguardcreateauthprovider)() to create a new one.

## 27000003 Number of Global Blocking Service Provider Instances Has Reached the Upper Limit

**Error Message**

Global provider count has reached the upper limit.

**Description**

When [createAuthProvider](js-apis-security-guard-sys.md#securityguardcreateauthprovider)() is called to create a blocking service provider session, the number of global (cross-process) Provider instances has reached the upper limit, and creation failed.

**Possible Causes**

A maximum of 16 Provider instances are allowed globally in the system. When the number of global Provider instances reaches this upper limit, creating a Provider in a new process triggers this error.

**Solution**

1. Wait until the Provider instances of other processes are destroyed, and then try again.
2. Coordinate with callers to manage the Provider lifecycle properly and call [destroyAuthProvider](js-apis-security-guard-sys.md#securityguarddestroyauthprovider)() in a timely manner to release instances that are no longer in use.

## 27000004 Number of Concurrent Requests Has Reached the Upper Limit

**Error Message**

Concurrent request count has reached the upper limit.

**Description**

When [AuthProvider.requestAuthResult](js-apis-security-guard-sys.md#requestauthresult)() is called to request the event blocking result, the number of concurrent requests of a single Provider has reached the upper limit, and the new request is rejected.

**Possible Causes**

The upper limit of concurrent requests of a single Provider is 128. When the number of unfinished requests reaches this upper limit, a new request triggers this error.

**Solution**

1. Wait until some in-progress requests are completed, and then try again.
2. The caller should control the concurrency of requests to avoid initiating too many requests at the same time.
3. If necessary, queue requests by business priority and control the number of concurrent requests to no more than 128.
