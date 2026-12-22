# XComponent Error Codes
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @dutie123-->
<!--Designer: @dutie123-->
<!--Tester: @fredyuan0912-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=4d1944b1adcb407890e8ee9d9fedec7ecbd1c813 translatedAt=2026-12-21T09:43:12.417Z pushedAt=2026-12-22T07:06:06.895Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 103501 Invalid XComponent Status

**Error Message**

XComponent is in invalid state.

**Description**

This error code is reported when the **XComponent** is currently in an invalid state, and the method call fails.

**Possible Causes**

When an **XComponent**-related method is called, the **XComponent** has not finished the initialization, or the surface it holds has been destroyed or released, causing the **XComponent** to be in an invalid state.

**Solution**

1. Ensure that the **XComponent** has been loaded and initialized before calling related methods.
2. Check whether the surface held by the **XComponent** has been destroyed or released. If it is invalid, create an **XComponent** instance again before calling.

## 103502 XComponent Does Not Support the Operation

**Error Message**

The requested operation is not supported by the current XComponent.

**Description**

This error code is reported when the current system does not support the requested operation and the method call fails.

**Possible Causes**

Whether this capability is supported is determined by the system-side configuration, and only some devices support the requested operation. The same application may have different support states on different devices.

**Solution**

The requested operation is a non-mandatory operation and is not supported by the current system.
