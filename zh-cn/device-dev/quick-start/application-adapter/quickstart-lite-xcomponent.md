# xcomponent

> **说明：**
>
> 该组件从API version 26.1.0开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

用于显示写入了媒体数据或Native自绘内容的组件，支持surface类型（内容单独送显，直接合成到屏幕），适用于相机预览、视频播放等需要显示媒体数据的场景。

## 权限列表

无

## 子组件

不支持。

## 属性

除支持[通用属性](../../../application-dev/reference/apis-arkui/arkui-js-lite/js-lite-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 必填 | 描述 |
| :---------- | :----- | :---- | :-------------------------------------------------- |
| id | string | 否 | 组件的唯一标识。 |
| ref | string | 否 | 用来指定指向子元素的引用信息，该引用将注册到父组件的 \$refs 属性对象上，可通过 \$refs.&lt;ref&gt; 调用组件方法。 |
| type | string | 是 | 用于指定xcomponent组件类型，仅支持： - surface：组件内容单独送显，直接合成到屏幕，适用于相机预览、视频播放等场景。 |

## 样式

支持[通用样式](../../../application-dev/reference/apis-arkui/arkui-js-lite/js-lite-common-styles.md)。

## 事件

除支持[通用事件](../../../application-dev/reference/apis-arkui/arkui-js-lite/js-lite-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| :------------------- | :----- | :------------------------------------------------------------------------------------------ |
| onload() =&gt; void | - | Surface创建完成时回调事件。此时可通过getXComponentSurfaceId获取Surface ID。 |
| ondestroy() =&gt; void | - | 组件销毁时回调事件。此时应停止Native生产者并释放Surface引用。 |

## 方法

| 名称 | 参数 | 返回值类型 | 描述 |
| :----------------------- | :----- | :----- | :-------------------------------------------------------------- |
| getXComponentSurfaceId | - | string | 获取xcomponent对应Surface的ID，供Native侧使用，Native可通过SurfaceUtils::GetInstance()-&gt;GetSurface(id)反查Surface。需在onload回调后调用，组件未就绪时返回空字符串。 |

## 示例

提供surface类型xcomponent，支持相机预览等能力。

```html
<!-- xxx.hml -->
<div class="container">
    <text class="title">camera_display</text>
    <xcomponent ref="xcomponent" type="surface" onload="onload" ondestroy="ondestroy"></xcomponent>
</div>
```

```js
// xxx.js
export default {
    onload() {
        var surfaceId = this.$refs.xcomponent.getXComponentSurfaceId();
        // 将surfaceId传递给Native模块，由Native侧启动生产者（相机/播放器/自绘等）
        // Native通过SurfaceUtils::GetInstance()->GetSurface(surfaceId)获取Surface后写入帧数据
    },
    ondestroy() {
        // 通知Native模块停止生产者并释放资源
    }
}
```

```css
/* xxx.css */
.container {
    width: 100%;
    height: 100%;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
.title {
    font-size: 20px;
    margin-bottom: 10px;
}
```
