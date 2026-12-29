# OH_Rdb_Store
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @baijidong-->
<!--Designer: @htt1997-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=11e8b44c3c723edcb84a6d3f9752e72c01755a10 translatedAt=2026-12-15T12:38:14.483Z pushedAt=2026-12-16T07:52:36.452Z nl=1 -->

```c
typedef struct OH_Rdb_Store {...} OH_Rdb_Store
```

## Overview

Represents a database instance, which is obtained through functions such as [OH_Rdb_GetOrOpen](capi-relational-store-h.md#oh_rdb_getoropen) or [OH_Rdb_CreateOrOpen](capi-relational-store-h.md#oh_rdb_createoropen).

**Since**: 10

**Related module**: [RDB](capi-rdb.md)

**Header file**: [relational_store.h](capi-relational-store-h.md)

## Summary

### Member Variables

| Name      | Description                            |
| ---------- | -------------------------------- |
| int64_t id | Unique identifier of the **OH_Rdb_Store** struct.|

