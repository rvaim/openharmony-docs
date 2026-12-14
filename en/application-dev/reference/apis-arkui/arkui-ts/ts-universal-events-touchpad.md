# Touchpad Raw Event
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=6c0164994a10a14b136207cb5de4395e12d7718e translatedAt=2026-12-11T07:03:11.402Z pushedAt=2026-12-11T08:51:57.211Z nl=1 -->

A touchpad raw event is triggered when the user touches the touchpad. It can be used to obtain information such as the percentage position of contact points on the touchpad, the contact point phase, and the touchpad device size. This event is independent of touch, mouse, axis, or system gesture events.It applies to scenarios where the raw contact point data of the touchpad needs to be handled directly and custom touchpad interaction needs to be implemented.

> **NOTE**
>
> - The APIs in this module can only be used in the Stage model.
>
> - Before using the APIs in this module, enable application-level touchpad raw event reporting through [UIContext.enableTouchPadEvent](../arkts-apis-uicontext-uicontext.md#enabletouchpadevent). Otherwise, touchpad raw events cannot be received.
>
> - Touchpad raw events are independent of touch, mouse, and axis events, and they are not converted into or affected by one another. For event handling of single-finger, two-finger, etc. operations on the touchpad, refer to [Handling Touchpad Input Events](../../../ui/arkts-interaction-development-guide-touchpad.md).
>
> - For event dispatch, refer to [Interaction Mechanism Overview](../../../ui/arkts-interaction-basic-principles.md#event-interaction-process).

**Since:** 26.1.0

## onTouchPadEvent

onTouchPadEvent(event: Callback\<TouchPadEvent> | undefined): T

Triggered when a raw touchpad event is reported.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type                              | Mandatory | Description                 |
| ------ | --------------------------------- | ---- | -------------------- |
| event  | Callback\<[TouchPadEvent](#touchpadevent)> \| undefined | Yes   | Callback function invoked when a touchpad raw event is triggered, used to receive and handle the [TouchPadEvent](#touchpadevent) object. Passing in **undefined** indicates unregistering the callback. |

**Return value**

| Type | Description |
| -------- | -------- |
| T | Current component. |

**Example**

This example demonstrates the complete usage of enabling touchpad raw event reporting, registering **onTouchPadEvent** to receive event parameters, and intercepting the hit test through **onTouchPadEventIntercept**.

```ts
import { UIContext } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  @State info: string = 'Operation tips \n' +
    '1. Use the touchpad to move the cursor to the pink area \n' +
    '2. Perform touchpad operations in the pink area (swipe, click, two-finger, etc.)\n' +
    '3. The changedContact information is displayed below in real time';
  @State mode: HitTestMode = HitTestMode.Default

  build() {
    Column() {
      Stack() {
        Stack()
          .width(200)
          .height(200)
          .backgroundColor(Color.Pink)
          .onTouchPadEvent((event: TouchPadEvent) => {
            console.info(`Child trigger onTouchPadEvent`)
          })
      }
      .width(200)
      .height(200)
      .backgroundColor(Color.Pink)
      .margin(5)
      .onTouchPadEventIntercept((event: TouchPadEvent) => {
        return this.mode
      })
      .onTouchPadEvent((event: TouchPadEvent) => {
        this.info = `id: ${event.changedContact.id}\n` +
          `phase: ${event.changedContact.phase}\n` +
          `positionX: ${event.changedContact.positionX}\n` +
          `positionY: ${event.changedContact.positionY}`;
      })

      Row() {
        Button('Enable TouchPad Event')
          .margin(5)
          .onClick(() => {
            UIContext.enableTouchPadEvent(true);
          })

        Button(this.mode === HitTestMode.Block ? 'Intercept: ON (Block)' : 'Intercept: OFF (Default)')
          .margin(5)
          .onClick(() => {
            this.mode = this.mode === HitTestMode.Block ? HitTestMode.Default : HitTestMode.Block
          })
      }

      Text(this.info)
        .width(320)
        .padding(10)
        .border({ width: 1, color: Color.Gray, radius: 4 })
    }
    .width('100%')
    .height('100%')
  }
}
```

![onTouchPadEvent](figures/onTouchPadEvent.jpg)

## onTouchPadEventIntercept

onTouchPadEventIntercept(callback: Callback\<TouchPadEvent, HitTestMode> | undefined): T

Binds the interception callback for the hit test of touchpad events. The returned [HitTestMode](ts-appendix-enums.md#hittestmode9) determines the hit test behavior of the component in the current touchpad event chain, and does not affect the touch, mouse, axis event or system gesture event chain.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type                              | Mandatory | Description                 |
| ------ | --------------------------------- | ---- | -------------------- |
| callback  | Callback\<[TouchPadEvent](#touchpadevent), [HitTestMode](ts-appendix-enums.md#hittestmode9)> \| undefined | Yes   | Custom event interception callback. This function is called back when a [hit test](../../../ui/arkts-interaction-basic-principles.md#hit-testing) is performed. The [HitTestMode](ts-appendix-enums.md#hittestmode9) of the component is set through the return value. Passing in undefined indicates unregistering the callback. |

**Return value**

| Type | Description |
| -------- | -------- |
| T | Current component. |

**Example** 

For the usage of onTouchPadEventIntercept, refer to the [onTouchPadEvent](#ontouchpadevent) example.

## TouchPadEvent

Describes the raw touchpad event. This event is independent of touch, mouse, axis event and system gesture event.

**Since:** 26.1.0

### Attributes

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name                | Type       | Read-Only | Optional   | Description                        |
| ------------------- | -----------|------|-------- | -------------------------- |
| timestamp           | number      | No | No | Event timestamp, which indicates the time interval from system startup to when the event occurs.<br>Unit: ns     |
| source              | [SourceType](ts-gesture-settings.md#sourcetype8)      | No | No | Input source of the event. The value is TOUCHPAD_TOUCH in the [SourceType](ts-gesture-settings.md#sourcetype8) enum.     |
| sourceTool          | [SourceTool](ts-gesture-settings.md#sourcetool9)      | No | No | Input tool of the event.     |
| deviceId            | number      | No | No | ID of the touchpad device that triggers the event.<br>Value range: [0, +∞)     |
| displayX            | number      | No | No | X coordinate of the cursor in the screen coordinate system of the current application.<br>Unit: vp     |
| displayY            | number      | No | No | Y coordinate of the cursor in the screen coordinate system of the current application.<br>Unit: vp     |
| windowX             | number      | No | No | X coordinate of the cursor in the window coordinate system of the current application.<br>Unit: vp     |
| windowY             | number      | No | No | Y coordinate of the cursor in the window coordinate system of the current application.<br>Unit: vp     |
| x                   | number      | No | No | X coordinate of the cursor in the coordinate system of the event response component.<br>Unit: vp     |
| y                   | number      | No | No | Y coordinate of the cursor in the coordinate system of the event response component.<br>Unit: vp     |
| globalDisplayX      | number      | No | No | X coordinate of the cursor in the [global coordinate system](../../../windowmanager/window-terminology.md#global-coordinate-system).<br>Unit: vp     |
| globalDisplayY      | number      | No | No | Y coordinate of the cursor in the [global coordinate system](../../../windowmanager/window-terminology.md#global-coordinate-system).<br>Unit: vp     |
| deviceWidth         | number      | No | No | Width of the touchpad.<br>Unit: mm     |
| deviceHeight        | number      | No | No | Height of the touchpad.<br>Unit: mm     |
| contacts            | [TouchPadEventContact](#touchpadeventcontact)[]      | No | No | All contact points reported by the current event. The number of contact points depends on the hardware capability, and no fixed upper limit is set by the external API. When using this attribute, verify that it is not empty.     |
| changedContact      | [TouchPadEventContact](#touchpadeventcontact)      | No | No | Information about the contact point that changes and triggers the event this time. When using this attribute, verify that it is not empty.     |
| target              | [EventTarget](ts-universal-events-click.md#eventtarget8)      | No | No | Element object that triggers the event.     |
| targetDisplayId     | number      | No | Yes | ID of the screen where the event occurs.<br>Default value: 0<br>Value range: [0, +∞)     |

### getModifierKeyState

getModifierKeyState(keys: Array\<string>): boolean

Obtains the function key press state. The Ctrl, Alt, and Shift function keys are supported. The value is case-sensitive, and 'Ctrl', 'Alt', and 'Shift' must be passed in.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type                              | Mandatory | Description                 |
| ------ | --------------------------------- | ---- | -------------------- |
| keys  | Array\<string> | Yes   | List of function key names. The value contains 'Ctrl', 'Alt', and 'Shift'. |

**Return value**

| Type              |Description       |
| ------- | --------------------------------- |
| boolean | Function key press state. Returns true if all specified function keys are pressed; returns false otherwise. |

### stopPropagation

stopPropagation(): void

Stops the propagation of the current touchpad event in the ArkUI node event chain. This operation does not affect touch, mouse, axis, or system gesture events.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

## TouchPadEventContact

Describes a single contact point in a raw touchpad event.

**Since:** 26.1.0

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name                | Type       | Read-Only | Optional   | Description                        |
| ------------------- | -----------|------|-------- | -------------------------- |
| id                  | number      | No | No | Unique identifier of the contact point. This identifier remains unchanged from when the contact point is pressed to when it is lifted or canceled.<br>The value is limited to an integer.     |
| phase               | [TouchPadEventPhase](ts-appendix-enums.md#touchpadeventphase)      | No | No | Contact point phase.     |
| positionX           | number      | No | No | Percentage position of the contact point on the X axis of the touchpad. 0 indicates the leftmost, and 1 indicates the rightmost.<br>Value range: [0, 1]     |
| positionY           | number      | No | No | Percentage position of the contact point on the Y axis of the touchpad. 0 indicates the topmost, and 1 indicates the bottommost.<br>Value range: [0, 1]     |
<!--no_check-->