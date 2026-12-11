# Cross-Device Agent Wake-Up and Message Transmission (for System Applications Only)
<!--Kit: Distributed Service Kit-->
<!--Subsystem: Communication-->
<!--Owner: @michael4096-->
<!--Designer: @songzhengteng-->
<!--Tester: @Ytt-test-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=f9ad8a21f7a19de282aa885e14a364dad6dec9a5 translatedAt=2026-12-11T06:54:04.711Z nl=1 -->

## Overview

As distributed scenarios evolve, the demand for message communication between agents continues to grow. Based on Distributed SoftBus, OpenHarmony provides cross-device agent wake-up and message transmission capabilities. This module includes core capabilities such as device discovery, fast device wake-up, and message listening and sending, enabling apps to conduct efficient and reliable message exchange between agents on trusted devices under the same account.

### Implementation Principles

The complete process of cross-device agent wake-up and message transmission is illustrated in the following figure. Through this process, precise cross-device execution of user intents is achieved.

![conversation-process](figures/conversation-process.png)

By registering a conversation listener, an app can receive messages from other devices. By calling the conversation data sending API, the app can send messages to the target Ability on a specified device. The entire communication process relies on the device's network ID or UDID for addressing, ensuring that messages are accurately delivered to the target app on the target device.

### Constraints

- The `ohos.permission.DISTRIBUTED_DATASYNC` and `ohos.permission.sec.ACCESS_UDID` permissions must be configured.
- Cross-device message exchange is supported only for apps with the same `bundleName` on different devices.
- The target device must be a trusted device under the same account.
- Supports the system's native fast device wakeup capability. This requires Bluetooth and Wi-Fi to be turned on at close range and the devices to be connected to the same Wi-Fi LAN.
- This capability is supported since API version 26.0.1.

## Environment Preparation

### Environment Requirements

Ensure that the devices participating in communication are logged in with the same account.

### Environment Setup

1. Install [DevEco Studio](https://developer.huawei.com/consumer/en/download/deveco-studio) 26.0.0 or later on the development PC.
2. Update the full SDK to API version 26.0.1 or later. For details, see [OpenHarmony SDK Upgrade Assistant](../tools/openharmony-sdk-upgrade-assistant.md).
3. Connect the two debugging devices (device A and device B) to the development PC using USB cables.
4. Ensure that the two devices have network connections enabled and are logged in with the same account.

## Available APIs

The following table describes the commonly used APIs. For details, see [@ohos.distributedSoftBus.conversation](../reference/apis-distributedservice-kit/js-apis-conversation-sys.md).

| Name                                      | Description                                                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| getTrustedDevices()                        | Obtains the list of previously trusted devices (up to the latest 20 devices).                                                                               |
| postConversationData(deviceId, bundleName, abilityName, msg) | Sends conversation data to the specified Ability on the specified device.                                                                                     |
| registerConversationListener(bundleName, abilityName, dataCallback) | Registers a conversation listener to receive data from trusted devices.                                                                              |
| unregisterConversationListener(bundleName, abilityName) | Unregisters the conversation listener to stop receiving data.                                                                                  |

## Distributed SoftBus Conversation Development

- The receiving end calls [conversation.registerConversationListener()](../reference/apis-distributedservice-kit/js-apis-conversation-sys.md#conversationregisterconversationlistener) to register a conversation listener and listen for data from trusted devices.
- The sending end calls [conversation.getTrustedDevices()](../reference/apis-distributedservice-kit/js-apis-conversation-sys.md#conversationgettrusteddevices) to obtain the list of trusted devices, selects a target device, and then calls [conversation.postConversationData()](../reference/apis-distributedservice-kit/js-apis-conversation-sys.md#conversationpostconversationdata) to send conversation data.
- When data reception is no longer needed, call [conversation.unregisterConversationListener()](../reference/apis-distributedservice-kit/js-apis-conversation-sys.md#conversationunregisterconversationlistener) to unregister the conversation listener.

### Receiver Development

1. Import the required module.

   ``` TypeScript
   import { conversation } from '@kit.DistributedServiceKit'
   ```

2. Configure the distributed data sync permission and UDID access permission in the **module.json5** configuration file.

   ```json
   {
     "module" : {
       "requestPermissions":[
         {
           "name" : "ohos.permission.DISTRIBUTED_DATASYNC",
           "reason": "$string:distributed_permission",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           }
         },
         {
           "name" : "ohos.permission.sec.ACCESS_UDID",
           "reason": "$string:access_udid_permission",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           }
         }
       ]
     }
   }
   ```

3. Define the conversation listener callback function.

   ``` TypeScript
   // Define the message callback.
    let messageCallback: conversation.DataCallback = (deviceId: string, msg: ArrayBuffer): void => {
      let bufferView = new Uint8Array(msg);
      let messageStr = '';
      for (let i = 0; i < bufferView.length; i++) {
        messageStr += String.fromCharCode(bufferView[i]);
      }
    }
   ```

4. Register the conversation listener to receive data from trusted devices.

   ``` TypeScript
   // Register the listener.
    registerListener(): void {
      try {
        conversation.registerConversationListener(bundleName, abilityName, messageCallback);
      } catch (err) {
        let error = err as BusinessError;
      }
    }
   ```

5. Unregister the conversation listener.

   ``` TypeScript
   // Unregister the listener.
    unregisterListener(): void {
      try {
        conversation.unregisterConversationListener(bundleName, abilityName);
      } catch (err) {
        let error = err as BusinessError;
      }
    }
   ```

### Sender Development

1. Import the required module.

   ``` TypeScript
   import { conversation } from '@kit.DistributedServiceKit'
   ```

2. Configure the distributed data synchronization permission and UDID access permission in the **module.json5** configuration file.

   ```json
   {
     "module" : {
       "requestPermissions":[
         {
           "name" : "ohos.permission.DISTRIBUTED_DATASYNC",
           "reason": "$string:distributed_permission",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           }
         },
         {
           "name" : "ohos.permission.sec.ACCESS_UDID",
           "reason": "$string:access_udid_permission",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           }
         }
       ]
     }
   }
   ```

3. Obtain the trusted device list and select the target device.

   ``` TypeScript
    // Obtain trusted devices.
    getTrustedDevices(): void {
      try {
        let devices = conversation.getTrustedDevices() as conversation.DeviceNodeInfo[];
        // Select a target from the trusted device list. Use its networkId or UDID as the deviceId when sending data.
      } catch (err) {
        let error = err as BusinessError;
      }
    }
   ```

4. Send conversation data to the specified device.

   ``` TypeScript
    // Send a message.
    sendMessage(): void {
      try {
        let arrayBuffer = new ArrayBuffer(messageToSend.length);
        let bufferView = new Uint8Array(arrayBuffer);
        for (let i = 0; i < messageToSend.length; i++) {
          bufferView[i] = messageToSend.charCodeAt(i);
        }

        conversation.postConversationData(deviceId, bundleName, abilityName, arrayBuffer);
      } catch (err) {
        let error = err as BusinessError;
      }
    }
   ```

<!--no_check-->
