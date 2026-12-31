# 安全区域延伸概述
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

开发应用页面时，在全屏主窗等常规场景下，ArkUI默认将正文、图标和交互控件布局在安全区域内，自动避让状态栏、底部导航区域等避让区域，防止内容被遮挡或交互受到干扰。当页面背景、标题栏与底栏背景、视频画面或滚动内容需要铺满窗口边缘、避免四周留白时，就可以让这些元素从安全区域向外延伸至避让区域。

针对该场景，ArkUI提供了安全区域延伸的组件级沉浸式方案：按需对组件声明即可生效，无需监听避让区域并在回调中手动计算和调整样式。不同设备与窗口形态的默认避让差异请参见[不同设备与窗口形态的避让行为](#不同设备与窗口形态的避让行为)，典型场景的开发步骤与示例请参见[安全区域延伸开发指导](arkts-safearea-expand-guide.md)，配置与生效类问题排查请参见[安全区域延伸常见问题](arkts-safearea-expand-faq.md)。与窗口沉浸式的使用场景差异如下：

| 方案 | 适用场景 | 实现效果与特点 |
| --- | --- | --- |
| 安全区域延伸 | 页面不隐藏系统栏，仅需延伸页面背景、标题栏与底栏背景、视频或滚动内容。 | 局部组件按需延伸，其余内容保留默认避让；接入成本低，避让信息变化时框架自动重新布局。 |
| [窗口沉浸式](../windowmanager/immersive-window-feature.md) | 游戏、全屏观影等，需隐藏或定制系统栏，或需全局自主管理页面避让。 | 内容铺满全窗口，窗口级控制自由度高；需自行监听避让信息并维护避让逻辑。 |

## 基本概念

避让区域是页面布局为系统元素、硬件遮挡或组件边缘内容预留的区域。安全区域是避让后可用于布局的区域。同一窗口内，容器也可以为其子内容预留组件级避让区域。

- 系统避让区域：由窗口环境提供。如图1所示，主窗口全屏显示时，顶部为状态栏，底部为导航区域（可表现为导航条或三键导航）。启用挖孔避让后，摄像头挖孔所在的边也会参与避让。可通过[setKeyboardAvoidMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)设置软键盘弹出时页面的避让模式，配置示例参见[设置输入框避让](arkts-common-components-text-input.md#设置输入框避让)。
- 组件级避让区域：由容器为子内容预留。使用[safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)时，子内容默认避开相应边上的预留空间，支持安全区域延伸的子组件可利用该空间。若仅需普通布局留白，请使用[padding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#padding)。<!--Del-->从API版本26.1.0开始，系统应用可以使用[safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)在容器边缘放置工具栏或操作区，按实际占用尺寸为主体内容预留组件级避让区域。<!--DelEnd-->
- 累计延伸：多层嵌套容器连续预留组件级避让区域时，支持累计延伸的能力可沿对应方向跨层累加，直至遇到间隔或到达窗口边界；若最外层与系统避让区域邻接，系统避让区域同样参与累计。
- 物理边与逻辑边：组件四边既可按物理方向指定（如上、下、左、右），也可通过[LayoutSafeAreaEdge](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)按逻辑边设置延伸方向。在RTL（从右到左）布局中，START和END会随布局方向映射到对应的物理边，TOP和BOTTOM仍分别对应顶部和底部，用于保持左右镜像界面的延伸语义一致。

**图1** 窗口范围、系统避让区域与页面安全区域

![窗口顶部和底部为系统避让区域，页面内容默认在中间的安全区域内布局](figures/safearea-window.png)

## 实现原理

### 延伸区域的判定规则

安全区域延伸需要满足一定的边界判定条件。延伸按边独立判定，当目标组件的边缘与避让区域接壤时，两者形成邻接关系；支持累计延伸的能力沿该方向逐层累加，直到遇到间隔或到达窗口边界。

如图2所示，容器从外向内依次是边框（[border](../reference/apis-arkui/arkui-ts/ts-universal-attributes-border.md#border)）、普通内边距（padding）、组件级避让区域（safeAreaPadding<!--Del-->和safeAreaInset<!--DelEnd-->）和内容区，外边距（[margin](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#margin)）位于组件边界之外。边框、普通内边距或外边距在某条边上形成间隔时，累计延伸会在该方向中断。

<!--Del-->
同一容器的同一物理边同时使用safeAreaPadding和safeAreaInset时，取safeAreaPadding的设置值与safeAreaInset占位尺寸的较大值，再按该轴的可用空间分配。
<!--DelEnd-->

**图2** 组件盒模型中的组件级避让区域

![虚线标出外边距。组件边框和斜纹所示的普通内边距位于蓝色的组件级避让区域外侧，内容区位于最内层。](figures/safearea-box-model.png)

图3中的祖父容器和父容器各用safeAreaPadding为四边预留等宽的组件级避让区域，右组的父容器另加一圈padding（用斜纹表示）。两组都只开启顶部延伸，虚线保留目标组件的原顶边，半透明填色标出新增范围。左组的顶部避让区域依次接壤并形成连续邻接，延伸可跨越两层组件级避让区域直达窗口顶边；右组的padding隔开了两层避让区域，延伸止于父容器的组件级避让区域上沿。具体效果可通过[多层避让区域中的组件延伸](arkts-safearea-expand-guide.md#多层避让区域中的组件延伸)复现。

**图3** 有无普通内边距时的顶部延伸前后对照

![左组无隔断，右组有普通内边距。两组各对照延伸前与延伸后。虚线表示延伸前的顶边，半透明填色表示新增范围。左组延伸到窗口顶边，右组止于父容器避让区域。](figures/safe-area-guide-adjacency.png)

### 绘制延伸与布局延伸

以下以主窗口全屏显示为例，首先介绍ArkUI默认避让后的组件范围，再分别介绍绘制范围和布局范围的延伸规则。

- 默认避让后的组件范围

  ArkUI默认避让窗口顶部和底部的系统避让区域。目标组件在避让后的安全区域内完成布局，并在相同范围内绘制背景。

  **图4** 正常布局下的组件范围

  ![左侧为正视图，右侧为爆炸图。目标组件位于上下避让区域之间，深蓝色布局边框和浅蓝色绘制填色重合。](figures/safearea-normal-layout.png)

- 绘制安全区域延伸

  绘制安全区域延伸仅调整组件的可见绘制范围，目标组件及其前景继续按原有范围布局，也不影响子节点和兄弟节点的位置。

  > **说明：**
  >
  > - 背景绘制延伸与滚动内容裁剪放宽均属于绘制安全区域延伸，不会改变宿主组件及兄弟组件的布局范围；滚动容器的背景需单独配置延伸。
  >
  > - 目标组件已与避让区域接壤时，若边缘仍有留白，请检查父容器是否默认裁剪了超出边界的子组件绘制。例如[Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md)、[Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)及其[TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md)默认开启裁剪，需要子节点向外延伸时可按需配置[clip](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12)为false。滚动容器优先使用自身的内容裁剪能力，设置背景前也应核对容器的默认裁剪行为，具体限制见[BackgroundOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)。

  **图5** 绘制安全区域延伸后的组件范围

  ![左侧正视图显示浅蓝色绘制范围扩大，深蓝色布局边框留在原位。右侧爆炸图中，绘制层在布局层后方。](figures/safe-area-guide-layout-drawing.png)

- 布局安全区域延伸

  布局安全区域延伸会将邻接且可延伸的避让区域纳入目标组件在对应方向上的布局约束，使目标组件按延伸后的范围重新布局，其子内容也随之调整。

  > **说明：**
  >
  > - 组件的宽高尺寸和对齐方式仍受父容器约束。将对应延伸方向的宽或高设置为[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)时，组件可在父容器约束允许的范围内使用新增空间；宽、高按轴分别判断，仅延伸顶部和底部时主要影响高度和纵向位置；固定宽高组件保持原有宽高，位置可能随父容器对齐方式变化。
  >
  > - 仅需延伸装饰图或媒体画面时，可将布局延伸设在相应组件上，按钮等交互控件作为兄弟组件继续留在安全区域内。由于系统避让区域内的事件可能优先由系统响应，交互控件应保持在安全区域内；滚动容器内的子组件沿滚动方向延伸时仍受容器约束。
  >
  > - 按[LayoutSafeAreaType.SYSTEM](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12)启用布局安全区域延伸时，连续邻接的组件级避让区域同样会参与累计。

  **图6** 布局安全区域延伸后的组件范围

  ![左侧正视图显示深蓝色布局边框和浅蓝色绘制填色同时扩大。右侧爆炸图中，绘制层在布局层后方。](figures/safearea-layout-extension.png)

两种延伸方式的对比如下，开发时可按是否需要改变组件及其子内容的布局进行选择：

| 对比维度 | 绘制安全区域延伸 | 布局安全区域延伸 |
| --- | --- | --- |
| 作用范围 | 仅扩大可见绘制或内容裁剪范围，不改变原布局尺寸与位置，不影响子节点和兄弟组件。 | 将邻接避让区域纳入布局约束，组件按延伸后范围重新布局，子内容随之调整。 |
| 典型场景 | 纯色或图片背景铺满系统栏、半透明栏背景延伸、滚动内容在系统栏或操作区下方透出。 | 独立Video画面、横屏分栏局部图片，以及需要整棵子树按延伸范围重新布局的场景。 |
| 常用接口 | [background()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10)（[ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明)）、[clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14)（[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)）、[expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea)。 | [ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)（常配合[LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)使用）。 |
| 关键约束 | 需留意父容器默认裁剪（如Swiper、Tabs及TabContent的clip）；滚动容器背景需单独配置延伸。 | 宽高与对齐仍受父容器约束；交互控件应作为兄弟组件留在安全区域内，避免落入系统避让区域。 |

## 能力范围

ArkUI在不同设备形态与窗口状态下的默认避让行为存在差异，开发者可结合默认行为按需调用相应接口。

### 不同设备与窗口形态的避让行为

默认避让的范围因设备与窗口形态而异，各场景的默认行为及启用或关闭方式如下：

| 窗口或显示形态 | 适用设备 | 涉及的系统避让与硬件遮挡区域 | 默认是否避让 | 手动启用或关闭方式 |
| --- | --- | --- | --- | --- |
| 全屏主窗 | 手机、平板、折叠屏 | 状态栏、底部导航区域、固定态软键盘；挖孔屏还包含摄像头挖孔或刘海区域。 | 默认避让状态栏、底部导航区域与软键盘（横竖屏旋转、换边或折叠开合时自动重算）；默认不避让挖孔；当三键导航栏作为独立避让区域（[TYPE_FLOAT_NAVIGATION](../reference/apis-arkui/arkts-apis-window-e.md#avoidareatype7)）提供时，需单独启用避让。 | 关闭整窗避让：调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)传入true进入沉浸式布局。<br/>启用挖孔避让：按[安全区域](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md)配置avoid_cutout，或配置[ImmersiveStrategy.AVOID_CUTOUT](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)（后者优先级低于module.json5中的avoid_cutout配置）。<br/>启用三键导航栏避让：从API版本26.1.0开始，配置[ImmersiveStrategy.AVOID_FLOAT_NAV](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。<br/>改变软键盘避让模式：调用[setKeyboardAvoidMode()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)切换避让模式，或设为KeyboardAvoidMode.NONE关闭避让。 |
| 全屏主窗 | 智慧屏、车机 | 车机包含系统导航栏或工具栏；智慧屏按系统配置显示状态栏等区域。 | 按系统实际下发的避让区域默认避让。 | 关闭整窗避让：调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)传入true进入沉浸式布局；焦点与边缘内容需保留安全边距。 |
| 分屏、悬浮窗 | 手机、平板、折叠屏 | 窗口顶部控制条、固定态软键盘，以及与窗口边缘重叠的系统避让区域。 | 仅默认避让与窗口边缘重叠的边，随窗口位置实时更新。 | 关闭整窗避让：调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)传入true进入沉浸式布局。 |
| [自由窗口](../windowmanager/freeform-window-overview.md)主窗 | PC/2in1、平板、手机 | 窗口标题栏（隐藏标题栏后，右上角保留最小化、最大化、关闭等窗口控制按钮）；输入时包含固定态软键盘。 | 显示标题栏时，标题栏位于页面外，不遮挡内容；隐藏标题栏后，右上角控制按钮默认不避让。 | 隐藏标题栏：调用[setWindowDecorVisible()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowdecorvisible11)传入false。<br/>启用控制按钮避让：从API版本26.1.0开始，配置[ImmersiveStrategy.AVOID_WINDOW_CONTROLS](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)。 |
| 半折叠悬停 | 折叠屏 | 除常规系统栏外，还包含屏内折痕区域。 | 折痕区域不属于常规四边安全区域，页面布局默认不自动避让。 | 悬停布局：使用[FolderStack](../reference/apis-arkui/arkui-ts/ts-container-folderstack.md)或[FoldSplitContainer](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-FoldSplitContainer.md)避开折痕。<br/>弹窗与标题栏：[CustomDialog](../reference/apis-arkui/arkui-ts/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)等弹出框与[bindSheet](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sheet-transition.md#bindsheet)可通过enableHoverMode和hoverModeArea响应悬停态，[bindPopup](../reference/apis-arkui/arkui-ts/ts-universal-attributes-popup.md#bindpopup)、[bindMenu](../reference/apis-arkui/arkui-ts/ts-universal-attributes-menu.md#bindmenu)及[Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtitleoptions11)标题栏可通过enableHoverMode响应悬停态。<br/>自定义避让：调用[display.getCurrentFoldCreaseRegion()](../reference/apis-arkui/js-apis-display.md#displaygetcurrentfoldcreaseregion10)获取折痕区域自行排版。 |
| 圆形屏幕 | 穿戴设备 | 圆形屏幕的弧形边角裁切区域。 | 圆形边角裁切不属于常规四边安全区域，默认不自动内缩避让。 | 识别屏幕形状：通过[ScreenShape](../reference/apis-arkui/js-apis-display.md#screenshape18)判断是否为ScreenShape.ROUND。<br/>界面适配：可选用[ArcList](../reference/apis-arkui/arkui-ts/ts-container-arclist.md)、[ArcSwiper](../reference/apis-arkui/arkui-ts/ts-container-arcswiper.md)、[ArcButton](../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-ArcButton.md)等弧形组件顺应弧边；普通内容布局需自行预留边角内边距。 |
| [应用子窗](../windowmanager/subwindow-guide.md) | 各设备通用 | 子窗与屏幕边缘重叠的系统避让区域。 | 创建后默认进入沉浸式布局，不自动避让。 | 启用默认避让：调用[setWindowLayoutFullScreen()](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9)传入false退出沉浸式布局。 |
| [全局悬浮窗](../windowmanager/global-floating-window-guide.md) | PC/2in1 | 悬浮窗与屏幕边缘重叠的系统避让区域。 | 默认不自动避让，且默认无法获取避让区域。 | 启用避让区获取：调用[setSystemAvoidAreaEnabled()](../reference/apis-arkui/arkts-apis-window-Window.md#setsystemavoidareaenabled18)传入true，再按[窗口沉浸式](../windowmanager/immersive-window-feature.md)自行适配。 |

> **说明：**
>
> - PC/2in1默认处于自由窗口状态，部分平板和手机也可切换至自由多窗或电脑模式，实际生效的避让区域以当前窗口状态与系统配置为准。
>
> - 固定态软键盘默认避让，可通过[setKeyboardAvoidMode()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)切换避让方式，或设为KeyboardAvoidMode.NONE关闭避让；悬浮态软键盘不产生底部避让区域。
>
> - ArkUI默认避让会将挖孔、右上角控制按钮等局部区域合并为整条边的安全区域留白；如需按局部矩形精细排版，可参见[窗口沉浸式](../windowmanager/immersive-window-feature.md)读取原始避让矩形。

### 接口说明

在默认避让行为的基础上，安全区域延伸提供如下接口，开发时可基于延伸方式与页面场景组合使用。

| 接口名 | 说明 |
| --- | --- |
| [background()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10) | 设置组件背景。用于在不改变宿主布局的前提下，让纯色或自定义背景绘制延伸至邻接避让区域。 |
| [ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20对象说明) | BackgroundOptions配置项，配置背景要扩展到的安全区域边缘。用于指定自定义背景或纯色背景需要延伸的避让边，从API version 20开始支持。 |
| [ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) | 忽略指定类型的布局安全区域。用于将邻接且可延伸的避让区域纳入组件布局约束，从API version 20开始支持。 |
| [safeAreaPadding()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) | 设置组件的安全区域内边距。用于为容器子内容预留组件级避让区域。 |
| [clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) | 设置滚动容器的内容裁剪区域。用于配合[ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14枚举说明)放宽单个滚动容器子项的可见裁剪范围至邻接避让区域。 |
| [UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) | 配置应用默认的安全区域沉浸式策略。用于传入一个或多个[ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy)策略值（可变参数），在应用首次布局前统一配置全局避让与默认延伸策略，从API版本26.1.0开始支持。 |
| [expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) | 扩展组件绘制区域至系统避让区域。用于维护存量工程的系统避让区域绘制延伸；新开发或迁移优化时，背景延伸优先使用background()配合ignoresLayoutSafeAreaEdges，滚动裁剪放宽优先使用clipContent()，布局延伸优先使用ignoreLayoutSafeArea()。 |
| [setKeyboardAvoidMode()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11) | 设置软键盘弹出时页面的避让模式。用于控制页面上抬、压缩或不避让。<!--Del--> |
| [safeAreaInset()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset)（系统接口） | 在容器边缘放置操作区并预留组件级避让区域。用于按操作区实际占用尺寸动态预留避让空间，从API版本26.1.0开始支持，仅系统应用可用。<!--DelEnd--> |

> **说明：**
>
> - [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md)具备默认安全区域延伸能力，标题栏与底部工具栏接壤系统栏时背景默认延伸；显式调用expandSafeArea会覆盖默认行为。如需随页面路由切换自动联动状态栏样式与显隐、配置标题栏叠放或页面级旋转，可参见[Navigation沉浸式页面开发](arkts-navigation-page-level-config.md)。
>
> - [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md)具备默认安全区域延伸能力，底部TabBar（页签栏）接壤系统导航区域时背景默认延伸；显式调用expandSafeArea会覆盖默认行为。从API版本26.1.0开始支持BarOverlapMode.SAFE_AREA_PADDING叠放模式。
