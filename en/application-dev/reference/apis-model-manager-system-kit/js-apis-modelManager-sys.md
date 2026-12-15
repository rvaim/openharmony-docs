# @ohos.data.modelManager (Model Management) (System API)
<!--Kit: Model Manager System Kit-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @sonder66-->
<!--Designer: @sonder66-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=0f91661f098929da5eb9c570eca440f6f5c8562c translatedAt=2026-12-09T02:20:17.093Z pushedAt=2026-12-11T01:55:28.796Z nl=1 -->

Provides model management capabilities for system applications, such as managing system AI models. After a model is integrated into model management, you can implement update check, download, pause, resume, cancel, state information query, download authorization result reporting, and model state subscription.

> **NOTE**
>
> - The APIs of this module are system APIs.
> - When the device does not declare the system capability **SystemCapability.DistributedDataManager.ModelManager**, the APIs of this module are unavailable. It is recommended that you use [canIUse()](../common/js-apis-syscap.md#caniuse) to check whether the device supports the capability.

**Since:** 26.1.0

## Modules to Import

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## ModelInfo

Defines the basic information about a model.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.ModelManager

| Name         | Type   | Read-Only | Optional | Description |
| ------------ | ------ | ---- | ---- | ---- |
| modelName    | string | No   | No   | Model name, which is the unique identifier of the model.<br>The maximum length is 256 bytes and it cannot be empty. |
| modelVersion | string | No   | Yes   | Model version.<br>The maximum length is 64 bytes, with no fixed format requirement. Default value: "". |
| modelPath    | string | No   | Yes   | Absolute path of the model installation directory. It is written by the server after model installation is complete and is only used for query result return. The server does not parse this parameter when the update check, download, pause, resume, and cancel APIs are called.<br>The maximum length is 1024 bytes. Default value: "". |
| modelSize    | number | No   | Yes   | Model size.<br>The value range is [0,2^63-1]. The unit is byte. The value is an integer. Default value: 0. |
| extParam     | string | No   | Yes   | Extended parameter of the model. The content is defined by the developer, with no fixed format requirement. The server does not parse its meaning and returns it as is in the status callback.<br>The maximum length is 4096 bytes. Default value: "". |

## ModelStatusInfo

Defines the status information of a model. It inherits from [ModelInfo](#modelinfo), can be obtained through [getInstallModelInfo](#modelmanagergetinstallmodelinfo), and can be reported through the [onModelStatusChange](#modelmanageronmodelstatuschange) callback.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.ModelManager

| Name      | Type                        | Read-Only | Optional | Description |
| --------- | --------------------------- | ---- | ---- | ---- |
| status    | [ModelStatus](#modelstatus) | No   | No   | Current status of the model. |
| progress  | number                      | No   | No   | Progress of the model download. The value is an integer, displayed as a percentage, and the value range is [0,100]. The value is an integer. |
| isEnabled | boolean                     | No   | No   | Whether the model is enabled. **true** indicates that the model is enabled; **false** indicates that the model is not enabled. |
| errorCode | number                      | No   | Yes   | Error code delivered with the state. It is valid only in the event callback.<br>It is [37004001](errorcode-modelManager.md#37004001-waiting-for-user-download-authorization) when waiting for user download authorization, [37004002](errorcode-modelManager.md#37004002-user-denies-download-authorization) when the user denies download authorization, and [37004003](errorcode-modelManager.md#37004003-user-grants-download-authorization) when the user grants download authorization. It is [37003005](errorcode-modelManager.md#37003005-insufficient-disk-space) when the device runs out of disk space during model file decompression. It is [37001002](errorcode-modelManager.md#37001002-model-processing-failure) when the model download, copy, or installation fails for other reasons.<br>The value is an integer. Default value: undefined. |

## ModelStatus

Enumerates the model status.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.ModelManager

| Name            | Value | Description |
| --------------- | -- | ---- |
| UNKNOWN         | 0  | The model status is unknown. |
| READY           | 1  | The model is deployed and available. This is the final status after successful download and installation. |
| UNDOWNLOADED    | 2  | The model is not downloaded. |
| DOWNLOADING     | 3  | The model is being downloaded. |
| DOWNLOAD_FAILED | 4  | The model download failed. |
| DOWNLOAD_PAUSED | 5  | The model download is paused. |
| NEED_UPDATE     | 6  | There is an available new version of the model. |
| COPYING         | 7  | The model package is being copied. |
| COPY_FAILED     | 8  | The model package copy failed. |
| INSTALLING      | 9  | The model is being installed. |
| INSTALL_FAILED  | 10 | The model installation failed. |
| WAITING_AUTH    | 11 | The model download is waiting for user authorization. |

## DownloadAuthResult

Enumerates the user download authorization results.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.ModelManager

| Name       | Value | Description |
| ---------- | -- | ---- |
| DENIED     | 0  | The user denies download authorization. |
| AUTHORIZED | 1  | The user grants download authorization. |

## modelManager.checkModelUpdate

checkModelUpdate(modelInfo: ModelInfo): Promise&lt;boolean&gt;

Checks whether there is an available update version for the specified model. This API only checks for updates and does not trigger a download. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                    | Mandatory | Description |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | Yes   | Model information.<br>If **modelVersion** of [ModelInfo](#modelinfo) is not passed, the check is performed based on the installed version. |

**Return value**

| Type                   | Description |
| ---------------------- | ---- |
| Promise&lt;boolean&gt; | Promise used to return the result. **true** indicates that there is an available update version; **false** indicates that there is no available update version. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003006 | WLAN unavailable. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.checkModelUpdate(modelInfo).then((isUpdateAvailable: boolean) => {
    if (isUpdateAvailable) {
      console.info('Update available, ready to download.');
    } else {
      console.info('No update available.');
    }
  }).catch((err: BusinessError) => {
    console.error(`Failed to check model update. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.getInstallModelInfo

getInstallModelInfo(modelName: string): Promise&lt;ModelStatusInfo&gt;

Queries the status information of the specified model. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type   | Mandatory | Description |
| --------- | ------ | ---- | ---- |
| modelName | string | Yes   | Model name. For the value, see **modelName** in [ModelInfo](#modelinfo).<br>The maximum length is 256 bytes and it cannot be empty. |

**Return value**

| Type                                 | Description |
| ------------------------------------ | ---- |
| Promise&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | Promise used to return the model status information. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
try {
  modelManager.getInstallModelInfo(modelName).then((info: modelManager.ModelStatusInfo) => {
    console.info(`Model name: ${info.modelName}, version: ${info.modelVersion}, status: ${info.status}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to get install model info. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.downloadModel

downloadModel(modelInfo: ModelInfo): Promise&lt;void&gt;

Downloads the specified model. This API uses a promise to return the result.

> **NOTE**
>
> - A downloadable version must exist. If the model is already the latest version, error code [37002004](errorcode-modelManager.md#37002004-no-new-version-available) is returned.
> - For models that allow cellular network download, this API may trigger a system authorization dialog box when user authorization has not been obtained. The server starts the download task on its own after authorization is granted.
> - If the model already has a download task, this API only enqueues the request, and the promise is resolved immediately.
> - If no callback is registered through [onModelStatusChange](#modelmanageronmodelstatuschange), status changes and download progress will not be delivered.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                    | Mandatory | Description |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | Yes   | Model information. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37002004 | No new version available. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003005 | Insufficient disk space. |
| 37003006 | WLAN unavailable. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.downloadModel(modelInfo).then(() => {
    console.info('Succeeded in downloading model.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to download model. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.pauseDownload

pauseDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

Pauses the download of the specified model. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                    | Mandatory | Description |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | Yes   | Model information. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.pauseDownload(modelInfo).then(() => {
    console.info('Succeeded in pausing download.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to pause download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.resumeDownload

resumeDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

Resumes the download of the specified model. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                    | Mandatory | Description |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | Yes   | Model information. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.resumeDownload(modelInfo).then(() => {
    console.info('Succeeded in resuming download.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to resume download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.cancelDownload

cancelDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

Cancels the download of the specified model. This API uses a promise to return the result.

> **NOTE**
>
> - If an installed version exists, the model status changes to **READY** after this API is called and the cancellation succeeds.
> - If no installed version exists, the status changes to **UNDOWNLOADED** after this API is called and the cancellation succeeds.
> - A canceled task cannot be resumed. To download again, call [downloadModel](#modelmanagerdownloadmodel).

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                    | Mandatory | Description |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | Yes   | Model information. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.cancelDownload(modelInfo).then(() => {
    console.info('Succeeded in canceling download.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to cancel download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.onModelStatusChange

onModelStatusChange(modelName: string, callback: Callback&lt;ModelStatusInfo&gt;): void

Subscribes to the status change event of the specified model.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                                              | Mandatory | Description |
| --------- | ------------------------------------------------- | ---- | ---- |
| modelName | string                                            | Yes   | Model name. For the value, see modelName in [ModelInfo](#modelinfo).<br>The maximum length is 256 bytes and it cannot be empty. |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | Yes   | Callback invoked to return the model status information. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002003 | Model not supported. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status: ${info.status}, progress: ${info.progress}`);
};
try {
  modelManager.onModelStatusChange(modelName, callback);
  console.info('Succeeded in subscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to subscribe model status change. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.offModelStatusChange

offModelStatusChange(modelName?: string, callback?: Callback&lt;ModelStatusInfo&gt;): void

Unsubscribes from the status change event of the specified model.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                                              | Mandatory | Description |
| --------- | ------------------------------------------------- | ---- | ---- |
| modelName | string                                            | No   | Model name. For the value, see modelName in [ModelInfo](#modelinfo).<br>The maximum length is 256 bytes and it cannot be empty. Default value: unsubscribes from all model subscriptions of the current application. |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | No   | Callback to be removed.<br>Default value: when not passed, all callbacks are removed. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status: ${info.status}`);
};
try {
  modelManager.onModelStatusChange(modelName, callback);
  modelManager.offModelStatusChange(modelName, callback);
  console.info('Succeeded in unsubscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to unsubscribe model status change. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.downloadWithAuthorization

downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise&lt;void&gt;

Starts the download after the system application itself obtains explicit user authorization. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.AUTH_MODEL_DOWNLOAD

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type                                      | Mandatory | Description |
| ---------- | ----------------------------------------- | ---- | ---- |
| modelInfo  | [ModelInfo](#modelinfo)                   | Yes   | Model information. |
| authResult | [DownloadAuthResult](#downloadauthresult) | Yes   | Authorization result. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
let authResult: modelManager.DownloadAuthResult = modelManager.DownloadAuthResult.AUTHORIZED;
try {
  modelManager.downloadWithAuthorization(modelInfo, authResult).then(() => {
    console.info('Succeeded in reporting authorization result.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to report authorization result. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.reportModelUsage

reportModelUsage(modelName: string): Promise&lt;void&gt;

Reports the usage behavior of the specified model. After the server verifies that the model name is valid, it persistently records the latest usage timestamp of the model. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.DCAS_OTA_PERMISSION

**System capability**: SystemCapability.DistributedDataManager.ModelManager

**Parameters**

| Name | Type   | Mandatory | Description |
| --------- | ------ | ---- | ---- |
| modelName | string | Yes   | Model name. For the value, see modelName in [ModelInfo](#modelinfo).<br>The maximum length is 256 bytes and it cannot be empty. |

**Return value**

| Type                | Description |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Model Management Error Codes](errorcode-modelManager.md).

| ID | Error Message |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |

**Example**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
try {
  modelManager.reportModelUsage(modelName).then(() => {
    console.info('Succeeded in reporting model usage.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to report model usage. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```
