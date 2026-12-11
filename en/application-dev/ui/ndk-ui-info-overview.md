# UI Information Collection and Interaction Injection Overview

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=f53010ff35ec177189640db7116a80e11b9b056e translatedAt=2026-12-10T02:09:19.154Z pushedAt=2026-12-10T02:50:28.268Z nl=1 -->

## Overview

UI information collection and interaction injection is an information collection and interaction control capability that ArkUI NDK provides for UI instances. Starting from API version 26.1.0, an application can collect control tree information of its own UI instances through ArkUI NDK interfaces and submit control commands to target nodes. For example, collect the control tree first and locate the target input box from it, then construct and submit a text-setting command, and finally confirm the execution result in the completion callback.

UI information collection and interaction injection provides the following scenario development guides. It is recommended that you first understand the data format and then select the corresponding guide based on the task.

- **[UI Information Data Format Description](ndk-ui-info-data-structure.md)**: Introduces the creation, reading, and destruction methods of JSONWrapper, as well as how business JSON is organized. It applies to scenarios where control commands are constructed or collection results are parsed.
- **[Collecting Control Tree Information](ndk-ui-info-collect-tree.md)**: Describes the process of control tree collection, from tree type selection and attribute configuration to synchronous/asynchronous result parsing. It applies to scenarios where nodes are located, or interaction, accessibility, and advanced attribute information is obtained.
- **[Collecting Image Information](ndk-ui-info-collect-image.md)**: Provides development guidance on collecting the image of a target node by node ID and obtaining a PixelMap. It applies to scenarios where the image content of a node is obtained.
- **[Collecting Text Information](ndk-ui-info-collect-text.md)**: Introduces how the UI thread synchronously collects the text of the current page and outputs it in JSON format. It applies to scenarios where page text information is obtained.
- **[Injecting Control Commands](ndk-ui-command-injection.md)**: Describes the complete process of control commands, from construction and submission to callback and verification. Commands support text setting, insertion, deletion, selection, and copying, as well as [Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md) and [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) switching. It applies to scenarios where component content is modified or pages are switched through commands.
- **[UI Structured Data Mapping Appendix](ndk-ui-appendix.md)**: Summarizes control command parameters and control tree field parsing. It is used to verify components and parameters before submission, or to parse collection results.

## Highlights

- **Unified collection and injection architecture**: Provides standardized control tree information collection and control command injection capabilities for an application's own UI instances, achieving a complete closed loop from node positioning to interaction control.
- **On-demand configurable control tree collection**: Supports full-tree and visible-tree collection, allows on-demand configuration of the collection scope and fields such as interaction, accessibility, and advanced attributes, and accommodates both synchronous and asynchronous result parsing.
- **Rich node interaction control**: Supports submitting control commands such as text editing, text selection, content copying, and Swiper and Tabs switching to target components by node identifier, meeting diverse UI interaction control requirements.
- **Structured data encapsulation and mapping**: Provides a unified mechanism for creating, reading, and destroying business JSON based on JSONWrapper, and provides standardized command parameter and control tree field mapping, reducing the complexity of construction and parsing.

## Constraints

- The context must be obtained from the target UI instance of the current application and must not be manually constructed. For acquisition and reuse restrictions, see [Managing Context Lifecycle](ndk-ui-info-collect-tree.md#managing-the-context-lifecycle).
- After a page or window is destroyed, the original context becomes invalid and must not be used to initiate requests. To continue operations, obtain a new context from the current valid instance.
- Control tree collection and control command injection must be called on the UI thread of the target instance.
- Avoid frame-by-frame collection or retrying in a loop on the UI thread. Asynchronous operations do not reduce UI thread overhead. High-frequency calls occupy the UI thread and affect normal business, and repeated submissions before the previous request completes are not accepted. Initiate requests based on business needs, and decide the next operation only after the result is processed.
- An SDK of API version 26.1.0 or later is required at compile time, and the API version of the running device must be no earlier than 26.1.0.
