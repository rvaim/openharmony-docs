# video
<!--Kit:ArkUI-->
<!--Subsystem:ArkUI-->

视频播放组件（ArkUI-Lite / ACE Lite 小型系统实现）。

> **说明：**

> 该组件从API version 26.1.0开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

> 本文档描述**小型系统（ACE Lite）**的 video 组件实现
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

