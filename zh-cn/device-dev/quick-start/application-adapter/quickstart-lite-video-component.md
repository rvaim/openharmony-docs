# video
<!--Kit:ArkUI-->
<!--Subsystem:ArkUI-->

视频播放组件（ArkUI-Lite / ACE Lite 小型系统实现）。

> **说明：**
>
> 本文档描述**小型系统（ACE Lite）**的 video 组件实现，与标准系统（js-components-media-video.md）存在属性/事件/方法与语义差异，见各表格及文末[已知问题与限制](#已知问题与限制)。
>
> 依赖 media_lite Player 服务（小型系统媒体服务）；无真实媒体栈的测试环境（如 TDD door）中仅框架层行为可用。

## 子组件

不支持。

## 属性

除支持通用属性（id、style、class、ref，及 for、if、show 指令，详见 `application-dev/reference/apis-arkui/arkui-js-lite/js-lite-common-attributes.md`）外，还支持如下属性：

| 名称            | 类型      | 默认值   | 必填   | 描述                                       |
| ------------- | ------- | ----- | ---- | ---------------------------------------- |
| src           | string  | -     | 否    | 播放视频内容的路径。                               |
| muted         | boolean | false | 否    | 视频是否静音播放。<br/>true：开启静音；<br/>false：关闭静音。 |
| autoplay      | boolean | false | 否    | 视频是否自动播放。<br/>true：开启自动播放；<br/>false：关闭自动播放。 |
| controls      | boolean | true  | 否    | 是否显示播放控制面板（播放/暂停、进度条、时间）。<br/>false 时**隐藏**面板但组件仍可正常播放并响应方法调用。<br/>**说明：**<br/>控制面板悬浮于视频画面之上：画面铺满组件整个区域，不再为面板预留底部高度，面板背景保持透明。面板中的进度条可以拖动，松开后按**最后拖动到的位置**跳转（seek；手指抬起点落在进度条区域外也会提交该位置，不会回弹）。进度条的触摸热区向上扩展约一个面板高度，视频画面下半区可直接横向拖动定位。要使用该进度条需保持 controls 为 true。 |
| loop          | boolean | false | 否    | 是否循环播放。<br>**说明：**<br>lite 实现中 loop=true 时由媒体服务自动回绕，播放完成不回调 finish 事件（见已知问题 2）。 |
| poster        | string  | -     | 否    | 视频未播放时的海报图路径。                            |
| showFirstFrame | boolean | false | 否    | 是否显示视频首帧（Prepare 完成后渲染第一帧作为起播画面）。         |

## 样式

支持通用样式（详见 `application-dev/reference/apis-arkui/arkui-js-lite/js-lite-common-styles.md`）。

不支持 object-fit：视频画面按原始宽高比自适应居中显示（letterbox），播放面板由组件自绘。

## 事件

| 名称         | 参数                                       | 描述                                    |
| ---------- | ---------------------------------------- | ------------------------------------- |
| prepared   | {&nbsp;duration:&nbsp;value&nbsp;}       | 视频准备完成时触发该事件，duration 为视频时长，单位为s。 |
| start      | -                                        | 播放开始时触发该事件。                           |
| pause      | -                                        | 暂停时触发该事件。                             |
| finish     | -                                        | 播放结束时触发该事件。**loop=true 时不触发**（见已知问题 2）。 |
| error      | -                                        | 播放失败时触发该事件（含解码能力拒绝，见已知问题 1）。          |
| seeking    | {&nbsp;currenttime:&nbsp;value&nbsp;}    | 操作进度条过程时上报时间信息，单位为s。                  |
| seeked     | {&nbsp;currenttime:&nbsp;value&nbsp;}    | 操作进度条完成后，上报播放时间信息，单位为s。               |
| timeupdate | {&nbsp;currenttime:&nbsp;value&nbsp;}    | 播放进度变化时触发该事件，单位为s，更新时间间隔为250ms。参数对象同时携带 time 别名字段。 |

所有事件回调统一由框架 marshal 至 UI 线程触发；请勿在回调中执行长耗时操作。

## 方法

| 名称             | 参数                                    | 描述                          |
| -------------- | ------------------------------------- | --------------------------- |
| start          | -                                     | 请求播放视频。                     |
| pause          | -                                     | 请求暂停播放视频。                   |
| setCurrentTime | time:&nbsp;number,&nbsp;seekMode?:&nbsp;string | 指定视频播放的进度位置，单位为 s。可选 seekMode：`previousKeyframe` / `nextKeyframe` / `closestKeyframe` / `accurate`，缺省为 closestKeyframe。 |
| getDuration    | -                                     | 获取视频总时长，返回值单位为s（lite 独有）。   |
| getCurrentTime | -                                     | 获取当前播放位置，返回值单位为s（lite 独有）。  |
| setVolume      | volume:&nbsp;number                   | 设置音量（lite 独有）。               |
| setLoop        | loop:&nbsp;boolean                    | 设置循环播放（lite 独有）。            |

> **说明：**
>
> - 页面销毁（返回/切页）、内容切换（换 src）、EOS 后重播（start()）的资源归还与重建由框架内部完成，应用无需也不应直接操作播放器状态机。
> - 应用替代路径：**暂停等复播用 `pause()`；从头重播用 `start()`（完成态自动走重建，约 200ms）；换内容直接改 `src`；自动循环见已知问题 3 的流畅循环方案。**
> - Prepare 为异步操作：完成以 `prepared` 事件到达为准（携带 duration），失败以 `error` 事件到达为准，应用不轮询、不等待。播放类调用（start/pause/setCurrentTime）应在 `prepared` 之后进行。
> - `autoplay="true"` 的实际时序：Prepare 成功后框架**立即**发起 Play（prepared 事件随后才异步送达应用），应用侧不要依赖"先见 prepared、后见 start"的顺序。
> - **不要在 prepared 之前调用 start**：此时播放器尚未就绪，Play 失败后框架会走自动重建兜底（重新 Prepare 并再次 Play，伴随一次海报同步渲染等副作用），徒增开销与状态抖动。推荐用状态提示（如"验证中… / 可播放 ✓"）或 disabled 绑定告知用户当前可否操作，等 prepared 到达后再放行操作。
> - 组件方法需在页面渲染完成后调用：`onInit` 之后通过 `this.$refs.xxx` 可获取组件并调用上述方法（ACE Lite 无标准系统的 attached 生命周期）。播放操作（start/pause/setCurrentTime）建议在 prepared 事件（流就绪）后调用。

## 示例

```html
<!-- xxx.hml -->
<div class="container">
    <video id="videoId" src="/common/myDream.mp4" autoplay="true"
           controls="false" loop="false"
           onprepared="preparedCallback" onerror="errorCallback"
           onfinish="finishCallback" ontimeupdate="timeupdateCallback">
    </video>
</div>
```

```js
// xxx.js
export default {
    data: { duration: 0, status: '' },
    preparedCallback: function (e) {
        this.duration = e.duration;
    },
    finishCallback: function () {
        this.status = '已完成';
    },
    errorCallback: function () {
        // 流被 Prepare 阶段的解码能力关卡拒绝（超分辨率/High profile）时到达
        this.status = '硬件不支持';
    },
    timeupdateCallback: function (e) {
        console.info('progress: ' + e.currenttime + 's');
    },
}
```

## 已知问题与限制

> 以下条目基于 2026-11 在 hispark_taurus（Hi3516DV300，ipcamera_hispark_taurus_linux）小型系统上的实测记录（媒体栈为 media_lite + 海思闭源解码插件）。

1. **解码能力关卡（平台行为，影响 error 事件语义）**：部分硬件平台的视频解码器（如 Hi3516DV300 VEDU）对超出能力范围的流（实测：外部 H.264 High profile 片源零帧解码，且风暴复位会楔死媒体服务）不抛出致命错误。media_lite 播放服务在 Prepare 阶段做软件校验：**分辨率超过 1920x1080，或 mp4 avcC 直扫判定为 H.264 High 家族（profile 100/110/122/244）的流，立即失败并通过 onerror 通知应用**；avcC 不可识别的流（如 H.265）放行。应用应将 error 呈现为"不支持"提示，而非等待播放。

2. **loop=true 时不回调 finish（依赖平台媒体服务行为）**：开启循环后，媒体服务在服务端自动回绕（Rewind）并**不再向框架派发 OnPlaybackComplete**（3516 media_lite 实测行为），因此应用侧收不到 finish 事件；注意这是媒体服务端行为而非组件自身的完成态守卫——依赖 finish 驱动业务（连播、打勾、统计）的场景请使用 loop=false 并在 onfinish 中自行换源/重播。

3. **~~seek 回零/循环回绕画面冻结约 3 秒~~（已修复，media_lite）**：原归因为"芯片侧回零全量 flush"——**实测纠正**：3 秒来自 media_lite 渲染调度线程在 EOS 处的空闲停车（`liteplayer.cpp` 的 `RENDER_EOS_SLEEP_TIME_US = 3000000u`），该停车恰好插在 EOS 与循环回绕之间（isPlayEnd_ 标志经 EventQueueProcess 置位，晚于循环顶部的检查，故回绕要等下一轮醒来才执行）。普通进度 seek 不受影响（RewindInner 会主动唤醒并接管调度线程）。修复：停车时长 3s → 50ms（`c500627`），循环回绕延迟随之降至 50ms 量级。**更早的规避方案仍可选**：`loop="false"` + `onfinish` 中调用 `start()`（播放器重建路径，约 200~300ms，且每圈触发一次 finish 可用于刷新计数/UI；重建窗口内 VO 解绑重绑可能闪现硬件底色，应用可用遮罩层规避——`onfinish` 时盖住视频区、`prepared` 后揭开）。

4. **循环切换瞬间的残余卡顿（平台侧）**：采用流畅循环方案（`onfinish` 中调用 `start()` 重建播放器）时，循环切换瞬间仍可能有轻微卡顿，来自解码与显示通路的复位/重绑（与已知问题 5 的解码器复位重试同源），非 JS 框架逻辑。注：已知问题 3 的 3 秒主延迟已由 media_lite 修复，本条仅指 200~300ms 重建窗口内的瞬时现象。

5. **解码器申请视频缓冲失败并持续打印日志（平台行为，不影响播放）**：部分硬件平台的解码器（实测 Hi3516DV300）在申请解码输出缓冲时会带上一个无效的位宽参数（bit width 为 0），平台侧随即复位解码通道并重试，串口上会持续打印 `get vb(...) bit_width(0) fail` 之类的日志。视频仍能正常播放，但日志量很大时会拖慢串口输出，进而可能让媒体服务的事件处理变慢（表现为界面上的进度刷新滞后）。该现象来自平台闭源的解封装与解码实现（解封装未把位深传给解码器），应用层无法通过接口参数消除；如需缓解，可提高串口波特率或把媒体服务的日志重定向到文件，避免日志阻塞。

6. **事件别名 `update` 存在冷启动缺陷**：`update` 是 `timeupdate` 的事件别名（`previewUri` 则是 `poster` 的**属性**别名，非事件别名，可正常使用），在冷启动场景存在 abort 的已知缺陷，当前版本请使用标准事件名（`timeupdate`）。

7. **测试环境限制**：组件的完整行为（prepared/finish/error 事件、时长、surface 渲染）依赖真实媒体服务；无媒体栈的框架级测试环境（如 TDD door 二进制）中，SetSource 失败即返回，事件链路不可验证。
