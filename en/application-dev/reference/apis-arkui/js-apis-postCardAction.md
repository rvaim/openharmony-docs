# postCardAction
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->
<!-- md-trans-meta sourceCommit=34cdd1f194ea27e0cdfa13e635b6a6fe5df68220 translatedAt=2026-12-04T11:27:57.874Z pushedAt=2026-12-07T07:11:29.342Z nl=1 -->

This module is used for interaction between a widget and its provider application. It currently supports events of the router, message, <!--Del-->insightIntent, <!--DelEnd-->and call types, and can be called only in a widget. <!--Del-->Among them, events of the insightIntent type are supported only by system applications with the intent execution permission ([ohos.permission.EXECUTE_INSIGHT_INTENT](../../security/AccessToken/permissions-for-system-apps.md#ohospermissionexecute_insight_intent)), and are used to perform intent redirection through the intent framework. <!--DelEnd-->

> **NOTE** 
>
> This API is supported since API version 9.

## postCardAction

postCardAction(component: Object, action: Object): void

Performs internal interactions within a function and processes operations related to the **component** and **action** objects. This API does not return any value.

**Widget capability**: This API can be used in ArkTS widgets since API version 9.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**


| **Name**| **Type**| **Mandatory**| **Description**|
| -------- | -------- | -------- | -------- |
| component | Object | Yes| Instance of the current custom component. Generally, **this** is passed in.|
| action | Object | Yes| Action description. For details, see the following table.|


**Description of the action parameter**


| **Name** | **Type** | **Mandatory** | **Description** |
| -------- | -------- | -------- | -------- |
| action | string | Yes | Action type. The following predefined types are supported:<br/>-&nbsp;**router**: redirection to the specified UIAbility of the provider application. This type of action can be triggered only in a click event.<br/>-&nbsp;**message**: custom message. If this type of action is triggered, the [onFormEvent()](../apis-form-kit/js-apis-app-form-formExtensionAbility.md#formextensionabilityonformevent) lifecycle callback of the provider's **FormExtensionAbility** is called.<br/>-&nbsp;**call**: launch of the provider application in the background. If this type of action is triggered, the specified [UIAbility](../../application-models/uiability-launch-type.md) (whose **launchType** is set to **singleton**) of the provider application is launched, but not displayed in the foreground. This action type requires that the provider application have the background running permission ([ohos.permission.KEEP_BACKGROUND_RUNNING](../../security/AccessToken/permissions-for-all.md#ohospermissionkeep_background_running)).<!--Del--><br/>-&nbsp;**insightIntent**: intent execution for redirection to the provider application through the [intent framework](../apis-ability-kit/js-apis-app-ability-insightIntent.md). This type of action can be triggered only in a click event, and is supported only by system applications that have the intent execution permission ([ohos.permission.EXECUTE_INSIGHT_INTENT](../../security/AccessToken/permissions-for-system-apps.md#ohospermissionexecute_insight_intent)).<br/>**Since:** 26.0.1<!--DelEnd--> |
| bundleName | string | No | Name of the target bundle when **action** is set to **router** or **call**.<!--Del--> When action is set to **insightIntent**, name of the target bundle for the intent redirection can be specified. By default, the bundle name of the widget provider application is used.<!--DelEnd--> |
| moduleName | string | No | Name of the target module when **action** is set to **router** or **call**.<!--Del--> When **action** is set to **insightIntent**, the name of the target module for the intent redirection can be specified. By default, the module name of the widget provider application is used.<!--DelEnd--> |
| abilityName | string | No | Name of the target UIAbility when **action** is set to **router** or **call**.<!--Del--> When action is set to **insightIntent**, the name of the target UIAbility for the intent redirection can be specified. By default, the name corresponding to the entry UIAbility in the [module.json5 configuration file](../../quick-start/module-configuration-file.md) of the provider application is used.<!--DelEnd--> |
| uri<sup>11+</sup> | string   | No   | URI of the target UIAbility when **action** is set to **router**. If both **uri** and **abilityName** are set, **abilityName** takes precedence.<!--Del--> When **enableRouteSecondPage** is set to **true**, **uri** can take effect together with **abilityName** to redirect to the second-level page of the provider application. This is supported only by system applications.<!--DelEnd--> |<!--Del-->
| enableRouteSecondPage | boolean | No | Whether **uri** and **abilityName** can take effect together when action is set to **router**, which is used to redirect to the second-level page of the provider application. The default value is **false**. This is supported only by system applications.<br/>**Since:** 26.0.1 |
| intentName | string | No | Name of the intent to execute when **action** is set to **insightIntent**. If this parameter is not specified, the corresponding intent name cannot be found. This is supported only by system applications that have the intent execution permission ([ohos.permission.EXECUTE_INSIGHT_INTENT](../../security/AccessToken/permissions-for-system-apps.md#ohospermissionexecute_insight_intent)).<br/>**Since:** 26.0.1 |<!--DelEnd-->
| params | Object | No | Additional parameters carried by the current action, in the form of key-value pairs in JSON format.<!--Del--> When **action** is set to **insightIntent**, the parameters **'intentParams'** and **'executeMode'** can be filled in **"params"**. For details, see the description below.<!--DelEnd--> |

>**NOTE**
>
>When **"action"** is **"call"**, a string value of **'method'** must be passed to **"params"** to trigger the corresponding method in the **UIAbility**.
><!--Del-->
>When **"action"** is **"insightIntent"**, **"intentName"** must be of the string type and is used to specify the intent name to be executed. **"params"** can contain the parameters **'intentParams'** and **'executeMode'**: **'intentParams'** is of the object type and carries the service parameters required for intent execution. Its parameter values support only the string, number, and boolean types. **'executeMode'** is of the number type and specifies the intent execution mode. For details, see [ExecuteMode](../apis-ability-kit/js-apis-app-ability-insightIntent.md#executemode). By default, the value is **0**, and currently only **0** (**UI_ABILITY_FOREGROUND**), that is, foreground launch, is supported. The intent execution scenario does not support the implicit URI type. The redirection target can be explicitly specified only through **bundleName**, **moduleName**, and **abilityName**. When the insightIntent type is used, the provider application must apply for the [ohos.permission.EXECUTE_INSIGHT_INTENT](../../security/AccessToken/permissions-for-system-apps.md#ohospermissionexecute_insight_intent) permission.
><!--DelEnd-->

**Example** 

<!--code_no_check-->

```ts
Button('Redirect')
  .width('40%')
  .height('20%')
  .onClick(() => {
    postCardAction(this, {
      action: 'router',
      bundleName: 'com.example.myapplication',
      abilityName: 'EntryAbility',
      params: {
        message: 'testForRouter' // Customize the message to send.
      }
    });
  })

Button('Start in Background')
  .width('40%')
  .height('20%')
  .onClick(() => {
    postCardAction(this, {
      action: 'call',
      bundleName: 'com.example.myapplication',
      abilityName: 'EntryAbility',
      params: {
        method: 'fun', // Set the name of the method to call. It is mandatory.
        message: 'testForCall' // Customize the message to send.
      }
    });
  })

Button('Redirect URI')
  .width('40%')
  .height('20%')
  .onClick(() => {
    postCardAction(this, {
      action: 'router',
      uri: 'example://uri.ohos.com/link_page',
      params: {
        message: 'router msg for dynamic uri deeplink' // Customize the message to send.
      }
    });
  })

```
<!--Del-->
<!--code_no_check-->
```ts
Button('Intent Redirection')
  .width('40%')
  .height('20%')
  .onClick(() => {
    postCardAction(this, {
      action: 'insightIntent',
      intentName: 'PlayMusic', // Intent name
      params: {
        intentParams: {
          musicId: '12345' // Service parameters for intent execution
        },
        executeMode: 0 // Intent execution mode. The value refers to ExecuteMode and is 0 by default.
      }
    });
  })

Button('Redirect to Second-Level Page')
  .width('40%')
  .height('20%')
  .onClick(() => {
    postCardAction(this, {
      action: 'router',
      abilityName: 'EntryAbility',
      uri: 'example://uri.ohos.com/link_page',
      enableRouteSecondPage: true, // When the value is true, both uri and abilityName take effect, redirecting to the second-level page of the provider application.
      params: {
        message: 'testForRouteSecondPage' // Custom message to send
      }
    });
  })
```
<!--DelEnd-->

The following is an example of **uris** configuration in the [module.json5](../../quick-start/module-configuration-file.md#skills) file of the target application:

```json
"abilities": [
  {
    "skills": [
      {
        "uris": [
          {
            "scheme": "example",
            "host": "uri.ohos.com",
            "path": "link_page"
          }
        ]
      }
    ]
  }
]
```
