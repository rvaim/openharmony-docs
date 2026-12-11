# ArkUI NDK Stability Detection
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @wangyang2022-->
<!--Designer: @wangyang2022-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=d03e88d06e95a231072f96d7967c22b94570c27d translatedAt=2026-12-10T01:57:25.896Z pushedAt=2026-12-10T02:05:18.252Z nl=1 -->

## Description

Starting from API version 26.1.0, ArkUI NDK APIs provide stability detection capabilities to help locate issues such as child threads calling UI APIs, use-after-free (UAF) after node destruction, attribute and component type mismatch, and multi-thread races. This topic describes how to configure ArkUI NDK stability detection, the detection scenarios, and the constraints and limitations.

## Configuring ArkUI NDK Stability Detection

In the UI thread, before calling the ArkUI NDK API to be detected, you can call [OH_ArkUI_NativeModule_SetRuntimeCheckMode](../reference/apis-arkui/capi-native-interface-h.md#oh_arkui_nativemodule_setruntimecheckmode) to set the handling mode for a specified detection type. The detection type distinguishes the misuse scenarios to be checked, and the detection mode determines whether detection is enabled and how misuse is handled after it is found. For details about the specific values, see [OH_ArkUI_NativeModule_RuntimeCheckType](../reference/apis-arkui/capi-native-interface-h.md#oh_arkui_nativemodule_runtimechecktype) and [OH_ArkUI_NativeModule_RuntimeCheckMode](../reference/apis-arkui/capi-native-interface-h.md#oh_arkui_nativemodule_runtimecheckmode).

The supported detection types are as follows:

| Detection Type | Enumeration Value | Detection Content |
| --- | --- | --- |
| [UI Thread Detection](#ui-thread-detection) | OH_ARKUI_NATIVEMODULE_CHECK_TYPE_UI_THREAD | Detects whether ArkUI NDK APIs that must be called in the UI thread are called by a non-UI thread. |
| [Node Destruction Detection](#node-destruction-detection) | OH_ARKUI_NATIVEMODULE_CHECK_TYPE_NODE_DISPOSED | Detects whether the node handle passed to an ArkUI NDK API points to a destroyed node. |
| [Attribute Matching Detection](#attribute-matching-detection) | OH_ARKUI_NATIVEMODULE_CHECK_TYPE_ATTRIBUTE_MATCH | Detects whether the attribute passed to [setAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#setattribute), [getAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#getattribute), and [resetAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#resetattribute) matches the actual component type of the node. |
| [Multi-thread Race Detection](#multi-thread-race-detection) | OH_ARKUI_NATIVEMODULE_CHECK_TYPE_MULTI_THREAD | Detects whether other threads are operating on the same detached component tree when a multi-thread ArkUI NDK API is called. |

All detection types support the following detection modes:

| Detection Mode | Enumeration Value | Behavior Description |
| --- | --- | --- |
| OH_ARKUI_NATIVEMODULE_CHECK_MODE_DISABLED | 0 | Disables detection of the specified type. |
| OH_ARKUI_NATIVEMODULE_CHECK_MODE_LOG | 1 | When misuse is detected, outputs a diagnostic log and call stack, and then continues executing the ArkUI NDK API call. |
| OH_ARKUI_NATIVEMODULE_CHECK_MODE_CRASH | 2 | When misuse is detected, outputs a diagnostic log and call stack, and immediately terminates the application. |

## Detection Scenarios

ArkUI NDK stability detection outputs diagnostic information through HiLog. You can search for "ArkUI runtime check" in the HiLog window of DevEco Studio. The log contains checkName (detection type), apiName (API name that triggers the detection), and reason (error cause). In the following log format, the Chinese descriptions after the colons represent the actual values at runtime:

```text
ArkUI runtime check hit. checkName: detection type, apiName: API name, reason: error cause
```

For UI thread detection, node destruction detection, and attribute matching detection, the CRASH mode also outputs the following termination information:

```text
ArkUI runtime check abort. checkName: detection type, apiName: API name, reason: error cause
```

If a crash of these three detection types is triggered by the default CRASH mode in debug builds that is not explicitly configured, the following prompt is appended to the end of the diagnosis, explaining the source of the default crash and the configuration entry. When the CRASH mode is explicitly set, this prompt is not appended.

```text
This crash is enabled by default in debug builds. To disable it, call OH_ArkUI_NativeModule_SetRuntimeCheckMode. For guidance on fixing this issue, visit the official developer website.
```

During troubleshooting, first determine the detection type based on checkName, and then locate the specific call by combining apiName, reason, and the call stack. The following describes the error meanings and handling methods of the four detection types.

### UI Thread Detection

When checkName in the log is UI_THREAD, it indicates that the current ArkUI NDK API call does not meet the UI thread requirement.

The reason field outputs the following information:

```text
C API must be called on the UI thread
```

Based on apiName and the native call stack in the log, locate the API call in the child thread and schedule the call to the owning UI thread for execution. When UIs need to be built in parallel, see [NDK Multi-thread Component Creation](ndk-build-on-multi-thread.md), use the multi-thread ArkUI NDK APIs, and comply with their usage constraints.

### Node Destruction Detection

When checkName in the log is NODE_DISPOSED, it indicates that the passed-in node is identified as destroyed. The reason field outputs one of the following pieces of information based on the role of the node in the current operation:

```text
Node has been disposed
Parent node has been disposed
Child node has been disposed
Sibling node has been disposed
```

The above information indicates that the passed-in node, parent node, child node, or the sibling node used as the insertion reference is identified as destroyed.

Based on apiName, the call stack, and the node role in reason, check the lifecycle of the corresponding node and locate the call path that uses a stale handle or repeatedly destroys the node after node destruction.

After calling [disposeNode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#disposenode), clear the handle held by the service side, clean up alias references in the cache, and cancel or prevent asynchronous callbacks from continuing to use the stale handle. Setting only a local variable to null does not invalidate other copies.

### Attribute Matching Detection

When checkName in the log is ATTRIBUTE_MATCH, it indicates that the passed-in attribute does not match the actual component type of the node. This detection covers [setAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#setattribute), [getAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#getattribute), and [resetAttribute](../reference/apis-arkui/capi-arkui-nativemodule-arkui-nativenodeapi-1.md#resetattribute).

When an attribute mismatch is detected, the reason field outputs the following information. nodeType and attribute represent the decimal enum values of the actual node type and the attribute type, respectively:

```text
Attribute does not match node type. nodeType: node type enum value, attribute: attribute type enum value
```

For example, setting NODE_TEXT_CONTENT, which is exclusive to Text, on an Image node triggers the attribute matching diagnosis.

Based on nodeType and attribute in the log, refer to [ArkUI_NodeType](../reference/apis-arkui/capi-native-node-h.md#arkui_nodetype) and [ArkUI_NodeAttributeType](../reference/apis-arkui/capi-native-node-h.md#arkui_nodeattributetype) to confirm the component to which the attribute applies, and use a matching node or attribute instead.

### Multi-thread Race Detection

When checkName in the log is MULTI_THREAD, it indicates that when a multi-thread ArkUI NDK API is called, other threads have not completed their operations on the same detached component tree. For details about how to use multi-thread ArkUI NDK APIs and their constraints, see [NDK Multi-thread Component Creation](ndk-build-on-multi-thread.md).

The reason in the diagnostic log is "Same component tree is already operated by another thread". The log also contains nodeId (the ID of the node that triggers the detection), stateId (the status flag of the conflicting operation), currentThreadId (the ID of the current calling thread), and ownerThreadId (the ID of the thread operating on the component tree). The format is as follows:

```text
ArkUI runtime check hit. checkName: MULTI_THREAD, apiName: API name, reason: Same component tree is already operated by another thread, nodeId: node ID, stateId: conflicting operation status flag, currentThreadId: current thread ID, ownerThreadId: thread ID operating on the component tree
```

The termination information format in CRASH mode is as follows:

```text
ArkUI runtime check abort. checkName: MULTI_THREAD, apiName: API name, stateId: conflicting operation status flag, currentThreadId: current thread ID, ownerThreadId: thread ID operating on the component tree
```

Based on apiName, nodeId, and the thread IDs, locate the conflicting call, arrange the operations on the same tree to be executed sequentially in the same thread, or synchronize them on the service side to ensure that the next call is executed only after the previous call completes.

Different nodes in the same detached component tree also cannot be operated by multiple threads simultaneously. When parallel construction is required, assign tasks to mutually independent component trees.

## Constraints

- UI thread detection only targets APIs that must be executed in the UI thread.
- Node destruction detection targets the passed-in [ArkUI_NodeHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-node8h.md) handle and is not equivalent to a general memory detection tool.
- Attribute matching detection is used to discover component type and attribute mismatches that may cause crashes, and does not replace the validation of attribute values, parameter counts, and API support.
- Multi-thread race detection only targets multi-thread ArkUI NDK API calls and does not replace thread synchronization on the service side.
