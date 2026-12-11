# Model Management Error Codes
<!--Kit: Model Manager System Kit-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @sonder66-->
<!--Designer: @sonder66-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=d358dda83dd4025b322388eb7ab75420d7d2437b translatedAt=2026-12-09T02:17:23.390Z pushedAt=2026-12-11T01:55:26.663Z nl=1 -->


> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 37001001 Internal Service Error

**Error Message**

Internal service error.

**Description**

Internal error of the model management service.

**Possible Causes**

1. The model management service has not completed initialization, or the service process exits abnormally.
2. Inter-process communication of the service fails.
3. Other unclassified internal errors.

**Solution**

1. Wait for the service to complete initialization and retry. If the failure persists, restart the device and try again.
2. Retry later. If the failure persists, restart the device and try again.
3. Collect the hilog error logs and contact technical support.

## 37001002 Model Processing Failure

**Error Message**

Model processing failed.

**Description**

Model processing failed.

**Possible Causes**

1. The model package is corrupted.
2. Failed to decompress, install, or copy the model package.

**Solution**
1. Trigger the download or update again and confirm that the model package is complete.
2. Check whether the device storage space and model configuration are normal.

## 37002001 Model Does Not Exist

**Error Message**

Model not found.

**Description**

The specified model is not registered in the model configuration.

**Possible Causes**

The model name is incorrect.

**Solution**

Confirm whether the model name is correct.

## 37002002 Model Not Installed

**Error Message**

Model not installed.

**Description**

The model is not installed on the device.

**Possible Causes**

The model is not yet installed on the device.

**Solution**

Call [downloadModel()](js-apis-modelManager-sys.md#modelmanagerdownloadmodel) to download and install the model, and then retry.

## 37002003 Model Not Supported

**Error Message**

Model not supported.

**Description**

The current device does not support the specified model.

**Possible Causes**

The model name is incorrect.

**Solution**

Check whether the model name is correct.

## 37002004 No New Version Available

**Error Message**

No new version available.

**Description**

The model is already the latest version, and no new version is available for download.

**Possible Causes**

The currently installed version is the same as the latest version on the server.

**Solution**

Before calling the download API, call [checkModelUpdate()](js-apis-modelManager-sys.md#modelmanagercheckmodelupdate) to check for updates.

## 37003001 Operation Not Allowed in Current Model State

**Error Message**

Operation not allowed in current state.

**Description**

The current model state does not allow this operation to be performed.

**Possible Causes**

The model is in a state in which this operation cannot be performed.

**Solution**

Call [getInstallModelInfo()](js-apis-modelManager-sys.md#modelmanagergetinstallmodelinfo) to query the current model state, confirm the valid state for the current operation, and then retry.

## 37003002 Download Task Does Not Exist

**Error Message**

Download task not found.

**Description**

The specified model download task does not exist, and the download, pause, resume, or cancel operation cannot be performed.

**Possible Causes**

1. The download task has been completed, canceled, or not yet created.
2. The task record is lost after the download engine restarts, and the model state has not yet been synchronized.

**Solution**

1. Call [getInstallModelInfo()](js-apis-modelManager-sys.md#modelmanagergetinstallmodelinfo) to query the model state, confirm that an in-progress download task exists, and then retry.
2. Call [downloadModel()](js-apis-modelManager-sys.md#modelmanagerdownloadmodel) again to create a download task.

## 37003003 WLAN Automatic Download Disabled

**Error Message**

WLAN auto download disabled.

**Description**

The model requires WLAN automatic download, but the corresponding switch is disabled.

**Possible Causes**

The WLAN automatic download switch is disabled.

**Solution**

Enable the WLAN automatic download switch and retry.

## 37003004 Network Unavailable

**Error Message**

Network unavailable.

**Description**

The current network is abnormal, and the model download cannot be performed.

**Possible Causes**

1. The device network is abnormal or not connected.
2. The download network type configured for the model does not match the current network.

**Solution**

1. Check the network connection and retry.
2. Switch the network and retry.

## 37003005 Insufficient Disk Space

**Error Message**

Insufficient disk space.

**Description**

The device storage space is insufficient, and the model download or decompression and installation cannot be completed.

**Possible Causes**

The available device storage space is insufficient.

**Solution**

Clear the device storage space and retry.

## 37003006 WLAN Unavailable

**Error Message**

WLAN unavailable.

**Description**

The model allows download only over WLAN, but WLAN is currently unavailable.

**Possible Causes**

WLAN is not connected or unavailable.

**Solution**

Connect to an available WLAN and retry.

## 37004001 Waiting for User Download Authorization

**Error Message**

Waiting for download authorization.

**Description**

Waiting for user download authorization. This is an informational notification.

**Possible Causes**

The model that allows download over the cellular network has not obtained user authorization.

**Solution**

No action required.

## 37004002 User Denies Download Authorization

**Error Message**

The user has denied the download.

**Description**

The user denies download authorization. This is an informational notification.

**Possible Causes**

The user denies download authorization.

**Solution**

No action required.

## 37004003 User Grants Download Authorization

**Error Message**

The user has authorized the download.

**Description**

The user grants download authorization. This is an informational notification.

**Possible Causes**

The user grants download authorization.

**Solution**

No action required.
