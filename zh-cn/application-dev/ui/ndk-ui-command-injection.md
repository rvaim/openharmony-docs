# 注入控件命令

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_UIEventInjectCompositeCommand()](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectcompositecommand)接口，向自身UI实例中的目标节点注入使用[OH_ArkUI_NativeModule_UIJsonWrapperCreate()](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)创建的控件命令，实现文本设置（[setText](ndk-ui-appendix.md#settext)）、插入（[addText](ndk-ui-appendix.md#addtext)）、删除（[deleteText](ndk-ui-appendix.md#deletetext)）、选择（[selectText](ndk-ui-appendix.md#selecttext)）、复制（[copy](ndk-ui-appendix.md#copy)）以及页面/页签切换（[swiperSwitch](ndk-ui-appendix.md#swiperswitch)、[tabsSwitch](ndk-ui-appendix.md#tabsswitch)）等常见交互能力。

本文提供注入控件命令的操作指导，支持注入的命令及对应规格请参考[控件命令参数与行为](ndk-ui-appendix.md#控件命令参数与行为)。

## 约束与限制

调用前应确认目标UI实例、接口调用线程和节点有效性，并按下列要求管理请求及回调。通用约束见[UI信息采集和交互注入概述](ndk-ui-info-overview.md#约束与限制)。

- 请在目标UI实例的UI线程调用注入接口。例如，从ArkTS页面事件（如[onClick()](../reference/apis-arkui/arkui-ts/ts-universal-events-click.md#onclick)）中发起调用，页面事件回调在UI线程执行，提交示例见[开发步骤](#开发步骤)；非UI线程调用会终止进程，该错误无法通过返回值确认或补救，只能通过调用来源保证。
- 请从当前页面的[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)映射获得[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)，不跨实例缓存。UI实例失效时应重新获取有效UI实例的ArkUI_ContextHandle后再提交。详细的获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。
- 同一进程内，前一条命令完成前请不要提交新请求。
- 请不要阻塞UI线程等待完成回调。

## 控件命令

### 字段解析

每次请求使用一个JSON对象描述一条命令：顶层为协议版本字段schemaVersion（当前取值为1）和命令对象cmd；cmd包含命令类型type和命令参数action_info，即使命令不需要额外参数，也需保留空的action_info对象。顶层字段的公共说明见[UI信息数据格式说明](ndk-ui-info-data-structure.md#jsonwrapper对象格式)。

以下以注入设置文本的控件命令setText为例：

```json
{
  "schemaVersion": 1,
  "cmd": {
    "type": "setText",
    "action_info": {
      "value": "示例文本"
    }
  }
}
```

无额外参数的命令同样保留空的action_info对象，例如复制命令copy：

```json
{
  "schemaVersion": 1,
  "cmd": {
    "type": "copy",
    "action_info": {}
  }
}
```

setText示例中各字段的含义：

| 字段                    | 类别     | 含义                                                              |
| ------------------------- | ---------- | ------------------------------------------------------------------- |
| schemaVersion           | 固定字段 | 协议版本，当前取值为1。                                             |
| cmd                     | 业务字段 | 命令对象，承载命令类型和参数。                                    |
| cmd.type              | 业务字段 | 命令类型字符串，取值为支持的命令名，本例为setText。               |
| cmd.action_info       | 业务字段 | 命令参数对象；即使命令不需要额外参数，也需保留空对象。            |
| cmd.action_info.value | 业务字段 | setText的必填参数：要设置的文本内容；空字符串表示将内容设置为空。 |

各命令业务参数的必填与可选定义见附录[控件命令参数与行为](ndk-ui-appendix.md#控件命令参数与行为)。根据目标组件和操作目的在附录中查阅支持的命令、必填与可选参数、边界行为；文本索引、越界处理和业务拦截规则因组件而异，构造action_info前应确认对应说明。

### 使用建议

在执行连续编辑、选择、复制或切换内容命令时，请开发者按照以下要求管理前置条件、请求顺序和资源。

- 整数参数必须是有符号32位范围内的JSON整数，不能传入字符串或小数；可选字段不使用时应省略，显式传入null会因类型校验不通过被拒绝，通用约定见[控件命令参数与行为](ndk-ui-appendix.md#控件命令参数与行为)。
- 文本位置按目标组件的索引语义处理，不是UTF-8字节偏移；例如[TextInput](../reference/apis-arkui/arkui-ts/ts-basic-components-textinput.md)、[TextArea](../reference/apis-arkui/arkui-ts/ts-basic-components-textarea.md)按UTF-16代码单元计数。
- 参数类型校验不等于组件范围校验。负数、超出文本长度或超出子项数量的参数，按各命令的组件规则处理。
- 提交前检查目标组件类型和当前状态。格式正确的命令发给不支持该命令的组件，也会在执行阶段失败，例如向[Text](../reference/apis-arkui/arkui-ts/ts-basic-components-text.md)提交setText。
- 使用当前内容长度和子项数量校验参数，不依赖不同组件的越界回退规则。尤其不要把[RichEditor](../reference/apis-arkui/arkui-ts/ts-basic-components-richeditor.md)的选区规则用于TextInput，也不要把[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)的索引规则用于[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)。
- 有前后依赖的命令应分步执行。例如执行setText后，需待内容更新生效，再按新文本长度计算索引并执行selectText。
- 只对明确被拒绝的请求，在修正条件后决定是否重试。请求已受理但尚未观察到界面变化时，不要直接重新提交addText、deleteText等命令，以免重复修改内容。

## 开发步骤

通用NDK接入、ArkTS与Native桥接及构建配置见[基于NDK构建UI概述](ndk-build-ui-overview.md)和[接入ArkTS页面](ndk-access-the-arkts-page.md)。本节说明如何定位目标节点，以及如何提交控件命令并处理返回结果。

上述流程的核心架构如下图所示，涉及应用ArkTS层、应用Native层与ArkUI框架三方协作。

![注入控件命令核心架构](figures/ndk-ui-command-injection-arch.png)

### 定位待注入控件命令的目标节点

控件命令通过整数节点ID寻址目标组件，整数节点ID来自最新采集结果，因此提交命令前需要先定位目标节点。示例工程中，页面为界面上选中的待操作组件统一设置组件字符串标识commandTarget；提交时先采集控件树并按该标识查找目标节点，读取整数节点ID，再使用同一个[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)提交命令。

示例页面为目标组件设置组件字符串标识commandTarget：

<!-- @[ui_command_target_id](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/CommandPage.ets) -->

```TypeScript
          TextInput({ text: this.inputText, placeholder: $r('app.string.command_input_placeholder') })
            .id('commandTarget')
            .onChange((value: string) => { this.inputText = value; })
```

parseTree解析并校验采集结果的协议版本，findNode从根节点出发按\$children遍历、按compid匹配目标节点：

<!-- @[ui_tree_parse_find](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

```TypeScript
export function parseTree(value: string): TreeEnvelope {
  let tree: TreeEnvelope;
  try {
    tree = JSON.parse(value) as TreeEnvelope;
  } catch (e) {
    throw new Error('Invalid tree JSON: ' + (e as Error).message);
  }
  if (tree.schemaVersion !== 1) {
    throw new Error('Unsupported tree schema');
  }
  return tree;
}

export function findNode(tree: TreeEnvelope, componentId: string): TreeNode | undefined {
  if (tree.treeInfo === null) {
    return undefined;
  }
  const nodes: TreeNode[] = [tree.treeInfo];
  while (nodes.length > 0) {
    const node: TreeNode | undefined = nodes.pop();
    if (node === undefined) {
      continue;
    }
    if (node.compid === componentId) {
      return node;
    }
    if (node.$children !== undefined) {
      for (const child of node.$children) {
        nodes.push(child);
      }
    }
  }
  return undefined;
}
```

requireNodeId基于findNode的查找结果读取整数节点ID，未命中、缺失\$ID或\$ID不是大于0的整数时抛出错误：

<!-- @[ui_command_require_node_id](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/common/Collection.ets) -->

```TypeScript
export function requireNodeId(tree: TreeEnvelope, componentId: string): number {
  const node: TreeNode | undefined = findNode(tree, componentId);
  if (node === undefined) {
    throw new Error(`Node ${componentId} is missing from the collected tree`);
  }
  const nodeId: number | undefined = node.$ID;
  if (nodeId === undefined || !Number.isInteger(nodeId) || nodeId <= 0) {
    throw new Error(`Node ${componentId} has an invalid node ID`);
  }
  return nodeId;
}
```

页面变化后应重新定位，不缓存旧整数节点ID作为长期有效引用；整数节点ID返回值大于0时才对应实体节点，-1或非正值不应用于提交命令。

除采集控件树外，可通过以下途径获取目标整数节点ID。

- **ArkTS侧直接查询**：页面代码已持有目标组件的[FrameNode](../reference/apis-arkui/js-apis-arkui-frameNode.md)引用时，调用[getUniqueId()](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12)获取；获取FrameNode引用的方式参见[自定义组件节点 (FrameNode)](arkts-user-defined-arktsNode-frameNode.md#查找节点及获取基础信息)。
- **Native侧直接查询**：已持有[ArkUI_NodeHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-node8h.md)时，调用[OH_ArkUI_NodeUtils_GetNodeUniqueId()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_getnodeuniqueid)直接查询；反向可经[OH_ArkUI_NodeUtils_GetNodeHandleByUniqueId()](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_nodeutils_getnodehandlebyuniqueid)由整数节点ID获取节点句柄。
- **ArkTS侧监听回调解析**：经[getUIObserver()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getuiobserver11)取得[UIObserver](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md)并注册回调，可无感获取本进程内UI组件的行为变化信息。整数节点ID有两种来源：一种是回调携带事件源[FrameNode](../reference/apis-arkui/js-apis-arkui-frameNode.md)（如[on('willClick')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#onwillclick12)、[on('didClick')](../reference/apis-arkui/arkts-apis-uicontext-uiobserver.md#ondidclick12)），调用[getUniqueId()](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12)获取；另一种是监听信息自带uniqueId字段（如[NavDestinationInfo](../reference/apis-arkui/js-apis-arkui-observer.md#navdestinationinfo)、[ScrollEventInfo](../reference/apis-arkui/js-apis-arkui-observer.md#scrolleventinfo12)、[TextChangeEventInfo](../reference/apis-arkui/js-apis-arkui-observer.md#textchangeeventinfo22)、[TabContentInfo](../reference/apis-arkui/js-apis-arkui-observer.md#tabcontentinfo12)），直接读取。
- **Native侧监听回调解析**：通过[OH_ArkUI_NativeModule_UIInfoCollectionRegisterInteractionObserver()](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiinfocollectionregisterinteractionobserver)注册交互事件观察者，目标节点发生交互后，回调JSON中的id字段即事件源节点的整数节点ID，可直接取用，具体参见[交互事件说明](ndk-sense-gestures-and-events.md#交互事件说明)。

### 封装控件命令注入接口

示例的InjectCommand是自行定义的Node-API桥接函数。它读取整数节点ID、JSON字符串和ArkUI_ContextHandle，创建JSONWrapper对象后调用公开接口，并在调用返回后销毁自建JSONWrapper对象。示例工程通过MAX_COMMAND_BYTES常量将命令大小限制为64KiB（65536字节），该限制仅为应用层约束，并非平台本身的规格限制。读取JSON字符串分两步完成：先探测长度，再分配缓冲区拷贝，避免越界。AddPending在提交前登记Promise任务并返回任务编号，该编号经注入接口的userData参数传给完成回调，用于找回对应任务；RejectSubmission在同步返回值表示请求未受理时立即拒绝Promise并抛出错误，不等待回调。

Arguments、ReadNodeId、GetContext、AddPending、RejectSubmission及参数计数与下标常量等辅助定义均位于同一源文件中。它们分别处理桥接参数、ArkUI_ContextHandle复用和Promise任务，不属于SDK新增接口。示例的GetContext使用单个全局缓存，首次取得ArkUI_ContextHandle后，后续调用直接返回首次取得的句柄，仅适用于本示例的单UI实例场景；应用存在多个UI实例（如多窗口）时，应按UI实例分别获取并缓存ArkUI_ContextHandle，不跨实例混用，获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。

<!-- @[ui_command_inject_native](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
napi_value InjectCommand(napi_env env, napi_callback_info info)
{
    napi_value args[COMMAND_ARG_COUNT];
    if (!Arguments(env, info, COMMAND_ARG_COUNT, args)) {
        return nullptr;
    }
    int32_t nodeId = 0;
    if (!ReadNodeId(env, args[NODE_ID_ARG], nodeId)) {
        return nullptr;
    }
    size_t length = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], nullptr, 0, &length) != napi_ok ||
        length == 0 || length > MAX_COMMAND_BYTES) {
        napi_throw_range_error(env, nullptr, "Sample command must contain 1 to 65536 UTF-8 bytes");
        return nullptr;
    }
    std::vector<char> bytes(length + 1);
    size_t copied = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], bytes.data(), bytes.size(), &copied) != napi_ok) {
        return nullptr;
    }
    auto context = GetContext(env, args[CONTEXT_ARG]);
    if (!context) {
        return nullptr;
    }
    OH_ArkUI_NativeModule_UIJsonWrapper* command = nullptr;
    auto code = OH_ArkUI_NativeModule_UIJsonWrapperCreate(bytes.data(), static_cast<uint32_t>(copied), &command);
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        return Throw(env, "JSON creation", code);
    }

    napi_value promise = nullptr;
    auto token = AddPending(env, promise);
    if (token) {
        code = OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(context, static_cast<uint32_t>(nodeId), command,
            OnCommand, reinterpret_cast<void*>(token));
        RejectSubmission(token, code);
    }
    OH_ArkUI_NativeModule_UIJsonWrapperDestroy(command);
    return promise;
}
```

### 构造控件命令完成回调

示例Native桥接文件中的OnCommand接收[OH_ArkUI_NativeModule_UIEventInjectionCallback](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback)参数，把执行结果写入示例的CommandResult对象，并通过napi_resolve_deferred()兑现injectCommand返回的Promise，ArkTS侧await的代码随即拿到执行结果。Promise与deferred的桥接机制见[使用Node-API接口处理异步操作](../napi/use-napi-about-promise.md)。回调收到的userData即提交时传入的任务编号，TakePending据此取出当前请求对应的示例业务任务，避免将晚到的回调结果交给已经退出的页面。注入接口的userData参数由调用方自定义，可为NULL；框架仅保存其指针值并在完成回调时原样传回，不访问、不复制、不接管其指向的数据。

<!-- @[ui_command_completion](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
void OnCommand(OH_ArkUI_NativeModule_UIEventInjection_ResultCode resultCode, void* userData)
{
    auto job = TakePending(reinterpret_cast<uintptr_t>(userData));
    if (!job) {
        return;
    }
    napi_env env = job->owner->env;
    napi_handle_scope scope = nullptr;
    if (napi_open_handle_scope(env, &scope) != napi_ok) {
        return;
    }
    napi_value result = nullptr;
    if (napi_create_object(env, &result) == napi_ok && NumberProperty(env, result, "result", resultCode)) {
        napi_resolve_deferred(env, job->deferred, result);
    } else {
        Reject(job, "command bridge", BRIDGE_ERROR);
    }
    napi_close_handle_scope(env, scope);
}
```

### 发起控件命令注入请求

示例的injectCommand返回Promise&lt;CommandResult&gt;，其中result字段承载完成回调报告的命令执行结果码，而非注入接口的同步返回值。CommandResult和UIContext的定义及导入见示例文件。

<!-- @[ui_command_bridge_type](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/types/libentry/Index.d.ts) -->

```TypeScript
export const injectCommand: (context: UIContext, nodeId: number, command: string) => Promise<CommandResult>;
```

示例的submit方法从页面事件发起请求。collectTree、injectCommand、parseTree、requireNodeId、failure及FULL_TREE、TreeEnvelope的导入和页面状态定义位于示例完整工程中，以下片段摘自该方法。

<!-- @[ui_command_submit_ets](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/CommandPage.ets) -->

```TypeScript
  private async submit(): Promise<void> {
    if (this.busy) { return; }
    this.busy = true;
    this.status = 'pending';
    try {
      const context: UIContext = this.getUIContext();
      const tree: TreeEnvelope = parseTree(collectTree(context, FULL_TREE));
      const id: number = requireNodeId(tree, 'commandTarget');
      const value: CommandResult = await injectCommand(context, id, this.command);
      if (this.active) { this.status = `result=${value.result}; node=${id}`; }
    } catch (error) {
      if (this.active) { this.status = failure(error); }
    } finally {
      if (this.active) { this.busy = false; }
    }
  }
```

示例通过异常路径处理参数或提交阶段失败，通过CommandResult.result显示异步执行结果。页面操作采用串行提交，并另行显示执行结果码和目标节点ID，用于核对实际业务效果。

### 处理控件命令注入的返回值

创建JSONWrapper对象、提交命令和执行完成是三个阶段。排查时先确定失败发生在哪个阶段。错误码和结果码的定义分别见[ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)与[OH_ArkUI_NativeModule_UIEventInjection_ResultCode](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode)。命令注入接口的直接返回值用于判断请求是否受理。请求受理后，命令将进入异步执行流程。应用应先记录提交结果，再等待完成回调，切勿在提交后立即认为文字修改或动画已完成。

创建JSONWrapper对象或提交命令阶段失败的处理场景：

| 处理场景             | 可能原因                                                | 建议处理                                                   |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------------ |
| 请求参数或命令不适用 | 命令JSON格式错误、schemaVersion或cmd.type取值不受支持、必填字段缺失或字段类型不符。 | 按[控件命令参数与行为](ndk-ui-appendix.md#控件命令参数与行为)核对命令格式与参数，修正后重新构造命令再提交。 |
| 目标节点或ArkUI_ContextHandle无效    | 节点已销毁、节点不属于当前ArkUI_ContextHandle，或UI实例已退出。 | 在当前有效UI实例中重新获取ArkUI_ContextHandle和节点，不向旧UI实例重试。    |
| 前一条命令尚未完成   | 同一进程内仍有未完成请求。                            | 等前一条命令完成后再决定是否提交，不循环重试或阻塞UI线程。 |

命令执行完成后，框架通过完成回调报告执行结果，结果码的定义和取值见[OH_ArkUI_NativeModule_UIEventInjection_ResultCode](../reference/apis-arkui/capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode)。回调返回成功仅代表组件已接收并处理该命令，部分边界场景（如插入空字符串、删除空范围、RichEditor无焦点时执行选择、Tabs无子项时切换等）可能不会引起界面内容变化，且回调触发时机不等同于渲染绘制、剪贴板写入或切换动画已完成。因此，业务侧应以组件的实际状态（如最终文本内容、选区范围或当前选中项索引）作为效果核对依据。

执行阶段失败的处理场景：

| 处理场景           | 可能原因                                                                     | 建议处理                                                                                   |
| -------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 目标节点在执行前失效   | 提交时目标节点存在，但执行前节点被移除、页面退出，或目标节点与指定UI实例的关联发生变化。 | 重新获取当前UI实例和目标节点，再判断是否需要提交新请求；与提交阶段的节点不存在错误分开记录。 |
| 命令无法由组件处理 | 命令与组件不匹配，或组件状态、边界和配置不满足执行条件。                       | 根据目标节点类型、参数和组件状态逐项检查，修正条件后再决定是否提交新请求。                     |
