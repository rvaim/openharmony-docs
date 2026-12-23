# cm_dialog_type.h

## 概述

定义证书管理对话框API所使用的宏、枚举值、数据结构和错误码。

**引用文件：** <device_certificate/certmanager/cm_dialog_type.h>

**库：** libohcert_manager.z.so

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

**相关模块：** [CertManager](capi-certmanager.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) | OH_CertManager_UkeyAuthDialogInfo | 需要打开的USB Key认证对话框信息。 |
| [OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) | OH_CertManager_UkeyAuthRequest | USB Key PIN码认证请求。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_CertManager_Dialog_ErrorCode](#oh_certmanager_dialog_errorcode) | OH_CertManager_Dialog_ErrorCode | 证书管理对话框模块的错误码。 |
| [OH_CertManager_AbilityType](#oh_certmanager_abilitytype) | OH_CertManager_AbilityType | ability类型。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void \*callerContext)](#oh_certmanager_ukeyauthdialogresultcallback) | OH_CertManager_UkeyAuthDialogResultCallback | 定义USB Key PIN码认证回调函数。 参数resultCode为证书管理的错误码，请参考[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数的错误码定义。 参数callerContext为调用方的上下文信息，通过[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数进行指定。 |

## 枚举类型说明

### OH_CertManager_Dialog_ErrorCode

```c
enum OH_CertManager_Dialog_ErrorCode
```

**描述：**

证书管理对话框模块的错误码。

<!--Device-enum OH_CertManager_Dialog_ErrorCode--><!--Device-enum OH_CertManager_Dialog_ErrorCode-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CERTMANAGER_DIALOG_SUCCESS = 0 | 操作成功。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0--><!--Device-OH_CERTMANAGER_DIALOG_SUCCESS = 0-End--> |
| OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201 | 权限校验失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201--><!--Device-OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION = 201-End--> |
| OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801 | 系统能力不支持当前设备。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801--><!--Device-OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED = 801-End--> |
| OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001 | 内部错误。可能原因：1.IPC通信失败；2.内存操作错误；3.文件操作错误。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001--><!--Device-OH_CERTMANAGER_DIALOG_INNER_FAILURE = 29700001-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002 | 用户在证书管理对话框中取消操作。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_CANCELED = 29700002-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003 | 用户在证书管理对话框中操作失败。例如安装证书失败。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_FAILED = 29700003-End--> |
| OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004 | 设备不支持当前接口。例如该设备不允许拉起安装用户CA证书对话框。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004--><!--Device-OH_CERTMANAGER_DIALOG_DEVICE_NOT_SUPPORTED = 29700004-End--> |
| OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005 | 该操作不符合设备的安全策略。例如设备不允许用户管理GLOBAL_USER的CA证书。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005--><!--Device-OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY = 29700005-End--> |
| OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006 | 参数校验失败，例如参数格式或参数范围无效。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006--><!--Device-OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED = 29700006-End--> |
| OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007 | 没有可用证书。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007--><!--Device-OH_CERTMANAGER_DIALOG_NO_AVAILABLE_CERTIFICATE = 29700007-End--> |
| OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008 | 密码不正确。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008--><!--Device-OH_CERTMANAGER_DIALOG_PASSWORD_IS_INCORRECT = 29700008-End--> |
| OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009 | 证书管理对话框操作超时。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009--><!--Device-OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT = 29700009-End--> |
| OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010 | API不支持并发调用。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010--><!--Device-OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT = 29700010-End--> |

### OH_CertManager_AbilityType

```c
enum OH_CertManager_AbilityType
```

**描述：**

ability类型。

<!--Device-enum OH_CertManager_AbilityType--><!--Device-enum OH_CertManager_AbilityType-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1 | UkeyAuthExtensionAbility类型的ability。<br>**起始版本：** 26.1.0<br><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1--><!--Device-OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY = 1-End--> |


## 函数说明

### OH_CertManager_UkeyAuthDialogResultCallback()

```c
typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)
```

**描述：**

定义USB Key PIN码认证回调函数。 参数resultCode为证书管理的错误码，请参考[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数的错误码定义。 参数callerContext为调用方的上下文信息，通过[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数进行指定。

<!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)--><!--Device-typedef void (*OH_CertManager_UkeyAuthDialogResultCallback)(int32_t resultCode, void *callerContext)-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t resultCode | 证书管理的错误码，请参考[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数的错误码定义。 |
| void *callerContext | 调用方的上下文信息，通过[OH_CertManager_OpenAuthDialogForUkeyProvider()](capi-cm-dialog-api-h.md#oh_certmanager_openauthdialogforukeyprovider)函数进行指定。 |
