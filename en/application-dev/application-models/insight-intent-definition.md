---
kits: ["Ability Kit"]
description: "Describes the selection criteria for the two definition methods, integrating standard intents and creating custom intents, as well as elements such as intent name, version, parameters, and result types."
keywords: [intent development, standard intent, custom intent, intent parameter, result type, Json Schema]
doctype: guide
status: active
---
# Intent Development Overview

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @linjunjie6-->
<!--Designer: @li-weifeng2024-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=38e33dd242ec56ce47875ecd0127fa2c1d4eee7c translatedAt=2026-12-09T08:00:47.185Z pushedAt=2026-12-10T11:06:22.333Z nl=1 -->

There are two methods to define intents.

| Method| Description| Usage Scenario|
| --- | --- | --- |
| [Accessing Standard Intents](#accessing-standard-intents)| System-provided, predefined invocation specifications with unified definitions for intent parameter and execution result formats. The system matches intents based on the **schema** and **intentVersion** fields in the decorator, referencing a JSON Schema file stored in the SDK.| Use for common functions already defined in standard intents, such as playing music or navigation.|
| [Creating Custom Intents](#creating-custom-intents)| Developer-defined invocation specifications for scenarios not covered by standard intents.| Necessary when your application's feature is not included in the standard intents.|

## Accessing Standard Intents
If your application's feature aligns with predefined standard intents (for example, playing music or navigation), you can directly use the standard intents to avoid redundant definitions.

For the current standard intent specifications, see [Appendix: Standard Intent Access Specifications](insight-intent-access-specifications.md).

Each intent contains the following elements:
- Intent name: unique identifier of an intent.
- Intent version: for compatibility control.
- Parameter type definition: unified parameter format.
- Result type definition: unified execution result format.

## Creating Custom Intents
Starting from API version 20, custom intents can be created. If standard intents do not cover the application's features, developers can create custom intents. The system entry parses the developer-defined intent descriptions and parameter specifications. When the intent matches user semantics, intent execution is triggered. Custom intent attributes are defined via [IntentDecoratorInfo](../reference/apis-ability-kit/js-apis-app-ability-InsightIntentDecorator.md#intentdecoratorinfo) and its child classes, and must include the following elements:
- LLM description: a precise, comprehensive natural language description of the intent's function for semantic parsing. It should cover capabilities, definitions, and constraints.
- Parameter type definition: custom parameter format following the JSON Schema specification, including parameter descriptions, types, and whether they are mandatory or optional.
- Result type definition: custom execution result format following the JSON Schema specification, specifying the result type.

For example, for an application with weather query capabilities, the model description could be: "Query real-time weather conditions of a geographical location by inputting longitude and latitude coordinates."
