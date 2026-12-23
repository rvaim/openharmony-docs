# OH_CertManager_UkeyAuthRequest

```c
typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest
```

## 概述

USB Key PIN码认证请求。

<!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest--><!--Device-typedef struct OH_CertManager_UkeyAuthRequest {...} OH_CertManager_UkeyAuthRequest-End-->

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**起始版本：** 26.1.0

**相关模块：** [CertManager](capi-certmanager.md)

**所在头文件：** [cm_dialog_type.h](capi-cm-dialog-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) keyUri | 表示USB Key证书凭据的唯一标识符，长度大于0且小于256。<br>**起始版本：** 26.1.0<br><!--Device-OH_CM_Blob keyUri--><!--Device-OH_CM_Blob keyUri-End--> |
| uint32_t timeoutDuration | USB Key认证对话框操作超时时间。 单位：s。取值应为[180, 600]内的整数。如取值不在该范围内，则设置为默认值300秒。<br>**起始版本：** 26.1.0<br><!--Device-uint32_t timeoutDuration--><!--Device-uint32_t timeoutDuration-End--> |
| [OH_CM_Blob](capi-certmanagertype-oh-cm-blob.md) customData | 传入USB Key鉴权对话框的自定义数据。长度限制2048字节以内。<br>**起始版本：** 26.1.0<br><!--Device-OH_CM_Blob customData--><!--Device-OH_CM_Blob customData-End--> |


