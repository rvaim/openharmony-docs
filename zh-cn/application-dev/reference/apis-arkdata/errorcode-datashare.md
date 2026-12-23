# 数据共享错误码
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @lvcong_oh-->
<!--Designer: @lvcong_oh-->
<!--Tester: @chenwan188; @logic42-->
<!--Adviser: @ge-yafang-->

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 15600000 内部错误

**错误信息**

Internal error. Possible causes: System error.

**错误描述**

调用DataShareResultSet对象的getRow()、getRows()接口时，系统内部产生此错误码。

**可能原因**

1. 系统错误，如空指针、内存不足、数据服务异常重启、I/O错误、IPC异常、JS引擎异常等。
2. 内部状态异常。

**处理步骤**

1. 查看错误日志，确认是否为空指针、内存不足、I/O错误、IPC异常、JS引擎异常等系统错误。若为数据服务异常重启，尝试重试；如果依然无法解决，可以提示用户重启应用、升级应用或升级设备版本。
2. 排查是否按接口文档正确使用接口（如是否存在结果集关闭后再使用、参数传入是否符合规范等），修正使用方式后重试。

## 15600001 DataShareResultSet对象被关闭

**错误信息**

The DataShareResultSet instance is already closed.

**错误描述**

DataShareResultSet对象被关闭后，继续使用该对象调用getRow()、getRows()接口时，系统会产生此错误码。

**可能原因**

调用close()接口关闭了DataShareResultSet对象后，继续使用该对象。

**处理步骤**

重新通过query()接口获取DataShareResultSet对象，再进行使用。

## 15600002 结果集为空或行索引越界

**错误信息**

The DataShareResultSet is empty or the row index is out of bounds.

**错误描述**

调用getRow()、getRows()等接口时，结果集为空，或当前行索引、position参数超出结果集有效行范围，系统会产生此错误码。

**可能原因**

1. 结果集为空（rowCount为0）时调用getRow()或getRows()接口。
2. 调用getRow()前未定位到有效行（例如未调用goToFirstRow()，或goToFirstRow()返回false）。
3. getRows()的position参数超出取值范围[0, rowCount-1]。

**处理步骤**

1. 调用rowCount属性确认结果集是否有数据。
2. 调用getRow()前，先调用goToFirstRow()并确认返回true。
3. 检查getRows()的position参数是否在[0, rowCount-1]范围内。

## 15600003 参数错误

**错误信息**

Invalid arguments. Possible causes: The input arguments are out of the valid range.

**错误描述**

调用getRows()接口时，传入的参数超出有效范围，系统会产生此错误码。

**可能原因**

1. maxCount参数传入0或负数。
2. position参数传入负数。

**处理步骤**

1. 检查maxCount参数是否为正整数。
2. 检查position参数是否为非负整数。

## 15700000 内部错误

**错误信息**

Inner error.

**错误描述**

内部错误。

**可能原因**

优先查看错误日志，通过日志可以详细了解错误原因，主要有以下几种：
1. 内部状态异常。
2. 错误地使用接口。
3. 权限配置错误。
4. 系统错误，如空指针、内存不足、数据服务异常重启、I/O错误、IPC异常、JS引擎异常等。

**处理步骤**

1. 开发者排查是否存在对象关闭后再使用。
2. 开发者排查是否按接口文档正确使用接口。
3. 开发者排查权限配置是否正确。
4. 尝试重试，如果依然无法解决，可以提示用户重启应用、升级应用或升级设备版本。

<!--Del-->
## 15700010 创建DataShareHelper异常

**错误信息**

The DataShareHelper fails to be initialized.

**错误描述**

创建DataShareHelper工具类异常时，系统会产生此错误码。

**可能原因**

1. 创建DataShareHelper时，接口createDataShareHelper的入参uri不正确。
2. 创建DataShareHelper时，接口createDataShareHelper的入参context不正确。
3. 创建DataShareHelper时，客户端从后台拉起DataShareExtension时，未配置后台拉起权限。

**处理步骤**

1. 咨询DataShare服务端提供者，获取正确的uri路径。
2. DataShare仅支持Stage模型，检查context是否为Stage模型的context。
3. 检查客户端是否有数据的读或者写权限，具体步骤如下：<br>
    （1） 找到数据提供者包名，在uri的path里面找，例如：uri = "datashareproxy://com.acts.ohos.data.datasharetest/test"。<br>
    （2） 根据包名找到配置，例如：bm dump --bundle-name com.acts.ohos.data.datasharetest，在里面找到DataShareExtension的配置，确认数据访问者是否有readPermission或writePermission中配置的权限。
<!--DelEnd-->

## 15700011 URI不存在

**错误信息**

The URI does not exist.

**错误描述**

添加/删除模板异常或者开启/关闭静默访问传入的uri格式或者路径错误时，系统会产生此错误码。

**可能原因**

1. 入参uri路径不正确。
2. 入参uri格式不正确。

**处理步骤**

咨询DataShare服务端提供者，获取正确的uri路径。

<!--Del-->
## 15700012 数据区不存在

**错误信息**

The data area does not exist.

**错误描述**

数据更新异常时，系统会产生此错误码。

**可能原因**

数据更新异常时，接口publish的入参bundleName不正确。

**处理步骤**

咨询DataShare服务端提供者，获取正确的bundleName。

## 15700013 DataShareHelper实例被关闭

**错误信息**

The DataShareHelper instance is already closed.

**错误描述**

DataShareHelper实例被关闭后，继续使用该实例会产生此错误码。

**可能原因**

调用close接口关闭了DataShareHelper实例后，继续使用该实例。

**处理步骤**

重新创建DataShareHelper实例，再进行使用。
<!--DelEnd-->

## 15700014 配置共享参数错误

**错误信息**

The parameter format is incorrect or the value range is invalid.

**错误描述**

1. 参数格式错误。

2. 参数值超出取值范围。

**可能原因**

1. URI长度超过256字节。

2. proxyData（代理数据配置项）的value长度超过4096字节。

3. 接口传入的URI数组长度超过32。

4. 接口传入的proxyData数组长度超过32。

5. URI格式校验失败。

**处理步骤**

1. 检查接口传入的URI数组或者proxyData数组中是否有URI的长度超过256字节。

2. 检查接口传入的proxyData数组中是否有proxyData的value长度超过4096字节。

3. 检查接口传入的URI数组的长度是否超过32。

4. 检查接口传入的proxyData数组的长度是否超过32。

5. 检查接口传入的URI数组或者proxyData数组中的URI是否满足格式校验：<br>
    uri的固定格式为`"datashareproxy://{bundleName}/{path}"`，其中bundleName为配置发布方应用的bundleName，path可随意填写。

## 15700015 访问URI权限错误

**错误信息**

No permission to access the data specified by the URI.

**错误描述**

没有权限访问URI所指定的数据。

**可能原因**

未申请访问指定数据所需的权限。

**处理步骤**

咨询数据提供方访问指定数据所需的权限。

<!--Del-->
## 15700016 订阅者列表参数错误

**错误信息**

Parameter error.

**错误描述**

参数错误。

**可能原因**

1. 数组参数长度超出范围。

2. 数组参数为空。

**处理步骤**

1. 检查接口传入的数组的长度是否超过50。

2. 检查接口传入的数组的长度是否为0。
<!--DelEnd-->