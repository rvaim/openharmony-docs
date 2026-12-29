# 数据共享结果集错误码
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @lvcong_oh-->
<!--Designer: @lvcong_oh-->
<!--Tester: @chenwan188; @logic42-->
<!--Adviser: @ge-yafang-->

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

<!--Del-->
## 15600000 内部错误

**错误信息**

Internal error. Possible causes: System error.

**错误描述**

系统内部错误。

**可能原因**

优先查看错误日志，通过日志可以详细了解错误原因，主要有以下几种：
1. 内部状态异常。
2. 错误地使用接口。

**处理步骤**

1. 排查内部状态是否异常，如存在异常可尝试重试。
2. 排查是否按接口文档正确使用接口，修正使用方式后重试。

## 15600001 DataShareResultSet结果集被关闭

**错误信息**

The DataShareResultSet instance is already closed.

**错误描述**

DataShareResultSet结果集已被关闭。

**可能原因**

结果集关闭后再使用。

**处理步骤**

重新获取DataShareResultSet结果集，再进行使用。

## 15600002 结果集为空或行索引越界

**错误信息**

The DataShareResultSet is empty or the row index is out of bounds.

**错误描述**

结果集为空或行索引越界。

**可能原因**

1. 结果集为空。
2. 当前行索引越界。
3. 指定的起始位置超出有效范围。

**处理步骤**

1. 确认结果集中是否有数据。
2. 确认当前行已定位到有效行。
3. 确认指定的起始位置在有效范围内。

## 15600003 参数错误

**错误信息**

Invalid arguments. Possible causes: The input arguments are out of the valid range.

**错误描述**

传入的参数超出有效范围。

**可能原因**

参数值范围错误。

**处理步骤**

检查传入的参数是否在有效范围内。
<!--DelEnd-->
