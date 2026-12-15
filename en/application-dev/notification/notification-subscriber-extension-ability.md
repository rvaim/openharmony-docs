# Introduction to NotificationSubscriberExtensionAbility
<!--Kit: Notification Kit-->
<!--Subsystem: Notification-->
<!--Owner: @HuYueRong-->
<!--Designer: @wangsen1994-->
<!--Tester: @wanghong1997-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=7d7be7746c79d99fc9a1c736eb28101a77efb468 translatedAt=2026-12-10T08:26:18.981Z nl=2 -->

## Functionality Overview
The core purpose of this extension ability is to allow third-party apps to receive system notifications. In this extension ability, an app can implement data transmission with a wearable. After the app sends a notification to the [distributed notification](notification-glossary.md#distributed-notification) service, the service forwards the notification to the [NotificationSubscriberExtensionAbility](../reference/apis-notification-kit/js-apis-notificationSubscriberExtensionAbility.md) implemented by the third-party app. If no new notification is published within a certain period of time, the currently running [NotificationSubscriberExtensionAbility](../reference/apis-notification-kit/js-apis-notificationSubscriberExtensionAbility.md) is automatically destroyed by the system.

## Prerequisites
- The user has paired the wearable with the phone using the wearable app.
- In the wearable app, the user has enabled the **Allow access to notifications on this device** and **Access notifications from** switches in the semi-modal dialog box launched by the [openSubscriptionSettingsWithResult](../reference/apis-notification-kit/js-apis-notificationExtensionSubscription.md#notificationextensionsubscriptionopensubscriptionsettingswithresult) API.
- For devices that support an [HFP](../connectivity/bluetooth/terminology.md#hfp) connection, keep the HFP connection active. Starting from API version 26.1.0, HFP is no longer required. You only need to keep the Bluetooth connection active.

## When to Use
<!--Del-->
- Ecosystem requirement: Support third-party wearables in receiving system notifications.
<!--DelEnd-->
- **Use scenario**: Synchronize system notifications to a wearable.
- Transmission modes: Bluetooth Low Energy (BLE) and classic Bluetooth.

## Constraints
1. This sample runs only on standard systems and supports phones and tablets.
2. This sample uses the stage model and requires an SDK with API version 22 or later.
3. This sample can only be compiled and run in DevEco Studio 6.0.2 or later.
4. The third-party wearable application should request the [ohos.permission.SUBSCRIBE_NOTIFICATION](../security/AccessToken/restricted-permissions.md#ohospermissionsubscribe_notification) permission (system_basic level).

## Working Principles
![notification_subscription_extension_ability](figures/notification_subscription_extension_ability.png)
