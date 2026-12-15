# oh_data_values_buckets.h
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @baijidong-->
<!--Designer: @htt1997-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->

## 概述

提供与存储数据值相关的结构定义、函数和枚举。

**引用文件：** <database/data/oh_data_values_buckets.h>

**库：** libnative_rdb_ndk.z.so

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**相关模块：** [RDB](capi-rdb.md)

## 汇总

### 结构体

| 名称                                         | typedef关键字    | 描述                           |
| -------------------------------------------- | ---------------- | ------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) | OH_Data_VBuckets | 定义OH_Data_VBuckets结构类型。 |

### 函数

| 名称                                                         | 描述                                     |
| ------------------------------------------------------------ | ---------------------------------------- |
| [OH_Data_VBuckets *OH_VBuckets_Create(void)](#oh_vbuckets_create) | 创建OH_Data_VBuckets实例。               |
| [int OH_VBuckets_Destroy(OH_Data_VBuckets *buckets)](#oh_vbuckets_destroy) | 销毁OH_Data_VBuckets对象。               |
| [int OH_VBuckets_PutRow(OH_Data_VBuckets *buckets, const OH_VBucket *row)](#oh_vbuckets_putrow) | 添加OH_VBucket类型数据。                 |
| [int OH_VBuckets_PutRows(OH_Data_VBuckets *buckets, const OH_Data_VBuckets *rows)](#oh_vbuckets_putrows) | 添加OH_Data_VBuckets类型数据。           |
| [int OH_VBuckets_RowCount(OH_Data_VBuckets *buckets, size_t *count)](#oh_vbuckets_rowcount) | 获取OH_Data_VBuckets中OH_VBucket的行数。 |

## 函数说明

### OH_VBuckets_Create()

```c
OH_Data_VBuckets *OH_VBuckets_Create(void)
```

**描述**

创建OH_Data_VBuckets实例。

**起始版本：** 18

**返回：**

| 类型                                         | 说明                                                         |
| -------------------------------------------- | ------------------------------------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) * | 执行成功时返回指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。否则返回nullptr。<br>使用完成后，必须通过[OH_VBuckets_Destroy](capi-oh-data-values-buckets-h.md#oh_vbuckets_destroy)接口释放内存。 |

**参考：**

[OH_VBuckets_Destroy](capi-oh-data-values-buckets-h.md#oh_vbuckets_destroy)

### OH_VBuckets_Destroy()

```c
int OH_VBuckets_Destroy(OH_Data_VBuckets *buckets)
```

**描述**

销毁OH_Data_VBuckets对象。

本接口仅销毁OH_Data_VBuckets对象本身，不会销毁已通过[OH_VBuckets_PutRow()](#oh_vbuckets_putrow)或[OH_VBuckets_PutRows()](#oh_vbuckets_putrows)添加的各行（[OH_VBucket](capi-rdb-oh-vbucket.md)），各行须由调用者自行销毁。

**起始版本：** 18


**参数：**

| 参数项                                                | 描述                                                         |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) *buckets | 表示指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。 |

**返回：**

| 类型 | 说明                                                         |
| ---- | ------------------------------------------------------------ |
| int  | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_PutRow()

```c
int OH_VBuckets_PutRow(OH_Data_VBuckets *buckets, const OH_VBucket *row)
```

**描述**

添加OH_VBucket类型数据。

本接口仅将row的指针添加到OH_Data_VBuckets中，不拷贝row中的数据，也不接管row的所有权；row的内存由调用者申请，释放责任由调用者承担，须通过row的[destroy()](capi-rdb-oh-vbucket.md#destroy)方法销毁。

row须在所有使用该OH_Data_VBuckets对象的接口（例如[OH_Rdb_BatchInsert()](capi-relational-store-h.md#oh_rdb_batchinsert)）执行完成前保持有效。若row在被添加后、批量插入执行前被销毁，批量插入接口仍会返回成功，但该行数据不会被插入，造成数据丢失；该场景属于row生命周期使用不当，不属于接口缺陷。正确的释放顺序：先完成批量插入，再逐行调用row的[destroy()](capi-rdb-oh-vbucket.md#destroy)方法，最后调用[OH_VBuckets_Destroy()](capi-oh-data-values-buckets-h.md#oh_vbuckets_destroy)销毁OH_Data_VBuckets对象。

**起始版本：** 18


**参数：**

| 参数项                                                | 描述                                                         |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) *buckets | 表示指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。 |
| const [OH_VBucket](capi-rdb-oh-vbucket.md) *row           | 表示指向[OH_VBucket](capi-rdb-oh-vbucket.md)实例的指针。<br>本接口不接管row的所有权，row的有效性和销毁均由调用者负责。 |

**返回：**

| 类型 | 说明                                                         |
| ---- | ------------------------------------------------------------ |
| int  | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_PutRows()

```c
int OH_VBuckets_PutRows(OH_Data_VBuckets *buckets, const OH_Data_VBuckets *rows)
```

**描述**

添加OH_Data_VBuckets类型数据。

本接口仅保存rows中各行（[OH_VBucket](capi-rdb-oh-vbucket.md)）的指针，不接管所有权；各行须在相关操作（例如[OH_Rdb_BatchInsert()](capi-relational-store-h.md#oh_rdb_batchinsert)）完成前保持有效，并由调用者负责销毁，详见[OH_VBuckets_PutRow()](#oh_vbuckets_putrow)。

**起始版本：** 18


**参数：**

| 参数项                                                   | 描述                                                         |
| -------------------------------------------------------- | ------------------------------------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) *buckets    | 表示指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。 |
| const [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) *rows | 表示指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。 |

**返回：**

| 类型 | 说明                                                         |
| ---- | ------------------------------------------------------------ |
| int  | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

### OH_VBuckets_RowCount()

```c
int OH_VBuckets_RowCount(OH_Data_VBuckets *buckets, size_t *count)
```

**描述**

获取OH_Data_VBuckets中OH_VBucket的行数。

**起始版本：** 18


**参数：**

| 参数项                                                | 描述                                                         |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| [OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md) *buckets | 表示指向[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)实例的指针。 |
| size_t *count                                         | 一个输出参数，表示[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)中[OH_VBucket](capi-rdb-oh-vbucket.md)的个数。 |

**返回：**

| 类型 | 说明                                                         |
| ---- | ------------------------------------------------------------ |
| int  | 返回错误码。<br>返回RDB_OK表示成功。<br>返回RDB_E_INVALID_ARGS表示无效参数。 |

