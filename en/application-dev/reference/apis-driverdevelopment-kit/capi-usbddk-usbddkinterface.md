# UsbDdkInterface
<!--Kit: Driver Development Kit-->
<!--Subsystem: Driver-->
<!--Owner: @zgene94-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=f319a1f5f4fb3dc589c0619d1ee8f7eaf4bd8837 translatedAt=2026-12-25T03:31:55.344Z pushedAt=2026-12-25T06:16:03.566Z nl=1 -->

```c
typedef struct UsbDdkInterface {...} UsbDdkInterface
```

## Overview

Defines a USB DDK API, which is a collection of alternate settings for a particular USB interface.

**Since**: 10

**Related module**: [UsbDdk](capi-usbddk.md)

**Header file:** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| uint8_t numAltsetting | Number of alternate settings of the USB interface. |
| [struct UsbDdkInterfaceDescriptor](capi-usbddk-usbddkinterfacedescriptor.md)* altsetting | Pointer to the array of alternate settings of the USB interface. The length of the array is specified by **numAltsetting**. |


