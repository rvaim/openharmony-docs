# @ohos.multimodalAwareness.behaviorAwareness (Behavior Awareness) (System API)
<!--Kit: Multimodal Awareness Kit-->
<!--Subsystem: MultimodalAwareness-->
<!--Owner: @krzngon-->
<!--Designer: @kevin_lau-->
<!--Tester: @chenwan188-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=c7a2e211e8f579814b3c52b47e6947b65ab1c9e1 translatedAt=2026-12-14T11:46:59.710Z pushedAt=2026-12-16T07:53:35.319Z nl=1 -->

This module provides the MSDP device status awareness capability, supporting user behavior data collection, sequence mode clustering, and awareness event determination.

**Since:** 26.1.0

> **NOTE**
>
> The APIs provided by this module are system APIs.

## Modules to Import

```ts
import { behaviorAwareness } from '@kit.MultimodalAwarenessKit';
```

## PerceptionDomain

Defines the awareness domain type. It is used to distinguish different awareness domains, and each domain has an independent payload structure.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| HABIT_AWARENESS | 'habitAwareness' | Habit awareness domain type capability. It is used to identify the user's daily usage habits, such as application usage habits and device operation habits.|

## PatternType

Defines the awareness pattern type.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| TIME_PATTERN | 'timePattern' | Time pattern: a combination of time and action.|
| LOCATION_PATTERN | 'locationPattern' | Location pattern: a combination of location and action.|
| EVENT_PATTERN | 'eventPattern' | Action sequence pattern: a combination of action and action.|

## EventType

Enumerates the event types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| DAILY_TIME | 'dailyTime' | Daily time point.|
| WEEKLY_TIME | 'weeklyTime' | Weekly time point.|
| MONTHLY_TIME | 'monthlyTime' | Monthly time point.|
| WORKDAY_TIME | 'workdayTime' | Time point on a legal working day.|
| LOCATION | 'location' | Location information, including the location and the geofence enter/exit status.|
| APP_LAUNCH | 'appLaunch' | Open the application.|
| APP_EXIT | 'appExit' | Exit the application.|
| ALARM_DISMISS | 'alarmDismiss' | Close the alarm.|
| CHARGE_START | 'chargeStart' | Start charging.|
| CHARGE_END | 'chargeEnd' | End charging.|
| CHARGE_FULL | 'chargeFull' | Fully charged.|
| BATTERY_ABOVE | 'batteryAbove' | Battery level above the specified value.|
| BATTERY_BELOW | 'batteryBelow' | Battery level below the specified value.|
| BLUETOOTH_CONNECT | 'bluetoothConnect' | Connect Bluetooth.|
| BLUETOOTH_DISCONNECT | 'bluetoothDisconnect' | Disconnect Bluetooth.|
| PHONE_RING | 'phoneRing' | Incoming call on this device.|

## ActionType

Enumerates the operation types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| APP_CLOSE | 'appClose' | Close the application.|
| APP_OPEN | 'appOpen' | Open the application.|
| EYE_PROTECT_MODE | 'eyeProtectMode' | Eye comfort mode.|
| DARK_MODE | 'darkMode' | Dark mode.|
| PERSONAL_HOTSPOT | 'personalHotspot' | Personal hotspot.|
| MOBILE_DATA | 'mobileData' | Mobile data.|
| WIFI | 'wifi' | Wireless network.|
| AIRPLANE_MODE | 'airplaneMode' | Airplane mode.|
| BLUETOOTH | 'bluetooth' | Bluetooth.|
| NFC | 'nfc' | NFC.|
| ROTATION_LOCK | 'rotationLock' | Rotation lock.|
| POWER_SAVING | 'powerSaving' | Power saving mode.|
| SOUND_MODE | 'soundMode' | Sound mode.|
| SCREEN_BRIGHTNESS | 'screenBrightness' | Screen brightness.|
| VOLUME | 'volume' | Volume.|
| SHUTDOWN | 'shutdown' | Shut down.|
| REBOOT | 'reboot' | Reboot.|

## SoundMode

Enumerates the sound modes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| VIBRATE | 'vibrate' | Vibration mode.|
| SILENT | 'silent' | Silent mode.|
| RING | 'ring' | Ring mode.|

## BluetoothDeviceType

Enumerates the Bluetooth device types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| DEFAULT | 0 | Default/unclassified device.|
| CAR | 1 | In-vehicle device.|
| HEADSET | 2 | Headset.|
| HEARING | 3 | Hearing aid.|
| GLASSES | 4 | Glasses.|
| WATCH | 5 | Watch.|
| SPEAKER | 6 | Speaker.|
| OTHERS | 7 | Others.|

## FeedbackType

Enumerates the feedback types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| ACCEPT | 0 | Accept event.|
| IGNORE | 1 | Ignore event.|
| REJECT | 2 | Reject event.|
| EDIT | 3 | Edit event.|
| NOT_PUSHED | 4 | Not-pushed event.|

## RecurrenceType

Enumerates the recurrence types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| DAILY | 'daily' | Daily.|
| WEEKLY | 'weekly' | Weekly.|
| MONTHLY | 'monthly' | Monthly.|
| WORKDAY | 'workday' | Legal working day.|

## LocationType

Enumerates the location types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| HOME | 'home' | Home.|
| COMPANY | 'company' | Company.|
| CUSTOM | 'custom' | Custom.|

## LocationStatusType

Enumerates the location status types. It is used to distinguish entering or exiting a geofence.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| ENTER | 'enter' | Entering a geofence.|
| EXIT | 'exit' | Exiting a geofence.|

## Operation

Enumerates the operation targets.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| ON | 'on' | Turn on.|
| OFF | 'off' | Turn off.|
| TOGGLE | 'toggle' | Toggle.|

## AdjustmentDirection

Enumerates the adjustment directions.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Value | Description |
| ---- | ---- | ---- |
| UP | 'up' | Increase.|
| DOWN | 'down' | Decrease.|

## TimeAttributes

Defines the time type scenario attributes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| kind | 'time' | No | No | Discrimination field, fixed to 'time'. |
| timePoint | string | No | No | Time point (in HH:mm format, for example, "08:30"). |
| recurrence | [RecurrenceType](#recurrencetype) | No | No | Recurrence cycle. |
| dayOfWeek | number | No | Yes | Day of the week (applicable to weekly recurrence). Value range: [1,7]. The value should be an integer within [1,7]. Default value: empty. |
| dayOfMonth | number | No | Yes | Day of the month (applicable to monthly recurrence). Value range: [1,31]. The value should be an integer within [1,31]. Default value: empty. |

## Coordinates

Defines the latitude and longitude coordinates.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| latitude | number | No | No | Latitude. Unit: degree. Value range: [-90,90]. |
| longitude | number | No | No | Longitude. Unit: degree. Value range: [-180,180]. |

## LocationAttributes

Defines the location type scenario attributes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| kind | 'location' | No | No | Discrimination field, fixed to 'location'. |
| locationType | [LocationType](#locationtype) | No | Yes | Location type (predefined location, optional). Default value: empty. |
| locationName | string | No | Yes | Location name. Default value: empty. |
| coordinates | [Coordinates](#coordinates) | No | No | Latitude and longitude coordinates. Latitude value range: [-90,90]; longitude value range: [-180,180]. |

## SystemEventAttributes

Defines the system event type scenario attributes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| kind | 'systemEvent' | No | No | Discrimination field, fixed to 'systemEvent'. |
| packageName | string | No | Yes | Application bundle name (application type event). Default value: empty. |
| appName | string | No | Yes | Application name. Default value: empty. |
| appId | string | No | Yes | Application ID (application type event). Default value: empty. |
| batteryThreshold | number | No | Yes | Battery threshold. Unit: %. The value should be an integer within [0,100]. Default value: empty. |
| level | number | No | Yes | Battery percentage. Unit: %. The value should be an integer within [0,100]. Default value: empty. |
| bluetoothDeviceType | [BluetoothDeviceType](#bluetoothdevicetype) | No | Yes | Bluetooth device type (Bluetooth type event). Default value: empty. |
| bluetoothDeviceName | string | No | Yes | Bluetooth device name. Default value: empty. |

## SystemActionAttributes

Defines the system control type scenario attributes.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| kind | 'systemAction' | No | No | Discrimination field, fixed to 'systemAction'. |
| operation | [Operation](#operation) | No | No | Operation target (on/off/toggle). |
| packageName | string | No | Yes | Application bundle name. Default value: empty. |
| appName | string | No | Yes | Application name. Default value: empty. |
| adjustment | [AdjustmentDirection](#adjustmentdirection) | No | Yes | Adjustment direction (used for incremental adjustment of brightness/volume). Default value: empty. |
| value | number | No | Yes | Absolute value indicating the fixed value of brightness or volume. Unit: %. The value should be an integer within [0,100]. Default value: empty. |
| soundMode | [SoundMode](#soundmode) | No | Yes | Sound mode. Default value: empty. |

## EventData

Defines the event data.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| eventId | string | No | No | Event identifier. |
| eventType | [EventType](#eventtype) | No | No | Event type. |
| name | string | No | No | Event name. |
| timestamp | number | No | No | Occurrence timestamp. Unit: ms. |
| params | Record\<string, string \| number \| boolean\> | No | Yes | Additional parameter. Default value: empty. |
| attributes | [TimeAttributes](#timeattributes) \| [LocationAttributes](#locationattributes) \| [SystemEventAttributes](#systemeventattributes) | No | Yes | Scenario attributes. Default value: empty. |

## ActionData

Defines the operation action data.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| actionId | string | No | No | Action ID. The value is the **perceptionEventId** of [PerceptionEvent](#perceptionevent) in the input parameter of the [onPerception](#behaviorawarenessonperception) callback, and this value should be passed in when calling [submitFeedback](#behaviorawarenesssubmitfeedback). The prefix is habitAwareness_. |
| actionType | [ActionType](#actiontype) | No | No | Action type. |
| name | string | No | No | Action name. |
| params | Record\<string, string \| number \| boolean\> | No | Yes | Additional parameter. Default value: empty. |
| attributes | [SystemActionAttributes](#systemactionattributes) | No | Yes | Scenario attributes. Default value: empty. |

## BehaviorAwarenessPayload

Defines the behavior awareness payload and the specific data of the **HABIT_AWARENESS** domain.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| patternType | [PatternType](#patterntype) | No | No | Awareness pattern type. |
| triggerEvent | [EventData](#eventdata)[] | No | No | Trigger event. |
| action | [ActionData](#actiondata)[] | No | No | Associated action. |

## PerceptionEvent

Defines the awareness event data. The event generated after MSDP fusion awareness clustering is pushed to the service side.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| perceptionEventId | string | No | No | Unique identifier of the awareness event. |
| domain | [PerceptionDomain](#perceptiondomain) | No | No | Awareness domain type. |
| confidence | number | No | No | Confidence. **0** indicates no confidence, and **100** indicates full confidence. Unit: %. The value should be an integer within [0,100]. |
| generateTime | number | No | No | Generation timestamp. Unit: ms. |
| payload | [BehaviorAwarenessPayload](#behaviorawarenesspayload) | No | No | Domain-specific data. |

## SubscribeInfo

Defines the subscription options, that is, the filter conditions of the subscription.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| domain | [PerceptionDomain](#perceptiondomain) | No | No | Awareness domain type (mandatory). |
| patternTypes | [PatternType](#patterntype)[] | No | Yes | Subtype filter (optional; if not filled, all modes under the domain are subscribed). Default value: empty. |

## FeedbackData

Defines the feedback data.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| perceptionEventId | string | No | No | Awareness event ID. |
| feedbackType | [FeedbackType](#feedbacktype) | No | No | Feedback type. |
| feedbackTime | number | No | No | Feedback timestamp. Unit: ms. |

## behaviorAwareness.onPerception

onPerception(info: SubscribeInfo, callback: Callback\<PerceptionEvent\<BehaviorAwarenessPayload\>\>): Promise\<void\>

Initiates a subscription. The service side registers the subscription relationship with MSDP and registers the awareness event callback at the same time.

When the user performs an operation, MSDP filters matching items from the awareness event table and pushes them in real time through the callback. When the same subscription target is subscribed repeatedly, the callback passed in later overwrites the previous callback.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | ---- | ---- |
| info | [SubscribeInfo](#subscribeinfo) | Yes | Subscription option. |
| callback | Callback\<[PerceptionEvent](#perceptionevent)\<[BehaviorAwarenessPayload](#behaviorawarenesspayload)\>\> | Yes | Callback used to return the awareness event. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<void\> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Device Status Awareness Error Codes](errorcode-deviceStatus.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| ---- | ---- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |
| 32500001 | Service exception. |

**Example**

```ts
import { behaviorAwareness } from '@kit.MultimodalAwarenessKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
const TAG = 'BehaviorAwareness';

const subscribeInfo: behaviorAwareness.SubscribeInfo = {
  domain: behaviorAwareness.PerceptionDomain.HABIT_AWARENESS
};

const callback = (event: behaviorAwareness.PerceptionEvent<behaviorAwareness.BehaviorAwarenessPayload>) => {
  hilog.info(DOMAIN, TAG, 'Receive perception event, id: %{public}s', event.perceptionEventId);
};

try {
  behaviorAwareness.onPerception(subscribeInfo, callback)
    .then(() => {
      hilog.info(DOMAIN, TAG, 'Subscribe perception succeed');
    })
    .catch((err: BusinessError) => {
      hilog.error(DOMAIN, TAG, 'Subscribe perception failed, error code: %{public}d, message: %{public}s', err.code, err.message);
    });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(DOMAIN, TAG, 'Subscribe perception failed, error code: %{public}d, message: %{public}s', e.code, e.message);
}
```

## behaviorAwareness.offPerception

offPerception(callback?: Callback\<PerceptionEvent\<BehaviorAwarenessPayload\>\>): Promise\<void\>

Cancels the subscription. The service side deregisters the subscription relationship with MSDP.

If a callback is passed in, only the subscription matching the callback is canceled; if no callback is passed in, all subscriptions under the current bundle name are canceled.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | ---- | ---- |
| callback | Callback\<[PerceptionEvent](#perceptionevent)\<[BehaviorAwarenessPayload](#behaviorawarenesspayload)\>\> | No | Callback used to return the awareness event. Used to clear the awareness events of all subscriptions. Default value: empty. If not passed in, all subscriptions under the current bundle name are canceled. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<void\> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Device Status Awareness Error Codes](errorcode-deviceStatus.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| ---- | ---- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |
| 32500001 | Service exception. |
| 32500003 | Unsubscription failed. |

**Example**

```ts
import { behaviorAwareness } from '@kit.MultimodalAwarenessKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
const TAG = 'BehaviorAwareness';

const callback = (event: behaviorAwareness.PerceptionEvent<behaviorAwareness.BehaviorAwarenessPayload>) => {
  hilog.info(DOMAIN, TAG, 'Receive perception event');
};

const subscribeInfo: behaviorAwareness.SubscribeInfo = {
  domain: behaviorAwareness.PerceptionDomain.HABIT_AWARENESS
};

try {
  await behaviorAwareness.onPerception(subscribeInfo, callback);
  hilog.info(DOMAIN, TAG, 'Subscribe perception succeed');
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(DOMAIN, TAG, 'Subscribe perception failed, error code: %{public}d, message: %{public}s', e.code, e.message);
}

try {
  behaviorAwareness.offPerception(callback)
    .then(() => {
      hilog.info(DOMAIN, TAG, 'Unsubscribe perception succeed');
    })
    .catch((err: BusinessError) => {
      hilog.error(DOMAIN, TAG, 'Unsubscribe perception failed, error code: %{public}d, message: %{public}s', err.code, err.message);
    });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(DOMAIN, TAG, 'Unsubscribe perception failed, error code: %{public}d, message: %{public}s', e.code, e.message);
}
```

## behaviorAwareness.submitFeedback

submitFeedback(feedback: FeedbackData): Promise\<void\>

Submits user feedback. The service side passes the user's feedback on the awareness event to MSDP.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System API**: This is a system API.

**System capability:** SystemCapability.MultimodalAwareness.DeviceStatus

**Parameters**

| Name | Type | Mandatory | Description |
| ---- | ---- | ---- | ---- |
| feedback | [FeedbackData](#feedbackdata) | Yes | Feedback data. |

**Return value**

| Type | Description |
| ---- | ---- |
| Promise\<void\> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Device Status Awareness Error Codes](errorcode-deviceStatus.md) and [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message |
| ---- | ---- |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported. |
| 32500001 | Service exception. |

**Example**

```ts
import { behaviorAwareness } from '@kit.MultimodalAwarenessKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
const TAG = 'BehaviorAwareness';

const feedbackData: behaviorAwareness.FeedbackData = {
  perceptionEventId: 'habitAwareness_1',
  feedbackType: behaviorAwareness.FeedbackType.ACCEPT,
  feedbackTime: Date.now()
};

try {
  behaviorAwareness.submitFeedback(feedbackData)
    .then(() => {
      hilog.info(DOMAIN, TAG, 'Submit feedback succeed');
    })
    .catch((err: BusinessError) => {
      hilog.error(DOMAIN, TAG, 'Submit feedback failed, error code: %{public}d, message: %{public}s', err.code, err.message);
    });
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(DOMAIN, TAG, 'Submit feedback failed, error code: %{public}d, message: %{public}s', e.code, e.message);
}
```
