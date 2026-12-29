# xcomponent

> **说明：**
>
> 本组件适用于轻量系统（small）的 JS UI。组件依赖 graphic_surface_lite 部件，产品未配置该部件时组件不参与编译；特性开关见[特性开关控制](#特性开关控制)。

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

## 约束与限制

- 组件仅支持 type="surface"。
- 像素格式由生产者决定：帧数据携带frame.format时按其渲染，否则按Surface配置格式渲染（默认RGB565，可通过Native侧SetFormat调整为ARGB8888等）；YUV420SP需硬件合成引擎支持。
- 组件按布局尺寸、Surface尺寸与帧尺寸的交集裁剪显示，不会越界。
- Surface ID全局唯一且不复用，每次创建组件都会获得新的ID。
- 组件内部通过互斥锁保证线程安全，生产者写帧与消费者绘制可跨线程进行。

## 特性开关控制

XComponent组件由ace_engine_lite仓的特性开关`ace_engine_lite_xcomponent_enable`控制，默认关闭；同时依赖graphic_surface_lite部件。目前只在hispark_taurus_linux_ex产品打开。

`/vendor/hisilicon/hispark_taurus_linux_ex/config.json`

```json
{
  "subsystem": "arkui",
  "components": [
    {
      "component": "ace_engine_lite",
      "features": [
        "ace_engine_lite_xcomponent_enable = true"
      ]
    }
  ]
}
```
