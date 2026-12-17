# OH_UDMF_VirtualFileCallbacks
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @jcwen-->
<!--Designer: @xuexuexuehc-->
<!--Tester: @lj_liujing; @yippo; @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=9304b84386a3c7932e7402cd7d1564ae903f9694 translatedAt=2026-12-14T11:42:21.306Z pushedAt=2026-12-16T07:53:35.298Z nl=1 -->

```c
struct OH_UDMF_VirtualFileCallbacks {...}
```

## Overview

Describes the callbacks used to provide the metadata and content of a virtual file.

<!--Device-struct OH_UDMF_VirtualFileCallbacks {...}--><!--Device-struct OH_UDMF_VirtualFileCallbacks {...}-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since:** 26.1.0

**Related module**: [UDMF](capi-udmf.md)

**Header file**: [uds.h](capi-uds-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| uint32_t structSize | Size of the struct, which must be set to `sizeof(OH_UDMF_VirtualFileCallbacks)`.<br>**Since:** 26.1.0 |
| [OH_UDMF_VirtualFileOnStat](capi-uds-h.md#oh_udmf_virtualfileonstat) onStat | Optional metadata callback.<br>**Since:** 26.1.0 |
| [OH_UDMF_VirtualFileOnRead](capi-uds-h.md#oh_udmf_virtualfileonread) onRead | Mandatory content read callback.<br>**Since:** 26.1.0 |
| [OH_UDMF_VirtualFileOnCancel](capi-uds-h.md#oh_udmf_virtualfileoncancel) onCancel | Optional cancel callback. When it is **nullptr**, the cancel operation succeeds without notifying the provider.<br>**Since:** 26.1.0 |


