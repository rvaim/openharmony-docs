# Ddk
<!--Kit: Driver Development Kit-->
<!--Subsystem: Driver-->
<!--Owner: @zgene94-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=f319a1f5f4fb3dc589c0619d1ee8f7eaf4bd8837 translatedAt=2026-12-25T03:30:55.701Z pushedAt=2026-12-25T05:48:27.493Z nl=1 -->

## Overview

Provides BASE DDK APIs for creating, mapping, unmapping, and destroying the shared memory.

**Since**: 12

## Files

| Name| Description|
| -- | -- |
| [ddk_api.h](capi-ddk-api-h.md) | Declares the BASE DDK APIs used by the host and provides APIs for creating, mapping, unmapping, and destroying the shared memory. This module helps you efficiently manage shared memory resources in drivers. It is applicable to scenarios where data needs to be shared with the driver, helping simplify memory management and improve data transmission efficiency. |
| [ddk_types.h](capi-ddk-types-h.md) | Provides BASE DDK types and declares enums and data structures required by the BASE DDK APIs. |
