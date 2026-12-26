# @ohos.net.sharing (Network Sharing)

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=e19796ede2bc7979a85b61871a1cfc25d7fbb0f2 translatedAt=2026-12-15T12:10:27.900Z pushedAt=2026-12-16T07:52:36.391Z nl=1 -->

This module allows you to share your device's network connectivity with other connected devices.

> **NOTE**
>
> The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.


## Modules to Import

```js
import { sharing } from '@kit.NetworkKit';
```

## NetHandle

type NetHandle = connection.NetHandle

Defines the handle of the data network. Before calling the **NetHandle** function, call the **getNetHandle** function to obtain a **NetHandle** object.

**System capability**: SystemCapability.Communication.NetManager.Core

| Type  | Description                                                        |
| ------ | ------------------------------------------------------------ |
| [connection.NetHandle](./js-apis-net-connection.md#nethandle) | Network connection information.|

## NetAddress

type NetAddress = connection.NetAddress

Defines a network address.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.Core

| Type | Description |
| ---- | ---- |
| [connection.NetAddress](./js-apis-net-connection.md#netaddress) | Network address information. |

## SharingIfaceType

Enumerates the network sharing types.

**Since:** 26.1.0

**System capability**: SystemCapability.Communication.NetManager.NetSharing

| Name | Value | Description |
| ---- | -- | ---- |
| SHARING_WIFI | 0 | Wi-Fi. |
| SHARING_USB | 1 | USB. |
| SHARING_BLUETOOTH | 2 | Bluetooth. |

## sharing.getSharingAddress

getSharingAddress(type: SharingIfaceType): Promise\<Array\<NetAddress>>

Obtains the shared IP address of the specified network sharing type. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Communication.NetManager.NetSharing

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| type | [SharingIfaceType](#sharingifacetype) | Yes | Network sharing type. The value **0** indicates Wi-Fi, **1** indicates USB, and **2** indicates Bluetooth. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<Array\<[NetAddress](#netaddress)>> | Promise object that returns the list of IP addresses of the sharing interface. The **port** field in the return value is fixed to 0 and can be ignored. An empty array is returned when sharing of this type is not enabled or has not entered the shared state. |

**Error codes**

For details about the error codes, see [Network Sharing Error Codes](errorcode-net-sharing.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| -------- | -------- |
| 201 | Permission verification failed.The application does not have the permission required to call the API. |
| 2200001 | Invalid parameter value. |
| 2200002 | Failed to connect to the service. |
| 2200003 | System internal error. |

**Example**

```js
import { sharing } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

// After enabling Wi-Fi hotspot sharing, call this interface to get the sharing interface IP for display to users or for establishing connections within the same network segment.
sharing.getSharingAddress(sharing.SharingIfaceType.SHARING_WIFI)
  .then((addresses: sharing.NetAddress[]) => {
    console.info(`getSharingAddress success, addresses: ${JSON.stringify(addresses)}`);
  })
  .catch((error: BusinessError) => {
    console.error(`getSharingAddress failed, code: ${error.code}, message: ${error.message}`);
  });
```
