# TextArea（系统接口）
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @jiaxiaguang-->
<!--Designer: @xiangyuan6-->
<!--Tester: @jiaoaozihao-->
<!--Adviser: @Brilliantry_Rui-->

多行文本输入框组件，支持通过语音输入按钮等系统接口扩展输入能力，同时支持通过提亮压暗模式提升半透明材质背景下的文本可读性，适用于评论区留言、表单填写、笔记编辑等多行文本输入场景；当用户不便手动输入或需要提升输入效率时，可启用语音输入按钮，能够降低手动输入成本。

> **说明：**
>
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。从API版本26.0.0开始，新增接口通过“起始版本”字段标注。
>
> - 当前页面仅包含本模块的系统接口，其他公开接口参见[TextArea](ts-basic-components-textarea.md)。

## 属性

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下系统接口属性：

### voiceButton<sup>23+</sup>

voiceButton(options: Optional\<VoiceButtonOptions\>)

设置语音输入按钮选项。未调用该接口时，默认不启用语音输入按钮。启用后，输入框中显示语音输入按钮，用户可通过该按钮使用语音输入，输入内容写入文本框，适用于不便手动输入或需要提升输入效率的场景。

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**原子化服务API：** 从API version 23开始，该接口支持在原子化服务中使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ----- | ----- | ---- | ---- |
| options | [Optional](ts-universal-attributes-custom-property.md#optionalt)<[VoiceButtonOptions](ts-text-common-sys.md#voicebuttonoptions23)> | 是  | 语音输入按钮选项，用于配置输入框的语音输入按钮功能。需要启用时，显式将enabled设置为true；需要禁用时，显式将enabled设置为false。传入undefined时不更新当前配置；传入选项对象但未设置enabled时，按false处理。 |

**示例：**

本示例通过配置voiceButton接口，为输入框启用语音输入按钮。

```ts
// xxx.ets
@Entry
@Component
struct TextAreaExample {

  build() {
    Column() {
      TextArea().voiceButton({ enabled: true })
    }
  }
}
```

### vibrancyMode

vibrancyMode(mode: VibrancyMode \| undefined)

设置多行文本输入框的提亮压暗模式，用于提升半透明材质背景下的可读性。未调用该接口时，默认值为VibrancyMode.DISABLED，不应用提亮或压暗效果。

> **注意：**
>
> 在同一组件节点上，vibrancyMode与[advancedBlendMode](ts-universal-attributes-image-effect-sys.md#advancedblendmode13)、[blendMode](ts-universal-attributes-image-effect.md#blendmode11)存在冲突，不应同时设置。将vibrancyMode与上述混合模式属性分别设置在不同组件节点上时，不存在该冲突。

**起始版本：** 26.1.0

**系统接口：** 此接口为系统接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ------ | ---- | ------------------------------------------------------------ |
| mode | [VibrancyMode](ts-appendix-enums-sys.md#vibrancymode) \| undefined | 是 | 设置TextArea组件文本内容的提亮压暗模式，用于提升半透明材质背景下的可读性，支持动态修改。在同一组件节点上，该属性与advancedBlendMode、blendMode存在冲突，不应同时设置。需要自动选择提亮或压暗效果时，使用AUTO。AUTO优先跟随自身或祖先组件中可自动反色的系统材质的取色结果；若不存在此类材质，则跟随当前设置vibrancyMode的组件所处的深浅色模式。优先使用该组件的局部深浅色模式，未设置局部模式时使用所在UI上下文的深浅色模式。深色模式时提亮，浅色模式时压暗。<br/>需要提升深色背景下的可读性时，使用BRIGHTEN固定提亮。<br/>需要提升浅色背景下的可读性时，使用DARKEN固定压暗。<br/>需要关闭效果时，使用DISABLED。<br/>取值范围：VibrancyMode.DISABLED、VibrancyMode.AUTO、VibrancyMode.BRIGHTEN、VibrancyMode.DARKEN、undefined。<br/>**说明：**<br/>传入undefined时，不应用提亮或压暗效果；已启用的效果将关闭。<br/>该效果在高算力和中算力设备上生效，低算力设备上不生效。可通过[uiMaterial.getGlobalMaterialLevel](../arkts-apis-uimaterial.md#uimaterialgetglobalmateriallevel)获取设备算力等级，高算力和中算力设备分别对应[MaterialLevel](../arkts-apis-uimaterial.md#materiallevel)的EXQUISITE和GENTLE。 |

**示例：**

本示例在绿、黄、红三色渐变背景上展示多行文本输入框的提亮、压暗和自动模式效果。单击用于显示当前模式的输入框，可按AUTO、BRIGHTEN、DARKEN、DISABLED的顺序循环切换模式，界面同步显示当前模式名称。

> **说明：**
>
> 请在高算力或中算力设备上运行本示例。

> **说明：**
>
> 本示例未配置可自动反色的系统材质，因此AUTO跟随当前设置vibrancyMode的组件所处的深浅色模式：深色模式时提亮，浅色模式时压暗。若自身或祖先组件的系统材质能够自动反色，AUTO优先跟随材质取色结果，具体规则参见[VibrancyMode](ts-appendix-enums-sys.md#vibrancymode)。

```ts
// xxx.ets
@Entry
@Component
struct TextAreaVibrancyExample {
  @State currentMode: VibrancyMode | undefined = VibrancyMode.AUTO;
  @State modeLabel: string = 'AUTO';

  private getModeName(mode: VibrancyMode | undefined): string {
    if (mode === VibrancyMode.BRIGHTEN) {
      return 'BRIGHTEN';
    }
    if (mode === VibrancyMode.DARKEN) {
      return 'DARKEN';
    }
    if (mode === VibrancyMode.AUTO) {
      return 'AUTO';
    }
    if (mode === VibrancyMode.DISABLED) {
      return 'DISABLED';
    }
    return 'undefined';
  }

  private nextMode(): void {
    if (this.currentMode === VibrancyMode.AUTO) {
      this.currentMode = VibrancyMode.BRIGHTEN;
    } else if (this.currentMode === VibrancyMode.BRIGHTEN) {
      this.currentMode = VibrancyMode.DARKEN;
    } else if (this.currentMode === VibrancyMode.DARKEN) {
      this.currentMode = VibrancyMode.DISABLED;
    } else {
      this.currentMode = VibrancyMode.AUTO;
    }
    this.modeLabel = this.getModeName(this.currentMode);
  }

  build() {
    Column({ space: 20 }) {
      TextArea({ text: '提亮模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.BRIGHTEN)

      TextArea({ text: '压暗模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.DARKEN)

      TextArea({ text: '自动模式' })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(VibrancyMode.AUTO)

      TextArea({ text: `当前模式： ${this.modeLabel}（点击切换）` })
        .fontSize(20)
        .fontColor('#333333')
        .vibrancyMode(this.currentMode)
        .onClick(() => {
          this.nextMode();
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .linearGradient({
      direction: GradientDirection.Right,
      colors: [['#C6FFDD', 0.0], ['#FBD786', 0.5], ['#F7797D', 1.0]]
    })
  }
}
```

![TextArea提亮压暗模式切换效果](figures/textarea-vibrancy-mode.gif)
