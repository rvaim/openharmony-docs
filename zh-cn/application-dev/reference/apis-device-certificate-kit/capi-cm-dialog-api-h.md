# cm_dialog_api.h

## 概述

定义打开证书管理对话框相关的API接口。

**引用文件：** <device_certificate/certmanager/cm_dialog_api.h>

**库：** libohcert_manager.z.so

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

**相关模块：** [CertManager](capi-certmanager.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo \*dialogInfo, const OH_CertManager_UkeyAuthRequest \*ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void \*callerContext)](#oh_certmanager_openauthdialogforukeyprovider) | 打开USB Key的PIN码认证对话框。该接口仅限USB Key驱动应用调用。实现支付、证书更新等场景下的自定义对话框功能。 USB Key认证对话框需要USB Key驱动应用实现。该接口为异步调用，使用OH_CertManager_UkeyAuthDialogResultCallback返回结果。 |

## 函数说明

### OH_CertManager_OpenAuthDialogForUkeyProvider()

```c
int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)
```

**描述：**

打开USB Key的PIN码认证对话框。该接口仅限USB Key驱动应用调用。实现支付、证书更新等场景下的自定义对话框功能。 USB Key认证对话框需要USB Key驱动应用实现。该接口为异步调用，使用OH_CertManager_UkeyAuthDialogResultCallback返回结果。

<!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)--><!--Device-int32_t OH_CertManager_OpenAuthDialogForUkeyProvider(const OH_CertManager_UkeyAuthDialogInfo *dialogInfo, const OH_CertManager_UkeyAuthRequest *ukeyAuthRequest, OH_CertManager_UkeyAuthDialogResultCallback callback, const void *callerContext)-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**需要权限：** ohos.permission.CRYPTO_EXTENSION_REGISTER

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_CertManager_UkeyAuthDialogInfo](capi-certmanager-oh-certmanager-ukeyauthdialoginfo.md) \*dialogInfo | [in] 需要打开的USB Key PIN码认证对话框信息。 |
| [const OH_CertManager_UkeyAuthRequest](capi-certmanager-oh-certmanager-ukeyauthrequest.md) \*ukeyAuthRequest | [in] USB Key凭证认证请求信息。 |
| [OH_CertManager_UkeyAuthDialogResultCallback](capi-cm-dialog-type-h.md#oh_certmanager_ukeyauthdialogresultcallback) callback | [in] 回调函数，返回异步调用结果。 |
| const void \*callerContext | [in] 调用方的上下文信息，会在回调函数中返回给调用方。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 证书管理的错误码，包含了函数返回值和callback回调的结果码定义。<ul> <li>[OH_CERTMANAGER_DIALOG_SUCCESS](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 操作成功。</li> <li>[OH_CERTMANAGER_DIALOG_HAS_NO_PERMISSION](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 权限校验失败。</li> <li>[OH_CERTMANAGER_DIALOG_CAPABILITY_NOT_SUPPORTED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 设备不支持。</li> <li>[OH_CERTMANAGER_DIALOG_INNER_FAILURE](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 内部错误，请重试。可能原因：<br>1.IPC通信失败。<br>2.内存操作错误。<br>3.文件操作错误。</li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_CANCELED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 用户在USB Key认证对话框中取消操作。</li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): USB Key PIN码认证失败。可能的原因：<br>1.指定的keyUri不存在。<br>2.USB Key状态异常，请提示用户检查USB Key的状态。</li> <li>[OH_CERTMANAGER_DIALOG_NOT_COMPLY_SECURITY_POLICY](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 该操作不符合设备的安全策略。只有PC/2in1设备才能拉起UkeyAuthExtensionAbility类型的的对话框。</li> <li>[OH_CERTMANAGER_DIALOG_PARAMETER_VALIDATION_FAILED](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 入参校验失败。可能原因：<br>1.参数格式错误。<br>2.参数范围无效。</li> <li>[OH_CERTMANAGER_DIALOG_OPERATION_TIMEOUT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): 用户在USB Key认证对话框的操作超时。</li> <li>[OH_CERTMANAGER_DIALOG_NOT_CONCURRENT_SUPPORT](capi-cm-dialog-type-h.md#oh_certmanager_dialog_errorcode): API不支持并发调用。</li> </ul> |


