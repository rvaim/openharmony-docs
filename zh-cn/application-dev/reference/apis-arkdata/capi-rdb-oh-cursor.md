# OH_Cursor
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @baijidong-->
<!--Designer: @htt1997-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->

```c
typedef struct OH_Cursor {...} OH_Cursor
```

## 概述

表示结果集。提供通过查询数据库生成的数据库结果集的访问方法。

**起始版本：** 10

**相关模块：** [RDB](capi-rdb.md)

**所在头文件：** [oh_cursor.h](capi-oh-cursor-h.md)

### 成员变量

| 名称       | 描述                          |
| ---------- | ----------------------------- |
| int64_t id | OH_Cursor结构体的唯一标识符。 |


### 成员函数

| 名称                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [int (*getColumnCount)(OH_Cursor *cursor, int *count)](#getcolumncount) | 函数指针，获取结果集中的列数。                               |
| [int (*getColumnType)(OH_Cursor *cursor, int32_t columnIndex, OH_ColumnType *columnType)](#getcolumntype) | 函数指针，根据指定的列索引获取列类型。                       |
| [int (*getColumnIndex)(OH_Cursor *cursor, const char *name, int *columnIndex)](#getcolumnindex) | 函数指针，根据指定的列名获取列索引。                         |
| [int (*getColumnName)(OH_Cursor *cursor, int32_t columnIndex, char *name, int length)](#getcolumnname) | 函数指针，根据指定的列索引获取列名。                         |
| [int (*getRowCount)(OH_Cursor *cursor, int *count)](#getrowcount) | 函数指针，获取结果集中的行数。                               |
| [int (*goToNextRow)(OH_Cursor *cursor)](#gotonextrow)        | 函数指针，转到结果集的下一行。                               |
| [int (*getSize)(OH_Cursor *cursor, int32_t columnIndex, size_t *size)](#getsize) | 函数指针，当结果集中列的数据类型是BLOB或者TEXT时，获取其值所需的内存。 |
| [int (*getText)(OH_Cursor *cursor, int32_t columnIndex, char *value, int length)](#gettext) | 函数指针，以字符串形式获取当前行中指定列的值。               |
| [int (*getInt64)(OH_Cursor *cursor, int32_t columnIndex, int64_t *value)](#getint64) | 函数指针，以int64_t形式获取当前行中指定列的值。              |
| [int (*getReal)(OH_Cursor *cursor, int32_t columnIndex, double *value)](#getreal) | 函数指针，以double形式获取当前行中指定列的值。               |
| [int (*getBlob)(OH_Cursor *cursor, int32_t columnIndex, unsigned char *value, int length)](#getblob) | 函数指针，以字节数组的形式获取当前行中指定列的值。           |
| [int (*isNull)(OH_Cursor *cursor, int32_t columnIndex, bool *isNull)](#isnull) | 函数指针，检查当前行中指定列的值是否为null。                 |
| [int (*destroy)(OH_Cursor *cursor)](#destroy)                | 函数指针，关闭结果集。                                       |
| [int (*getAsset)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset *value)](#getasset) | 函数指针，以资产的形式获取当前行中指定列的值。               |
| [int (*getAssets)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset **value, uint32_t *length)](#getassets) | 函数指针，以资产数组的形式获取当前行中指定列的值。           |


## 成员函数说明

### getColumnCount()

```c
int (*getColumnCount)(OH_Cursor *cursor, int *count)
```

**描述**

函数指针，获取结果集中的列数。

**起始版本：** 10


**参数：**

| 参数项            | 描述                                         |
| ----------------- | -------------------------------------------- |
| OH_Cursor *cursor | 表示指向OH_Cursor实例的指针。                  |
| int *count        | 该参数是输出参数，结果集中的列数会写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getColumnType()

```c
int (*getColumnType)(OH_Cursor *cursor, int32_t columnIndex, OH_ColumnType *columnType)
```

**描述**

函数指针，根据指定的列索引获取列类型。

**起始版本：** 10

**参数：**

| 参数项                                                       | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| OH_Cursor *cursor                                            | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex                                          | 表示结果集中指定列的索引，索引值从0开始。                    |
| [OH_ColumnType](capi-oh-data-value-h.md#oh_columntype) *columnType | 该参数是输出参数，结果集中指定列的数据类型[OH_ColumnType](capi-oh-data-value-h.md#oh_columntype)会写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

[OH_ColumnType](capi-oh-data-value-h.md#oh_columntype)

### getColumnIndex()

```c
int (*getColumnIndex)(OH_Cursor *cursor, const char *name, int *columnIndex)
```

**描述**

函数指针，根据指定的列名获取列索引。

**起始版本：** 10


**参数：**

| 参数项            | 描述                                                 |
| ----------------- | ---------------------------------------------------- |
| OH_Cursor *cursor | 表示指向OH_Cursor实例的指针。                          |
| const char *name  | 表示结果集中指定列的名称。                           |
| int *columnIndex  | 该参数是输出参数，结果集中指定列的索引会写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getColumnName()

```c
 int (*getColumnName)(OH_Cursor *cursor, int32_t columnIndex, char *name, int length)
```

**描述**

函数指针，根据指定的列索引获取列名。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| char *name          | 该参数是输出参数，结果集中指定列的名称会写入该变量。         |
| int length          | 该参数为输入参数，表示开发者传入的包括终止符在内的列名字符串的总长度。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getRowCount()

```c
int (*getRowCount)(OH_Cursor *cursor, int *count)
```

**描述**

函数指针，获取结果集中的行数。

**起始版本：** 10


**参数：**

| 参数项            | 描述                                         |
| ----------------- | -------------------------------------------- |
| OH_Cursor *cursor | 表示指向OH_Cursor实例的指针。                  |
| int *count        | 该参数是输出参数，结果集中的行数会写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### goToNextRow()

```c
 int (*goToNextRow)(OH_Cursor *cursor)
```

**描述**

函数指针，转到结果集的下一行。

**起始版本：** 10


**参数：**

| 参数项            | 描述                        |
| ----------------- | --------------------------- |
| OH_Cursor *cursor | 表示指向OH_Cursor实例的指针。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getSize()

```c
int (*getSize)(OH_Cursor *cursor, int32_t columnIndex, size_t *size)
```

**描述**

函数指针，当结果集中列的数据类型是BLOB或者TEXT时，获取其值所需的内存。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| size_t *size        | 该参数是输出参数，BLOB或者TEXT数据所需内存大小会写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getText()

```c
int (*getText)(OH_Cursor *cursor, int32_t columnIndex, char *value, int length)
```

**描述**

函数指针，以字符串形式获取当前行中指定列的值。

若指定列为整型、浮点型、NULL或BLOB类型，会将其隐式转换为文本形式。整型转换为十进制文本；浮点型转换为其文本表示；NULL和BLOB转换为空字符串。若指定列为[TYPE_ASSET](capi-oh-data-value-h.md#oh_columntype)、[TYPE_ASSETS](capi-oh-data-value-h.md#oh_columntype)、[TYPE_FLOAT_VECTOR](capi-oh-data-value-h.md#oh_columntype)或[TYPE_UNLIMITED_INT](capi-oh-data-value-h.md#oh_columntype)，则会返回RDB_E_INVALID_OBJECT_TYPE。value需为非空指针且length需为正数，否则返回RDB_E_INVALID_ARGS（转换结果为空字符串时也需传入正数长度）；当length小于待写入数据的实际长度（含字符串结尾符）时，返回RDB_ERR。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                  |
| char *value         | 该参数是输出参数，结果集中指定列的值会以字符串形式写入该变量。 |
| int length          | 该参数是输入参数，表示value的长度，该值可通过getSize获取。   |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getInt64()

```c
int (*getInt64)(OH_Cursor *cursor, int32_t columnIndex, int64_t *value)
```

**描述**

函数指针，以int64_t形式获取当前行中指定列的值。

若指定列为文本、浮点型、NULL或BLOB类型，会将其隐式转换为整型。文本值按C标准库strtoll的解析规则转换，无法解析时返回0；浮点型截断取整；NULL和BLOB返回0。若指定列为[TYPE_ASSET](capi-oh-data-value-h.md#oh_columntype)、[TYPE_ASSETS](capi-oh-data-value-h.md#oh_columntype)、[TYPE_FLOAT_VECTOR](capi-oh-data-value-h.md#oh_columntype)或[TYPE_UNLIMITED_INT](capi-oh-data-value-h.md#oh_columntype)，则会返回RDB_E_INVALID_OBJECT_TYPE。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| int64_t *value      | 该参数是输出参数，结果集中指定列的值会以int64_t形式写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getReal()

```c
int (*getReal)(OH_Cursor *cursor, int32_t columnIndex, double *value)
```

**描述**

函数指针，以double形式获取当前行中指定列的值。

若指定列为整型、文本、NULL或BLOB类型，会将其隐式转换为浮点数。整型转换为浮点数；文本值按C标准库strtod的解析规则转换，无法解析时返回0.0；NULL和BLOB返回0.0。若指定列为[TYPE_ASSET](capi-oh-data-value-h.md#oh_columntype)、[TYPE_ASSETS](capi-oh-data-value-h.md#oh_columntype)、[TYPE_FLOAT_VECTOR](capi-oh-data-value-h.md#oh_columntype)或[TYPE_UNLIMITED_INT](capi-oh-data-value-h.md#oh_columntype)，则会返回RDB_E_INVALID_OBJECT_TYPE。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| double *value       | 该参数是输出参数，结果集中指定列的值会以double形式写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getBlob()

```c
int (*getBlob)(OH_Cursor *cursor, int32_t columnIndex, unsigned char *value, int length)
```

**描述**

函数指针，以字节数组的形式获取当前行中指定列的值。

若指定列为字符串、整型、浮点型、NULL或BLOB类型，会将其隐式转换为字节数组。字符串转换为其字节序列；整型、浮点型和NULL转换为空字节数组。若指定列为[TYPE_ASSET](capi-oh-data-value-h.md#oh_columntype)、[TYPE_ASSETS](capi-oh-data-value-h.md#oh_columntype)、[TYPE_FLOAT_VECTOR](capi-oh-data-value-h.md#oh_columntype)或[TYPE_UNLIMITED_INT](capi-oh-data-value-h.md#oh_columntype)，则会返回RDB_E_INVALID_OBJECT_TYPE。value需为非空指针且length需为正数，否则返回RDB_E_INVALID_ARGS。当length小于待写入数据的实际长度，或转换结果为空字节数组（如列值为NULL、空BLOB、整型或浮点型）时，返回RDB_ERR。

**起始版本：** 10


**参数：**

| 参数项               | 描述                                                         |
| -------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor    | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex  | 表示结果集中指定列的索引，索引值从0开始。                    |
| unsigned char *value | 该参数是输出参数，结果集中指定列的值会以字节数组形式写入该变量。 |
| int length           | 该参数为输入参数，表示传入的value的长度，该值可通过getSize获取。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### isNull()

```c
int (*isNull)(OH_Cursor *cursor, int32_t columnIndex, bool *isNull)
```

**描述**

函数指针，检查当前行中指定列的值是否为null。

**起始版本：** 10


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| bool *isNull        | 该参数是输出参数，如果当前行中指定列的值为null，该值为true，否则为false。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### destroy()

```c
int (*destroy)(OH_Cursor *cursor)
```

**描述**

函数指针，关闭结果集。

**起始版本：** 10


**参数：**

| 参数项            | 描述                        |
| ----------------- | --------------------------- |
| OH_Cursor *cursor | 表示指向OH_Cursor实例的指针。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getAsset()

```c
int (*getAsset)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset *value)
```

**描述**

函数指针，以资产的形式获取当前行中指定列的值。

**起始版本：** 11


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| Data_Asset *value   | 该参数是输出参数，结果集中指定列的值会以资产形式写入该变量。 |

**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)

### getAssets()

```c
int (*getAssets)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset **value, uint32_t *length)
```

**描述**

函数指针，以资产数组的形式获取当前行中指定列的值。

**起始版本：** 11


**参数：**

| 参数项              | 描述                                                         |
| ------------------- | ------------------------------------------------------------ |
| OH_Cursor *cursor   | 表示指向OH_Cursor实例的指针。                                  |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。                    |
| Data_Asset **value  | 该参数是输出参数，结果集中指定列的值会以资产数组形式写入该变量。 |
| uint32_t *length    | 既是入参又是出参：作为入参，需要开发者传入一个uint32_t类型的变量，表示输入缓冲区的大小；作为出参，表示函数执行后，length指向的变量会被更新为实际返回的资产数组的长度。 |


**返回：**

| 类型 | 说明                                       |
| ---- | ------------------------------------------ |
| int  | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)