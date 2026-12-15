# OHIPCParcel

<!--Kit: IPC Kit-->
<!--Subsystem: Communication-->
<!--Owner: @xdx19211@luodonghui0157-->
<!--Designer: @zhaopeng_gitee-->
<!--Tester: @maxiaorong-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=d7909651049717983eaa6465e7c1806d00da7232 translatedAt=2026-12-03T12:26:06.603Z pushedAt=2026-12-14T03:20:16.761Z nl=1 -->

```C
typedef struct OHIPCParcel OHIPCParcel
```

## Overview

IPC serialization object, used for serializing and deserializing data in cross-process communication. This object must be created and destroyed through related functions. You must follow the lifecycle management specifications of the object and properly manage memory resources.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCParcel](capi-ohipcparcel.md)

**Header file**: [ipc_cparcel.h](capi-ipc-cparcel-h.md)
