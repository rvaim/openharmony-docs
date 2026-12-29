# UsbEndpointDescriptor
<!--Kit: Driver Development Kit-->
<!--Subsystem: Driver-->
<!--Owner: @zgene94-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=f319a1f5f4fb3dc589c0619d1ee8f7eaf4bd8837 translatedAt=2026-12-25T03:32:05.186Z pushedAt=2026-12-25T06:16:36.274Z nl=1 -->

```c
typedef struct UsbEndpointDescriptor {...} __attribute__((packed)) UsbEndpointDescriptor
```

## Overview

Defines standard endpoint descriptors, which correspond to **Standard Endpoint Descriptor** in the USB protocol.

**Since**: 10

**Related module**: [UsbDdk](capi-usbddk.md)

**Header file:** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| uint8_t bLength | Size of this descriptor, in bytes. |
| uint8_t bDescriptorType | Descriptor type.|
| uint8_t bEndpointAddress | Endpoint address, including the endpoint number and endpoint direction.|
| uint8_t bmAttributes | Endpoint attributes, including the transfer type, synchronization type, and usage type. |
| uint16_t wMaxPacketSize | Maximum packet size supported by an endpoint, in bytes. |
| uint8_t bInterval | Interval for polling endpoints for data transfer. |
| uint8_t bRefresh | Refresh rate for audio devices.|
| uint8_t bSynchAddress | Endpoint synchronization address for audio devices.|


