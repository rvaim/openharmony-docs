---
kits: ["Connectivity Kit / 短距通信服务"]
description: "解释BLE GATT连接遇链路异常（如0x3E）时未立即返回连接超时的原因，并给出应用侧设置连接超时、调用disconnect后再调用connect以刷新周期性重试间隔的方案。"
keywords: [BLE, GATT, 连接超时, 连接重试, 0x3E, disconnect, connect, BLEConnectionStateChange]
doctype: faq
status: active
---

# BLE GATT连接遇到链路异常时未立即返回连接超时

<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @enjoy_sunshine-->
<!--Designer: @tangjia15-->
<!--Tester: @wangfeng517-->
<!--Adviser: @zhang_yixin13-->

## 问题现象

在BLE蓝牙应用开发过程中，调用[GattClientDevice.connect()](../../reference/apis-connectivity-kit/js-apis-bluetooth-ble.md#connect-1)接口发起GATT连接时，如果蓝牙链路建立过程中出现特定异常（例如0x3E），导致链路建立失败，系统不会立即向应用返回连接超时，应用侧可能长时间处于连接中状态，且无法收到[STATE_CONNECTED](../../reference/apis-connectivity-kit/js-apis-bluetooth-constant.md#profileconnectionstate)状态。

## 问题原因

GATT连接建立过程由蓝牙协议栈控制。遇到0x3E等导致链路建立失败的异常时，协议栈不会立即向应用返回连接超时，而是按以下策略处理：

- 蓝牙协议栈会立即重试，尝试重新建立蓝牙链路。
- 若连续多次重试仍未成功，系统将切换为周期性的低频重试，以兼顾连接成功率与系统功耗。

由于存在上述重试机制，应用调用connect接口后可能等待较长时间才能得到连接结果，且周期性低频重试的间隔在重试过程中不会自动重置。

## 解决方案

建议应用侧增加连接超时控制，不要完全依赖系统返回连接超时：

- 调用connect接口时启动应用层连接超时定时器，超时时间可参考10s左右设置；若超过该时长仍未收到STATE_CONNECTED状态，则判断本次连接超时。具体时长需由应用结合自身业务场景调整。
- 连接超时后，先调用[GattClientDevice.disconnect()](../../reference/apis-connectivity-kit/js-apis-bluetooth-ble.md#disconnect-1)接口断开当前连接，再重新调用connect接口发起连接，以刷新蓝牙协议栈的周期性重试间隔。
- 在[on('BLEConnectionStateChange')](../../reference/apis-connectivity-kit/js-apis-bluetooth-ble.md#onbleconnectionstatechange)回调中更新连接状态：收到STATE_CONNECTED状态后清除超时定时器；收到STATE_DISCONNECTED状态后根据业务需要决定是否重新连接。

## 示例代码

以ble.GattClientDevice的connect和disconnect接口为例，示例代码如下：

```ts
import { ble, constant } from '@kit.ConnectivityKit';
const DEVICE_ID: string = 'XX:XX:XX:XX:XX:XX'; // 远端设备地址，实际使用时需替换为扫描获取的BLE设备地址，否则创建GATT客户端实例会失败
const CONNECT_TIMEOUT_MS: number = 10000; // 应用层连接超时时间，可根据业务需要调整
let gattClient: ble.GattClientDevice = ble.createGattClientDevice(DEVICE_ID);
let connectTimer: number = -1;
let isConnected: boolean = false;

function clearConnectTimer(): void {
  if (connectTimer !== -1) {
    clearTimeout(connectTimer);
    connectTimer = -1;
  }
}

function connectDevice(): void {
  clearConnectTimer();
  try {
    gattClient.connect();
    console.info('Succeeded in starting connection.');
  } catch (err) {
    console.error(`Failed to connect to device. Code: ${err.code}, message: ${err.message}`);
    return;
  }
  connectTimer = setTimeout(() => {
    if (!isConnected) {
      console.info('Connection timed out, disconnect and reconnect.');
      try {
        // 超时仍未连接成功，先disconnect再connect，刷新周期性重试间隔
        gattClient.disconnect();
        connectDevice();
      } catch (err) {
        console.error(`Failed to refresh connection. Code: ${err.code}, message: ${err.message}`);
      }
    }
  }, CONNECT_TIMEOUT_MS);
}

function onConnectStateChanged(state: ble.BLEConnectionChangeState): void {
  if (state.state === constant.ProfileConnectionState.STATE_CONNECTED) {
    isConnected = true;
    clearConnectTimer();
    console.info('Succeeded in connecting to device.');
  } else if (state.state === constant.ProfileConnectionState.STATE_DISCONNECTED) {
    isConnected = false;
    console.info('Device disconnected.');
  }
}

try {
  gattClient.on('BLEConnectionStateChange', onConnectStateChanged);
  connectDevice();
} catch (err) {
  console.error(`Failed to connect to device. Code: ${err.code}, message: ${err.message}`);
}
```
