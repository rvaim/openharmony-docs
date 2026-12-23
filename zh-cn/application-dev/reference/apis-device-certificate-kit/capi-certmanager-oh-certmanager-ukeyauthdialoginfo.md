# OH_CertManager_UkeyAuthDialogInfo

```c
typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo
```

## 概述

需要打开的USB Key认证对话框信息。

<!--Device-typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo--><!--Device-typedef struct OH_CertManager_UkeyAuthDialogInfo {...} OH_CertManager_UkeyAuthDialogInfo-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

**相关模块：** [CertManager](capi-device-certificate-kit-certmanager.md)

**所在头文件：** [cm_dialog_type.h](capi-cm-dialog-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) abilityName | USB Key认证对话框的ability名称。最大长度为256字节，且不能为空。<br>**起始版本：** 26.1.0<br><!--Device-OH_CM_Blob abilityName--><!--Device-OH_CM_Blob abilityName-End--> |
| [OH_CertManager_AbilityType](capi-cm-dialog-type-h.md#oh_certmanager_abilitytype) abilityType | USB Key认证对话框的ability类型。当前仅支持OH_CERTMANAGER_UKEY_AUTH_EXTENSION_ABILITY类型。<br>**起始版本：** 26.1.0<br><!--Device-OH_CertManager_AbilityType abilityType--><!--Device-OH_CertManager_AbilityType abilityType-End--> |


