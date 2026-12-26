# OH_UDMF_VirtualItem
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @jcwen-->
<!--Designer: @xuexuexuehc-->
<!--Tester: @lj_liujing; @yippo; @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=9304b84386a3c7932e7402cd7d1564ae903f9694 translatedAt=2026-12-14T11:42:25.231Z pushedAt=2026-12-16T07:53:35.308Z nl=1 -->

```c
typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem
```

## Overview

Describes a virtual file or virtual directory node.

A single virtual file tree contains a maximum of 4096 nodes, including the root node and all directory and file nodes. The depth of the root node is 0, the depth of a child node increases by 1 level by level, and the maximum depth is 64.

<!--Device-typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem--><!--Device-typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since:** 26.1.0

**Related module**: [UDMF](capi-udmf.md)

**Header file**: [uds.h](capi-uds-h.md)

