# purgeable_memory.h

<!--Kit: Kernel Enhance Kit-->
<!--Subsystem: Kernel-->
<!--Owner: @sagittary-->
<!--Designer: @OH-wxy-->
<!--Tester: @liuhonggang123-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=6186bcaa40cd082acd9595da23541a148c2e75aa translatedAt=2026-12-09T01:16:37.406Z pushedAt=2026-12-11T01:55:46.507Z nl=1 -->

## Overview

Provides memory management functions for purgeable memory.<br>The functions provided include create, begin read, end read, begin write, end write, rebuild, and so on.<br>**libpurgeable_memory_ndk.z.so** must be linked when using this module.

**File to include:** <purgeable_memory/purgeable_memory.h>

**Library:** libpurgeable_memory_ndk.z.so

**System capability:** SystemCapability.Kernel.Memory

**Since**: 10

**Related module:** [memory](capi-memory.md)

## Summary

### Structs

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [PurgMem](capi-memory-purgmem.md) | OH_PurgeableMemory | Defines the purgeable memory. |

### Functions

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [typedef bool (\*OH_PurgeableMemory_ModifyFunc)(void *, size_t, void *)](#oh_purgeablememory_modifyfunc) | OH_PurgeableMemory_ModifyFunc | Defines a pointer to the function used to construct the content of a purgeable memory object. |
| [OH_PurgeableMemory *OH_PurgeableMemory_Create(size_t size, OH_PurgeableMemory_ModifyFunc func, void *funcPara)](#oh_purgeablememory_create) | - | Creates a [PurgMem](capi-memory-purgmem.md) object. |
| [bool OH_PurgeableMemory_Destroy(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_destroy) | - | Destroys a [PurgMem](capi-memory-purgmem.md) object. |
| [bool OH_PurgeableMemory_BeginRead(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_beginread) | - | Begins reading a [PurgMem](capi-memory-purgmem.md). |
| [void OH_PurgeableMemory_EndRead(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_endread) | - | Ends reading a [PurgMem](capi-memory-purgmem.md). |
| [bool OH_PurgeableMemory_BeginWrite(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_beginwrite) | - | Begins modifying a [PurgMem](capi-memory-purgmem.md). |
| [void OH_PurgeableMemory_EndWrite(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_endwrite) | - | Ends modifying a [PurgMem](capi-memory-purgmem.md). |
| [void *OH_PurgeableMemory_GetContent(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_getcontent) | - | Obtains the pointer to the content of a [PurgMem](capi-memory-purgmem.md). |
| [size_t OH_PurgeableMemory_ContentSize(OH_PurgeableMemory *purgObj)](#oh_purgeablememory_contentsize) | - | Obtains the content size of a [PurgMem](capi-memory-purgmem.md) object. |
| [bool OH_PurgeableMemory_AppendModify(OH_PurgeableMemory *purgObj, OH_PurgeableMemory_ModifyFunc func, void *funcPara)](#oh_purgeablememory_appendmodify) | - | Appends modifications to a [PurgMem](capi-memory-purgmem.md). |

## Function Description

### OH_PurgeableMemory_ModifyFunc()

```c
typedef bool (*OH_PurgeableMemory_ModifyFunc)(void *, size_t, void *)
```

**Description**

Defines a pointer to the function used to construct the content of a purgeable memory object.

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| void * | Data pointer to the start address of the content of the purgeable memory object. |
| size_t | Data size of the content. |
| void * | Other private parameters. |

**Return**

| Type | Description |
| -- | -- |
| bool | Whether the content is constructed successfully. **true** indicates success; **false** indicates failure. |

### OH_PurgeableMemory_Create()

```c
OH_PurgeableMemory *OH_PurgeableMemory_Create(size_t size, OH_PurgeableMemory_ModifyFunc func, void *funcPara)
```

**Description**

Creates a [PurgMem](capi-memory-purgmem.md) object.

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| size_t size| Data size of the content of the purgeable memory object. |
| [OH_PurgeableMemory_ModifyFunc](capi-purgeable-memory-h.md#oh_purgeablememory_modifyfunc) func | Function pointer used to restore data when the content of the purgeable memory object is cleared. |
| void *funcPara | Parameters used by **@func**. |

**Return**

| Type | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) * | Purgeable memory object. |

### OH_PurgeableMemory_Destroy()

```c
bool OH_PurgeableMemory_Destroy(OH_PurgeableMemory *purgObj)
```

**Description**

Destroys a [PurgMem](capi-memory-purgmem.md) object.

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object to destroy. |

**Return**

| Type | Description |
| -- | -- |
| bool | Whether the destruction is successful. **true** indicates success; **false** indicates failure. If the purgeable memory object is NULL, **true** is returned.<br> If the destruction succeeds, **true** is returned, and the purgeable memory object is set to NULL to avoid use-after-free. |

### OH_PurgeableMemory_BeginRead()

```c
bool OH_PurgeableMemory_BeginRead(OH_PurgeableMemory *purgObj)
```

**Description**

Begins reading a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. |

**Return**

| Type | Description |
| -- | -- |
| bool | Whether the read is successful. **true** is returned if the content of the purgeable memory object exists.<br>          If the content is cleared (that is, it does not exist), the system attempts to restore its data.<br>          If the restoration fails, **false** is returned.<br>          If the restoration succeeds, **true** is returned.<br> When this function returns **true**, the system fails to reclaim the memory of the content of the purgeable memory object until [OH_PurgeableMemory_EndRead()](#oh_purgeablememory_endread) is called. |

### OH_PurgeableMemory_EndRead()

```c
void OH_PurgeableMemory_EndRead(OH_PurgeableMemory *purgObj)
```

**Description**

Ends reading a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. When this function finishes, the operating system may reclaim the memory of the content of the purgeable memory object later. |

### OH_PurgeableMemory_BeginWrite()

```c
bool OH_PurgeableMemory_BeginWrite(OH_PurgeableMemory *purgObj)
```

**Description**

Begins modifying a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. |

**Return**

| Type | Description |
| -- | -- |
| bool | Whether the content of the purgeable memory object exists. **true** is returned if the content of the purgeable memory object exists.<br>          If the content is cleared (does not exist), the system restores its data.<br>          If the content is cleared and the restoration fails, **false** is returned.<br>          If the content is restored successfully, true is returned.<br> When this function returns **true**, the operating system fails to reclaim the memory of the content of the purgeable memory object until [OH_PurgeableMemory_EndWrite()](#oh_purgeablememory_endwrite) is called. |

### OH_PurgeableMemory_EndWrite()

```c
void OH_PurgeableMemory_EndWrite(OH_PurgeableMemory *purgObj)
```

**Description**

Ends modifying a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. When this function finishes, the operating system may reclaim the memory of the content of the purgeable memory object later. |

### OH_PurgeableMemory_GetContent()

```c
void *OH_PurgeableMemory_GetContent(OH_PurgeableMemory *purgObj)
```

**Description**

Obtains the pointer to the content of a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. |

**Return**

| Type | Description |
| -- | -- |
| void * | Start address of the content of the purgeable memory object.<br>          NULL is returned if the purgeable memory object is NULL.<br> This function should be protected by [OH_PurgeableMemory_BeginRead()](#oh_purgeablememory_beginread)/[OH_PurgeableMemory_EndRead()](#oh_purgeablememory_endread) or [OH_PurgeableMemory_BeginWrite()](#oh_purgeablememory_beginwrite)/[OH_PurgeableMemory_EndWrite()](#oh_purgeablememory_endwrite). |

### OH_PurgeableMemory_ContentSize()

```c
size_t OH_PurgeableMemory_ContentSize(OH_PurgeableMemory *purgObj)
```

**Description**

Obtains the content size of a [PurgMem](capi-memory-purgmem.md) object.

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. |

**Return**

| Type | Description |
| -- | -- |
| size_t | Size of the content of the purgeable memory object.<br>          **0** is returned if the purgeable memory object is NULL. |

### OH_PurgeableMemory_AppendModify()

```c
bool OH_PurgeableMemory_AppendModify(OH_PurgeableMemory *purgObj, OH_PurgeableMemory_ModifyFunc func, void *funcPara)
```

**Description**

Appends modifications to a [PurgMem](capi-memory-purgmem.md).

**Since**: 10

**Parameters**

| Name | Description |
| -- | -- |
| [OH_PurgeableMemory](capi-memory-purgmem.md) *purgObj | Purgeable memory object. |
| [OH_PurgeableMemory_ModifyFunc()](#oh_purgeablememory_modifyfunc) func | Function pointer used to modify the content of the purgeable memory object. |
| void *funcPara | Parameters used by **@func**. |

**Return**

| Type | Description |
| -- | -- |
| bool | Append result. **true** indicates success; **false** indicates failure. |


