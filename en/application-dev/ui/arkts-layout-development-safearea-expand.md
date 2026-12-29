# Safe Area Extension
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @camlostshi-->
<!--Designer: @camlostshi-->
<!--Tester: @Brilliantry_Rui-->
<!--Adviser: @Brilliantry_Rui-->

When developing application pages, ArkUI lays out body text, icons, and interactive components within the safe area by default, automatically avoiding system avoidance areas such as the status bar and bottom navigation area so that content is not obscured and interactions are not interfered with. When a page background, title bar and bottom bar background, video frame, or scrollable content needs to fill the window edges without leaving blank margins around them, you can extend these elements outward from the safe area into the avoidance areas.

For this scenario, ArkUI provides a component-level immersive solution for safe area extension: declaring it on a component as needed takes effect immediately, with no need to listen for avoidance areas and manually calculate or adjust styles in callbacks. The differences in use cases compared with immersive windows are as follows:

| Solution | Applicable Scenarios | Implementation Effects and Features |
| --- | --- | --- |
| Safe Area Extension | The page does not hide the system bars; only the page background, title bar and bottom bar background, video, or scrollable content needs to be extended. | Individual components are extended as needed while the rest of the content retains default avoidance; low integration cost, and the framework automatically re-lays out the page when avoidance information changes. |
| [Immersive Window](../windowmanager/immersive-window-feature.md) | Games, full-screen video playback, and other scenarios that require hiding or customizing the system bars, or globally managing page avoidance on your own. | Content fills the entire window with high window-level control flexibility; you need to listen for avoidance information and maintain the avoidance logic yourself. |

This article describes the implementation principles and key APIs of safe area extension, and provides development guidance for the following typical scenarios:

- [Extending Backgrounds and Video Frames](#extending-backgrounds-and-video-frames): Fill the system bars with a solid color background, image background, or video frame while foreground components keep avoiding them.
- [Component Extension Across Multiple Avoidance Areas](#component-extension-across-multiple-avoidance-areas): Accumulate extensions across multiple layers of system and component-level avoidance areas, and learn about the blocking effect of ordinary padding.
- [Connecting Navigation and Tab Bars to System Bars](#connecting-navigation-and-tab-bars-to-system-bars): Make the background of Navigation, bottom Tabs, or a custom bottom bar blend seamlessly with the system bars.
- [Extending Scrollable Content and Avoiding the First and Last Items](#extending-scrollable-content-and-avoiding-the-first-and-last-items): Let list items pass beneath a semi-transparent title bar, input bar, or dynamic operation area while the first and last items dock accurately.
- [Partial Extension on Multi-Region Pages](#partial-extension-on-multi-region-pages): Extend only a specified region on a split-column or multi-region page while other regions retain default avoidance.
- [Extension and Cutout Avoidance During Screen Rotation](#extension-and-cutout-avoidance-during-screen-rotation): Automatically recalculate boundaries as the window changes during portrait/landscape switching or when cutout avoidance is enabled.

## Basic Concepts

An avoidance area is a region reserved by the page layout for system elements, hardware obstructions, or component edge content. A safe area is the region available for layout after avoidance. Within the same window, a container can also reserve a component-level avoidance area for its child content.

- **System avoidance area**: Provided by the window environment. As shown in Figure 1, when the main window is displayed in full-screen mode, the top is the status bar and the bottom is the navigation area (which may appear as a navigation indicator or three-key navigation). Once cutout avoidance is enabled, the edge where the camera cutout is located also participates in avoidance. You can use [setKeyboardAvoidMode](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11) to set the page avoidance mode when the virtual keyboard is raised; for a configuration example, see [Setting Input Box Avoidance](arkts-common-components-text-input.md#setting-input-box-avoidance).
- **Component-level avoidance area**: Reserved by a container for its child content. When [safeAreaPadding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) is used, child content avoids the reserved space on the corresponding edges by default, and child components that support safe area extension can use that space. If you only need ordinary layout whitespace, use [padding](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#padding). <!--Del-->Starting from API version 26.1.0, system applications can use [safeAreaInset](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset) to place a toolbar or operation area at the edge of a container and reserve a component-level avoidance area for the main content based on the actual occupied size. <!--DelEnd-->
- **Cumulative extension**: When multiple nested containers consecutively reserve component-level avoidance areas, capabilities that support cumulative extension can accumulate across layers along the corresponding direction until a gap is encountered or the window boundary is reached. If the outermost layer is adjacent to a system avoidance area, the system avoidance area also participates in the accumulation.
- **Physical edges and logical edges**: The four edges of a component can be specified by physical direction (such as top, bottom, left, and right), or by logical edges through [LayoutSafeAreaEdge](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12). In RTL (right-to-left) layouts, START and END map to the corresponding physical edges according to the layout direction, while TOP and BOTTOM still correspond to the top and bottom respectively, keeping the extension semantics consistent for left-right mirrored interfaces.

**Figure 1** Window bounds, system avoidance areas, and page safe area

![The top and bottom of the window are system avoidance areas, and page content is laid out by default in the safe area in between](figures/safearea-window.png)

## Implementation Principles

### Rules for Determining the Extension Area

Safe area extension must satisfy certain boundary determination conditions. Extension is determined independently for each edge: when the edge of the target component borders an avoidance area, the two form an adjacency; capabilities that support cumulative extension accumulate layer by layer along that direction until a gap is encountered or the window boundary is reached.

As shown in Figure 2, from outside to inside a container consists of the border ([border](../reference/apis-arkui/arkui-ts/ts-universal-attributes-border.md#border)), ordinary padding, the component-level avoidance area (safeAreaPadding<!--Del--> and safeAreaInset<!--DelEnd-->), and the content area, while the outer margin ([margin](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#margin)) lies outside the component boundary. When a border, ordinary padding, or outer margin forms a gap on an edge, cumulative extension stops in that direction.

<!--Del-->
When safeAreaPadding and safeAreaInset are used simultaneously on the same physical edge of the same container, the larger value between the safeAreaPadding setting and the occupied size of safeAreaInset is taken, and then space is allocated according to the available space along that axis.
<!--DelEnd-->

**Figure 2** Component-level avoidance area in the component box model

![Dashed lines mark the outer margin. The component border and the hatched ordinary padding lie outside the blue component-level avoidance area, and the content area is innermost.](figures/safearea-box-model.png)

In Figure 3, the grandparent container and the parent container each use safeAreaPadding to reserve component-level avoidance areas of equal width on all four edges, and the parent container in the right group has an additional ring of padding (shown with hatching). Both groups enable only top extension; dashed lines retain the original top edge of the target component, and semi-transparent fill marks the newly added area. In the left group, the top avoidance areas border one another in sequence and form continuous adjacency, so the extension can cross both layers of component-level avoidance areas all the way to the top edge of the window; in the right group, the padding separates the two avoidance areas, so the extension stops at the upper edge of the parent container's component-level avoidance area. You can reproduce the effect in [Component Extension Across Multiple Avoidance Areas](#component-extension-across-multiple-avoidance-areas).

**Figure 3** Before-and-after comparison of top extension with and without ordinary padding

![The left group has no gap and the right group has ordinary padding. Each group compares before and after extension. Dashed lines indicate the top edge before extension, and semi-transparent fill indicates the newly added area. The left group extends to the top edge of the window, while the right group stops at the parent container's avoidance area.](figures/safe-area-guide-adjacency.png)

### Drawing Extension and Layout Extension

The following takes a main window in full-screen mode as an example: it first describes the component bounds after default avoidance by ArkUI, and then describes the extension rules for the drawing area and the layout area respectively.

- **Component bounds after default avoidance**

  ArkUI avoids the system avoidance areas at the top and bottom of the window by default. The target component completes its layout within the safe area after avoidance and draws its background within the same bounds.

  **Figure 4** Component bounds under normal layout

  ![The left is a front view and the right is an exploded view. The target component lies between the top and bottom avoidance areas, with the dark blue layout border and the light blue drawing fill overlapping.](figures/safearea-normal-layout.png)

- **Drawing safe area extension**

  Drawing safe area extension only adjusts the visible drawing bounds of a component. The target component and its foreground continue to be laid out within their original bounds, no second layout pass is triggered, and the positions of child nodes and sibling nodes are not affected.

  > **NOTE:**
  >
  > - Both background drawing extension and relaxed scrollable content clipping belong to drawing safe area extension; they do not change the layout bounds of the host component or its sibling components. The background of a scrollable container must be configured for extension separately.
  >
  > - If the target component already borders an avoidance area but blank space remains at the edge, check whether the parent container clips child drawing beyond its bounds by default. For example, [Swiper](../reference/apis-arkui/arkui-ts/ts-container-swiper.md), [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md), and their [TabContent](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md) enable clipping by default; when a child node needs to extend outward, configure [clip](../reference/apis-arkui/arkui-ts/ts-universal-attributes-sharp-clipping.md#clip12) to false as needed. For scrollable containers, prefer their own content clipping capability, and also check the container's default clipping behavior before setting a background. For specific restrictions, see [BackgroundOptions](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20).

  **Figure 5** Component bounds after drawing safe area extension

  ![The front view on the left shows the light blue drawing area expanded while the dark blue layout border remains in place. In the exploded view on the right, the drawing layer is behind the layout layer.](figures/safe-area-guide-layout-drawing.png)

- **Layout safe area extension**

  Layout safe area extension incorporates adjacent, extensible avoidance areas into the layout constraints of the target component in the corresponding direction, so that the target component is re-laid out according to the extended bounds and its child content adjusts accordingly.

  > **NOTE:**
  >
  > - The width, height, and alignment of a component are still constrained by its parent container. When the width or height along the corresponding extension direction is set to [LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15), the component can use the newly added space within the bounds allowed by the parent container's constraints. Width and height are evaluated per axis; extending only the top and bottom mainly affects height and vertical position. Components with fixed width and height retain their original size, while their position may change according to the parent container's alignment.
  >
  > - When you only need to extend a decorative image or media frame, apply layout extension to the corresponding component and keep interactive components such as buttons as sibling components within the safe area. Because events in system avoidance areas may be handled by the system first, interactive components should stay within the safe area; child components inside a scrollable container remain constrained by the container when extending along the scroll direction.
  >
  > - When layout safe area extension is enabled with [LayoutSafeAreaType.SYSTEM](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12), continuously adjacent component-level avoidance areas also participate in the accumulation.

  **Figure 6** Component bounds after layout safe area extension

  ![The front view on the left shows both the dark blue layout border and the light blue drawing fill expanded. In the exploded view on the right, the drawing layer is behind the layout layer.](figures/safearea-layout-extension.png)

The two extension methods are compared below so you can choose based on whether the layout of the component and its child content needs to change:

| Comparison Dimension | Drawing Safe Area Extension | Layout Safe Area Extension |
| --- | --- | --- |
| Scope | Only expands the visible drawing or content clipping area, without changing the original layout size or position and without affecting child nodes or sibling components. | Incorporates adjacent avoidance areas into layout constraints; the component is re-laid out according to the extended bounds and its child content adjusts accordingly. |
| Typical Scenarios | Solid color or image background filling the system bars, semi-transparent bar background extension, and scrollable content showing beneath the system bars or an operation area. | Standalone Video frames, partial images in landscape split-column layouts, and scenarios where an entire subtree needs to be re-laid out according to the extended bounds. |
| Common APIs | [background()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10) ([ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20)), [clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) ([ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14)), [expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea). | [ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) (often used with [LayoutPolicy.matchParent](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#layoutpolicy15)). |
| Key Constraints | Watch out for default clipping by parent containers (such as the clip setting of Swiper, Tabs, and TabContent); the background of a scrollable container must be configured for extension separately. | Width, height, and alignment are still constrained by the parent container; interactive components should remain as sibling components within the safe area so they do not fall into system avoidance areas. |

## API Description

The key APIs for safe area extension are listed below. During development, they can be combined according to the extension method and page scenario.

| API Name | Description |
| --- | --- |
| [background()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#background10) | Sets the component background. Used to extend the drawing of a solid color or custom background into adjacent avoidance areas without changing the host layout. |
| [ignoresLayoutSafeAreaEdges](../reference/apis-arkui/arkui-ts/ts-universal-attributes-background.md#backgroundoptions20) | A BackgroundOptions configuration item that specifies the safe area edges to which the background extends. Used to specify which avoidance edges a custom background or solid color background should extend to. Supported since API version 20. |
| [ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20) | Ignores layout safe areas of the specified types. Used to incorporate adjacent, extensible avoidance areas into component layout constraints. Supported since API version 20. |
| [safeAreaPadding()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14) | Sets the safe area padding of a component. Used to reserve a component-level avoidance area for the child content of a container. |
| [clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) | Sets the content clipping area of a scrollable container. Used with [ContentClipMode.SAFE_AREA](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14) to relax the visible clipping bounds of items in a single scrollable container into adjacent avoidance areas. |
| [UIContext.applyDefaultImmersiveStrategy()](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#applydefaultimmersivestrategy) | Configures the default immersive strategy for safe areas of the application. Accepts an array of [ImmersiveStrategy](../reference/apis-arkui/arkui-ts/ts-appendix-enums.md#immersivestrategy) to uniformly configure global avoidance and default extension policies before the application's first layout. Supported since API version 26.1.0. |
| [expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) | Extends the component drawing area into system avoidance areas. Used to maintain drawing extension into system avoidance areas in existing projects; for new pages, prefer the APIs listed above. |
| [setKeyboardAvoidMode()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11) | Sets the page avoidance mode when the virtual keyboard is raised. Used to control whether the page is shifted up, resized, or does not avoid the keyboard. <!--Del--> |
| [safeAreaInset()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area-sys.md#safeareainset) (system API) | Places an operation area at the edge of a container and reserves a component-level avoidance area. Used to dynamically reserve avoidance space based on the actual occupied size of the operation area. Supported since API version 26.1.0 and available only to system applications. <!--DelEnd--> |

> **NOTE:**
>
> - [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md) provides default safe area extension: when the title bar and bottom toolbar border system bars, their backgrounds extend by default. Explicitly calling expandSafeArea overrides the default behavior. To automatically link status bar style and visibility with page routing, configure title bar stacking, or configure page-level rotation, see [Immersive Page Development with Navigation](arkts-navigation-page-level-config.md).
>
> - [Tabs](../reference/apis-arkui/arkui-ts/ts-container-tabs.md) provides default safe area extension: when the bottom TabBar (tab bar) borders the system navigation area, its background extends by default. Starting from API version 26.1.0, the `BarOverlapMode.SAFE_AREA_PADDING` overlap mode is supported.

## Extending Backgrounds and Video Frames

This section describes how to extend a solid color or custom image background, and how to apply layout extension to a standalone Video frame.

### Setting a Solid Color or Image Background

Solid color and custom image backgrounds usually use drawing safe area extension so they fill the system bars without affecting the positions of foreground buttons. This example uses [Stack](../reference/apis-arkui/arkui-ts/ts-container-stack.md), background, and ignoresLayoutSafeAreaEdges to demonstrate the extension of a solid color background and a custom Image background. The steps are as follows:

1. Copy `entry/src/main/resources/base/media/coast.svg` from the sample project to the same path in your application project.
2. Call background on the Stack that hosts the foreground. When passing a solid color, the background extends toward bordering edges by default. When passing a custom Image builder function, set ignoresLayoutSafeAreaEdges to TOP and BOTTOM. In this example, syncLoad(true) is enabled for the small local image so that the Image content is available when building the background.
3. After running, switch between the solid color and Image background. Both backgrounds fill the top and bottom system bars, while the foreground button stays centered and does not move.

<!-- @[safe_area_expand_background](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Background.ets) -->

```ts
// Switch between a solid color and an image background on the same page, and observe the coverage at the top and bottom edges and the position of the foreground button.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.coast') is located in resources/base/media/coast.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct Background {
  @State usePicture: boolean = false;

  @Builder
  artwork() {
    Column() {
      Image($r('app.media.coast'))
        .syncLoad(true)
        .width('100%')
        .height('100%')
        .objectFit(ImageFit.Cover)
    }
    .width('100%')
    .height('100%')
  }

  @Builder
  foreground() {
    Button(this.usePicture ? $r('app.string.background_picture') : $r('app.string.background_color'))
      .id('background-toggle')
      .onClick(() => {
        this.usePicture = !this.usePicture;
      })
  }

  build() {
    Stack() {
      if (this.usePicture) {
        Stack() {
          this.foreground()
        }
        .width('100%')
        .height('100%')
        // Explicitly specify the edges to which the custom background extends; the foreground continues to be positioned by the Stack's original layout.
        .background(this.artwork(),
          { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] })
      } else {
        Stack() {
          this.foreground()
        }
        .width('100%')
        .height('100%')
        .background('#166A80')
      }
    }
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 7, both the solid color background and the custom image background extend to cover the top status bar and bottom navigation area, while the foreground button remains centered in the safe area.

**Figure 7** Extension effects of a solid color background and a custom image background

| Solid Color Background | Custom Image Background |
| --- | --- |
| ![Solid color covers the top and bottom system bars](figures/safe-area-guide-background-color.jpeg) | ![Image covers the top and bottom system bars while the foreground button remains centered](figures/safe-area-guide-background-picture.jpeg) |

### Extending the Video Frame

A standalone Video is well suited to layout safe area extension: when using expandSafeArea for drawing extension only, the Video display content area does not support expansion, whereas ignoreLayoutSafeArea lets the Video participate in full-height layout while keeping the playback control area as a sibling component within the safe area. This example uses [Video](../reference/apis-arkui/arkui-ts/ts-media-components-video.md), ignoreLayoutSafeArea, and [VideoController](../reference/apis-arkui/arkui-ts/ts-media-components-video.md#videocontroller) to extend the Video frame beneath the system bars to fill the window while the control area remains in avoidance. The steps are as follows:

1. Copy `coast.mp4` from `entry/src/main/resources/rawfile/` in the sample project to your application project and reference it through `$rawfile('coast.mp4')`. The preview image reuses `coast.svg` from the previous example.
2. Set LayoutPolicy.matchParent and ignoreLayoutSafeArea on the standalone Video to extend its layout bounds toward the top and bottom. When using ImageFit.Cover to fill the area, part of the frame is clipped if the aspect ratio of the Video differs from that of the container.
3. Disable the built-in controls and connect play and pause buttons within the safe area through VideoController. After running, the Video extends beneath the system bars, while the control bar stays above the bottom navigation area and responds to taps normally.

<!-- @[safe_area_expand_video_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/VideoArea.ets) -->

```ts
// Extend the video frame into the top and bottom avoidance areas, while the playback button and progress text continue to be laid out within the safe area.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The video and preview image are located in resources/rawfile/coast.mp4 and resources/base/media/coast.svg; copy or replace them with local resources when compiling standalone.
@Entry
@Component
struct VideoArea {
  @State playing: boolean = false;
  @State elapsed: number = 0;
  private player: VideoController = new VideoController();

  build() {
    Stack({ alignContent: Alignment.Bottom }) {
      Video({ src: $rawfile('coast.mp4'), previewUri: $r('app.media.coast'), controller: this.player })
        .width(LayoutPolicy.matchParent)
        .height(LayoutPolicy.matchParent)
        .objectFit(ImageFit.Cover)
        .muted(true)
        .loop(true)
        .controls(false)
        // Extend only the layout bounds of the Video; the playback controls, as a sibling node, continue to avoid the system bars.
        .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
          [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM])
        .onStart(() => {
          this.playing = true;
        })
        .onPause(() => {
          this.playing = false;
        })
        // PlaybackInfo.time is in seconds (s).
        .onUpdate((event) => {
          this.elapsed = event?.time ?? 0;
        })

      Row({ space: 12 }) {
        Text($r('app.string.video_time', Math.floor(this.elapsed)))
          .fontColor('#17364A')
          .id('playback-time')
        Button(this.playing ? $r('app.string.video_pause') : $r('app.string.video_play'))
          .id('playback-toggle')
          .onClick(() => {
            if (this.playing) {
              this.player.pause();
            } else {
              this.player.start();
            }
          })
      }
      .padding(12)
      .backgroundColor('#EDF8FA')
      .borderRadius(12)
      .margin({ bottom: 16 })
    }
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 8, the Video frame covers the top and bottom edges of the window, while the play and pause control area stays above the bottom navigation area.

**Figure 8** Video frame and control area during playback

![The video frame covers the top and bottom edges of the window, and the pause button is above the bottom navigation area](figures/safearea-video.jpeg)

## Component Extension Across Multiple Avoidance Areas

This section describes component extension under a single layer of system avoidance area and cumulative cross-layer extension across multiple component-level avoidance areas in a floating title bar reservation scenario.

### Extending to System Avoidance Areas

When you need to change the layout bounds of a component, you can use ignoreLayoutSafeArea to extend toward system avoidance areas by edge. This example uses Stack, [Column](../reference/apis-arkui/arkui-ts/ts-container-column.md), LayoutPolicy.matchParent, and ignoreLayoutSafeArea to demonstrate basic extension with only a single layer of system avoidance area. The steps are as follows:

1. Place a gradient background Column and a foreground button in the same Stack, and set LayoutPolicy.matchParent for the width and height of the Column.
2. Enable layout safe area extension toward the top and bottom only on the Column (explicitly passing an empty array `[]` for the direction parameter disables layout extension in this example), and let the Stack continue to center the button.
3. After running, toggle the extension state: the gradient background Column covers the top and bottom system avoidance areas, while the vertical position of the foreground button remains stable.

<!-- @[safe_area_expand_system_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/SystemArea.ets) -->

```ts
// Toggle top and bottom extension of the gradient decorative layer and observe the background coverage and the position of the centered button.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
@Entry
@Component
struct SystemArea {
  @State extend: boolean = false;

  build() {
    Stack({ alignContent: Alignment.Center }) {
      Column()
        .width(LayoutPolicy.matchParent)
        .height(LayoutPolicy.matchParent)
        .linearGradient({ angle: 150, colors: [['#1469AE', 0], ['#74E1C5', 1]] })
        // When the direction parameter is omitted, all edges are selected by default. This example passes an explicit empty array to disable layout extension.
        .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
          this.extend ? [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] : [])
      Button(this.extend ? $r('app.string.system_extended') : $r('app.string.system_default'))
        .id('system-toggle')
        .onClick(() => {
          this.extend = !this.extend;
        })
    }
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 9, the left image shows the default layout, where the gradient background Column is confined to the safe area and the top status bar and bottom navigation area are white blank space; in the right image, after top and bottom extension is enabled, the gradient background Column extends to cover the top and bottom system avoidance areas, while the foreground button remains centered without moving.

**Figure 9** Coverage of the gradient background before and after enabling layout safe area extension

| Default Layout | Extended Toward Top and Bottom |
| --- | --- |
| ![Gradient confined to the safe area, with white top and bottom system bars](figures/safe-area-guide-system-default.jpeg) | ![Gradient extended into the top and bottom system bars, with the button remaining centered](figures/safe-area-guide-system-extended.jpeg) |

### Floating Title Bar Reservation and Cross-Layer Extension

When a page needs to reserve a component-level avoidance area for a floating title bar or toolbar, you can add safeAreaPadding on outer containers; when the avoidance areas of each layer form continuous adjacency, the extension can accumulate layer by layer. This example uses nested Stacks, safeAreaPadding, and ignoreLayoutSafeArea to compare the extension bounds when avoidance areas are continuously adjacent with those when they are separated by ordinary padding. The steps are as follows:

1. Set safeAreaPadding of 36 vp and 32 vp on the top of the outer and inner Stacks respectively ([vp](../reference/apis-arkui/arkui-ts/ts-pixel-units.md#basic-pixel-units) is a screen-density-dependent pixel unit), and extend only the inner blue decorative strip toward the top, while text and buttons retain default avoidance.
2. In the initial state, the two layers of component-level avoidance areas and the top system avoidance area form continuous adjacency, so the blue decorative strip passes through all three areas in sequence up to the top edge of the window.
3. Tap the button to add 24 vp of ordinary top padding to the inner Stack; the continuous adjacency is broken, so the blue decorative strip stops at the upper edge of the inner avoidance area and the outer avoidance areas become visible again.

<!-- @[safe_area_expand_adjacent_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/AdjacentArea.ets) -->

```ts
// Toggle the parent container's ordinary padding and observe how top extension accumulates along continuously adjacent avoidance areas.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
const ORDINARY_GAP: number = 24;

@Entry
@Component
struct AdjacentArea {
  @State addGap: boolean = false;

  build() {
    Stack({ alignContent: Alignment.Top }) {
      Stack({ alignContent: Alignment.Top }) {
        Column()
          .id('extended-strip')
          .width(LayoutPolicy.matchParent)
          .height(92)
          .backgroundColor('#8BCDE4')
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.TOP])

        Column({ space: 12 }) {
          Text($r('app.string.adjacent_title'))
            .fontSize(22)
            .fontWeight(FontWeight.Medium)
          Button(this.addGap ? $r('app.string.remove_gap') : $r('app.string.add_gap'))
            .id('toggle-gap')
            .onClick(() => {
              this.addGap = !this.addGap;
            })
        }
        .width('100%')
        .height(LayoutPolicy.matchParent)
        .justifyContent(FlexAlign.Center)
      }
      .width(LayoutPolicy.matchParent)
      .height(LayoutPolicy.matchParent)
      // Ordinary padding forms a gap at the top, breaking continuous adjacency with the outer avoidance area.
      .padding({ top: this.addGap ? ORDINARY_GAP : 0 })
      .safeAreaPadding({ top: 32 })
      .backgroundColor('#F1D7A5')
    }
    .width('100%')
    .height('100%')
    .safeAreaPadding({ top: 36 })
    .backgroundColor('#D3E5DF')
  }
}
```

As shown in Figure 10, in the left image the two layers of component-level avoidance areas are continuously adjacent to the system avoidance area, so the blue decorative strip extends across layers to the top edge of the window; in the right image, after ordinary top padding is added to form a gap, the blue decorative strip stops at the upper edge of the inner avoidance area and the top status bar shows blank space again.

**Figure 10** Comparison of continuous component-level avoidance areas with inserted ordinary padding

| Continuous Avoidance Areas | Ordinary Padding Added |
| --- | --- |
| ![Blue decorative strip extends into the top status bar](figures/safearea-adjacent.jpeg) | ![Blue decorative strip stops at the inner avoidance area, leaving the top status bar blank](figures/safearea-separated.jpeg) |

## Connecting Navigation and Tab Bars to System Bars

This section presents three examples: connecting Navigation to system bars, connecting bottom Tabs to system bars, and connecting a custom bottom tab bar to system bars. All three examples share `trail_map.svg` and `coast.svg`; copy them from the `entry/src/main/resources/base/media/` directory of the sample project to the same directory in your application project.

### Connecting Navigation to System Bars

This example uses Navigation and [toolbarConfiguration](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10) so that the bottom toolbar background blends seamlessly with the system navigation area by default.

After you manage the title bar and bottom toolbar through Navigation and configure background colors for both, when the bottom toolbar borders the system navigation area, its background can extend by default while the "Save Route" button remains in the safe area. If the body content also needs to extend its layout outward, you must hide the corresponding title bar or toolbar, or set it to [BarStyle.STACK](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12), subject to the constraints of [Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12). If expandSafeArea is explicitly called on Navigation, the explicit parameters override the default extension behavior. To further configure page-level status bar style and visibility linkage, title bar stacking (such as BarStyle.SAFE_AREA_PADDING), and single-page rotation in Navigation page routing, see [Immersive Page Development with Navigation](arkts-navigation-page-level-config.md).

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

```ts
// Provide a favorite action through Navigation's bottom toolbar, and observe how the toolbar background blends with the system navigation area.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.trail_map') is located in resources/base/media/trail_map.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct NavigationBars {
  @State saved: boolean = false;

  build() {
    Navigation() {
      Column({ space: 14 }) {
        Image($r('app.media.trail_map'))
          .width('100%')
          .height(270)
          .objectFit(ImageFit.Cover)
          .borderRadius(16)
          .id('navigation-map')

        Text($r('app.string.north_lookout'))
          .fontSize(28)
          .fontWeight(FontWeight.Bold)
          .fontColor('#153637')
        Text($r('app.string.route_stats'))
          .fontSize(15)
          .fontColor('#396261')
        Text($r('app.string.route_intro'))
          .fontSize(16)
          .fontColor('#425A57')
      }
      .alignItems(HorizontalAlign.Start)
      .padding(20)
      .width('100%')
    }
    .title($r('app.string.coastal_reserve'), { backgroundColor: '#B4DED5' })
    .titleMode(NavigationTitleMode.Mini)
    // When the bottom toolbar borders the system navigation area, the bar background can extend by default.
    .toolbarConfiguration([{
      value: this.saved ? $r('app.string.saved') : $r('app.string.save_route'),
      action: () => {
        this.saved = !this.saved;
      }
    }], { backgroundColor: '#90C9BB' })
    .backgroundColor('#F5F0E4')
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 11, the green bottom toolbar background has extended into the system navigation area, while the toolbar text and icons remain above the navigation buttons.

**Figure 11** Connection between Navigation's bottom toolbar and the system navigation area

![Green toolbar background extends into the bottom system navigation area, with toolbar text above the navigation buttons](figures/safe-area-guide-navigation.jpeg)

### Connecting Bottom Tabs to System Bars

This example uses Tabs and [barBackgroundColor](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barbackgroundcolor10) so that the bottom TabBar background blends seamlessly with the system navigation area by default.

Use [BarPosition.End](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barposition) to place the TabBar at the bottom and set its background color through barBackgroundColor. When the bottom edge of the TabBar borders the system navigation area, the TabBar background can extend downward while the TabBar text stays above the system navigation area. Starting from API version 14, when you use [barHeight](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barheight) to set a fixed bar height, you can combine it with safeAreaPadding to extend the bottom safe area; in this case, the bottom of safeAreaPadding should be omitted or set to 0. If page content needs to extend beneath the TabBar, configure the overlap mode through [barOverlap](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#baroverlap10) and check the default clip settings of Tabs and TabContent. Starting from API version 26.1.0, `BarOverlapMode.SAFE_AREA_PADDING` can make the area occupied by the TabBar a component-level avoidance area for TabContent. If expandSafeArea is explicitly called on Tabs, the explicit parameters override the default extension behavior.

<!-- @[safe_area_expand_tabs_area](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/TabsArea.ets) -->

```ts
// Switch between routes and favorites using bottom Tabs, and observe how the tab bar background extends into the system navigation area.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.coast') is located in resources/base/media/coast.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct TabsArea {
  @Builder
  route(title: ResourceStr, detail: ResourceStr) {
    Column({ space: 14 }) {
      Image($r('app.media.coast'))
        .width('100%')
        .height(260)
        .objectFit(ImageFit.Cover)
        .borderRadius(16)
      Text(title)
        .fontSize(28)
        .fontWeight(FontWeight.Bold)
        .fontColor('#173D3C')
      Text(detail)
        .fontSize(15)
        .fontColor('#365B57')
    }
    .alignItems(HorizontalAlign.Start)
    .padding(20)
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F0E4')
  }

  build() {
    Tabs({ barPosition: BarPosition.End }) {
      TabContent() {
        this.route($r('app.string.explore_coast'), $r('app.string.boardwalk_routes'))
      }
      .tabBar($r('app.string.explore'))

      TabContent() {
        this.route($r('app.string.your_saved_routes'), $r('app.string.saved_lookout'))
      }
      .tabBar($r('app.string.saved'))
    }
    .id('route-tabs')
    // The tab bar background can extend into the adjacent bottom avoidance area, while tab text continues to avoid the system navigation area.
    .barBackgroundColor('#90C9BB')
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 12, the green background of the bottom TabBar has extended into the bottom system navigation area, while the TabBar text stays above the navigation buttons.

**Figure 12** Background extension of the bottom TabBar

![The bottom TabBar of the routes page uses a green background, with TabBar text remaining above the system navigation area](figures/safe-area-guide-tabs.jpeg)

### Connecting a Custom Bottom Tab Bar to System Bars

This example uses [Row](../reference/apis-arkui/arkui-ts/ts-container-row.md) and background (ignoresLayoutSafeAreaEdges) to extend the background of a custom bottom tab bar.

When you use a Row to build a custom bottom tab bar, make the bottom edge of the Row border the bottom system avoidance area, and specify LayoutSafeAreaEdge.BOTTOM through background so that the Row background extends to the bottom edge of the window while the tab buttons continue to be laid out within the safe area.

<!-- @[safe_area_expand_custom_tabs](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/CustomTabs.ets) -->

```ts
// Stack the content and a custom bottom tab bar so that the tab bar background extends to the bottom edge of the window.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.trail_map') is located in resources/base/media/trail_map.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct CustomTabs {
  @State showSaved: boolean = false;

  @Builder
  tab(title: ResourceStr, savedTab: boolean) {
    Button(title)
      .id(savedTab ? 'custom-saved' : 'custom-explore')
      .width(108)
      .fontColor(this.showSaved === savedTab ? Color.White : '#123D38')
      .backgroundColor(this.showSaved === savedTab ? '#1E635A' : '#C4E6DD')
      .onClick(() => {
        this.showSaved = savedTab;
      })
  }

  build() {
    Column() {
      Column({ space: 14 }) {
        Image($r('app.media.trail_map'))
          .width('100%')
          .height(265)
          .objectFit(ImageFit.Cover)
          .borderRadius(16)
        Text(!this.showSaved ? $r('app.string.explore_routes') : $r('app.string.saved_routes'))
          .fontSize(28)
          .fontWeight(FontWeight.Bold)
          .fontColor('#173D3C')
        Text(!this.showSaved ? $r('app.string.coastal_reserve') : $r('app.string.saved_lookout'))
          .fontSize(15)
          .fontColor('#365B57')
      }
      .alignItems(HorizontalAlign.Start)
      .width('100%')
      .layoutWeight(1)
      .padding(20)

      Row({ space: 16 }) {
        this.tab($r('app.string.explore'), false)
        this.tab($r('app.string.saved'), true)
      }
      .width('100%')
      .height(68)
      .justifyContent(FlexAlign.Center)
      // Limit the Row background extension direction to the bottom; tab buttons continue to be positioned by the Row's original layout.
      .background('#90C9BB', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#F5F0E4')
  }
}
```

As shown in Figure 13, the background of the custom bottom tab bar built with Row extends into the bottom navigation area, while the tab buttons continue to be laid out normally within the safe area.

**Figure 13** Background extension of a custom tab bar

![The Saved tab is selected, and the green bar background extends into the bottom navigation area](figures/safearea-custom-tabs.jpeg)

## Extending Scrollable Content and Avoiding the First and Last Items

This section describes how to control the scroll clipping bounds of a single List, how to uniformly set a default clipping policy for multiple Lists, and how to avoid a bottom operation area whose height changes dynamically.

### Controlling the Scroll Clipping Area of a Single List

Chat or list pages often have a semi-transparent top title bar and bottom input bar. This example uses Stack, safeAreaPadding, [List](../reference/apis-arkui/arkui-ts/ts-container-list.md), and clipContent (ContentClipMode.SAFE_AREA) to relax the visible clipping bounds of items in a single List, so that scrolling items remain visible when passing beneath the title bar, input bar, and system bars, while the List itself is still laid out within the safe area and ensures that the first and last items dock completely.

Place the List in an inner Stack and reserve space for the title bar and input bar through top and bottom safeAreaPadding. Put the title bar and input bar in the same Column, and overlay that Column above the List through an outer Stack. Extend the semi-transparent backgrounds of the title bar and input bar toward the top and bottom respectively through background, while the controls inside them continue to be laid out within the safe area. Set [hitTestBehavior](../reference/apis-arkui/arkui-ts/ts-universal-attributes-hit-test-behavior.md#hittestbehavior) of the Column to HitTestMode.Transparent so that the List receives scroll events.

<!-- @[safe_area_expand_rolling](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rolling.ets) -->

```ts
// Extend the backgrounds of the title bar and input bar to the window edges, then toggle the list clipping bounds to observe messages at the top and bottom.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
interface TrailMessage {
  id: number;
  text: ResourceStr;
  mine: boolean;
}

@Entry
@Component
struct Rolling {
  @State extended: boolean = false;
  @State draft: string = '';
  @State messages: TrailMessage[] = [
    { id: 1, text: $r('app.string.chat_message_01'), mine: false },
    { id: 2, text: $r('app.string.chat_message_02'), mine: true },
    { id: 3, text: $r('app.string.chat_message_03'), mine: false },
    { id: 4, text: $r('app.string.chat_message_04'), mine: true },
    { id: 5, text: $r('app.string.chat_message_05'), mine: false },
    { id: 6, text: $r('app.string.chat_message_06'), mine: true },
    { id: 7, text: $r('app.string.chat_message_07'), mine: false },
    { id: 8, text: $r('app.string.chat_message_08'), mine: true },
    { id: 9, text: $r('app.string.chat_message_09'), mine: false },
    { id: 10, text: $r('app.string.chat_message_10'), mine: true },
    { id: 11, text: $r('app.string.chat_message_11'), mine: false },
    { id: 12, text: $r('app.string.chat_message_12'), mine: true },
    { id: 13, text: $r('app.string.chat_message_13'), mine: false },
    { id: 14, text: $r('app.string.chat_message_14'), mine: true },
    { id: 15, text: $r('app.string.chat_message_15'), mine: false },
    { id: 16, text: $r('app.string.chat_message_16'), mine: true }
  ];

  private send(): void {
    const text = this.draft.trim();
    if (text.length > 0) {
      this.messages = [...this.messages, { id: this.messages.length + 1, text: text, mine: true }];
      this.draft = '';
    }
  }

  build() {
    Stack() {
      Stack() {
        List({ space: 10 }) {
          ForEach(this.messages, (message: TrailMessage) => {
            ListItem() {
              Row({ space: 8 }) {
                if (!message.mine) {
                  Text($r('app.string.avatar_initial'))
                    .width(30)
                    .height(30)
                    .textAlign(TextAlign.Center)
                    .borderRadius(15)
                    .backgroundColor('#367779')
                    .fontColor(Color.White)
                }
                Text(message.text)
                  .fontSize(15)
                  .fontColor('#173D45')
                  .constraintSize({ maxWidth: '76%' })
                  .padding({ left: 12, right: 12, top: 15, bottom: 15 })
                  .backgroundColor(message.mine ? '#B8E2D7' : '#FFFFFF')
                  .borderRadius(14)
              }
              .width('100%')
              .padding({ left: 14, right: 14 })
              .justifyContent(message.mine ? FlexAlign.End : FlexAlign.Start)
            }
          }, (message: TrailMessage) => message.id.toString())
        }
        .width('100%')
        .height('100%')
        .id('chat-list')
        // Toggle the visible bounds of items; the List layout bounds and first/last item docking positions remain unchanged.
        .clipContent(this.extended ? ContentClipMode.SAFE_AREA : ContentClipMode.CONTENT_ONLY)
      }
      .width('100%')
      .height('100%')
      .safeAreaPadding({ top: 62, bottom: 60 })

      Column() {
        Row({ space: 10 }) {
          Text($r('app.string.avatar_initial'))
            .width(38)
            .height(38)
            .textAlign(TextAlign.Center)
            .borderRadius(19)
            .backgroundColor('#367779')
            .fontColor(Color.White)
          Column({ space: 2 }) {
            Text($r('app.string.contact_name'))
              .fontSize(19)
              .fontWeight(FontWeight.Medium)
              .fontColor('#173D45')
            Text($r('app.string.conversation_title'))
              .fontSize(12)
              .fontColor('#3C6264')
          }
          .alignItems(HorizontalAlign.Start)
          .layoutWeight(1)
          Button(this.extended ? $r('app.string.clip_extended') : $r('app.string.clip_default'))
            .id('clip-toggle')
            .height(32)
            .fontSize(12)
            .backgroundColor('#256B64')
            .onClick(() => {
              this.extended = !this.extended;
            })
        }
        .width('100%')
        .height(62)
        .id('chat-header')
        .padding({ left: 14, right: 14 })
        // Extend only the background; the title and clipping button continue to be laid out within the safe area.
        .background('#BDEAF6F5', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.TOP] })

        Blank()

        Row({ space: 8 }) {
          TextInput({ text: this.draft, placeholder: $r('app.string.message_hint') })
            .layoutWeight(1)
            .height(38)
            .onChange((value: string) => {
              this.draft = value;
            })
          Button($r('app.string.send_message')).height(36).backgroundColor('#256B64').onClick(() => this.send())
        }
        .width('100%')
        .height(60)
        .id('chat-input-bar')
        .padding({ left: 14, right: 14 })
        .background('#BDEAF6F5', { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.BOTTOM] })
      }
      .width('100%')
      .height('100%')
      .hitTestBehavior(HitTestMode.Transparent)
    }
    .width('100%')
    .height('100%')
    .background('#D9EAE9')
  }
}
```

First scroll the List to the middle, then toggle the clipping mode at the same scroll position. In Figure 14, the backgrounds of both the title bar and the input bar extend to the window edges. The left image uses ContentClipMode.CONTENT_ONLY, where messages are clipped at the lower edge of the title bar and the upper edge of the input bar. The right image uses ContentClipMode.SAFE_AREA, where messages can show through beneath the semi-transparent title bar and bottom input bar, pass through the system avoidance areas, and remain visible all the way to the top and bottom edges of the window. When scrolled to the first or last item, messages still dock according to the layout bounds of the safe area.

**Figure 14** Comparison of chat message clipping at the same scroll position

| ContentClipMode.CONTENT_ONLY | ContentClipMode.SAFE_AREA |
| --- | --- |
| ![Semi-transparent backgrounds of the title bar and input bar extend to the window edges, and messages are clipped at the lower edge of the title bar and the upper edge of the input bar](figures/safe-area-guide-scroll-content-only.jpeg) | ![Title bar and input bar stay in the same position, and messages showing through the semi-transparent backgrounds are visible up to the top and bottom edges of the window](figures/safe-area-guide-scroll-safe-area.jpeg) |

### Setting a Unified Default Clipping Policy for Multiple Lists

Starting from API version 26.1.0, if multiple Lists in an application need to uniformly adopt safe area clipping, you can call UIContext.applyDefaultImmersiveStrategy before the first layout to configure the default policy uniformly. This example uses UIContext.applyDefaultImmersiveStrategy and ImmersiveStrategy.LIST_EXPAND_SAFE_AREA to enable a default clipping policy for multiple Lists in the application; when an individual List explicitly sets a specific clipContent value, that List's setting takes precedence. The steps are as follows:

1. Arrange three vertically scrolling Lists horizontally in the same Row. Set top and bottom safeAreaPadding on the Stack that wraps the Row so that its component-level avoidance areas border the top and bottom system avoidance areas respectively. All three columns of Lists use the application's default clipping behavior.
2. Open "List Default Strategy" from the sample home page. When you tap "Restart and Enable Safe Area Clipping", the sample restarts the application through [ApplicationContext.restartApp](../reference/apis-ability-kit/js-apis-inner-application-applicationContext.md#applicationcontextrestartapp12) and launches StrategyAbility. StrategyAbility is located at `entry/src/main/ets/abilities/StrategyAbility.ets` in the sample project and must be declared under `abilities` in `module.json5`. In `onCreate`, it writes a Boolean value to `useImmersiveStrategy` in AppStorage based on the `strategy` parameter of `want.parameters` (writing true when the value is `on`), and in `onWindowStageCreate` it loads `scenes/Strategy`, where the page applies the strategy in `aboutToAppear`.
3. After reopening, the three columns of Lists display from the same initial scroll position. Compare the visible range of the three columns within the top and bottom reserved areas in Figure 15. Tap "Restart and Restore Default Clipping" to return to the original effect.

<!-- @[safe_area_expand_strategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Strategy.ets) -->

```ts
// Let three columns of Lists use the application's default clipping policy, and compare how they appear in the top and bottom avoidance areas after a restart.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
import { LengthMetrics } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

@Entry
@Component
struct Strategy {
  @StorageProp('useImmersiveStrategy') useStrategy: boolean = false;
  @State restarting: boolean = false;
  private columns: number[] = [0, 1, 2];
  private scrollers: Scroller[] = [new Scroller(), new Scroller(), new Scroller()];
  private colors: string[] = ['#B9DED4', '#C8DBF4', '#EADBC3'];
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20];

  aboutToAppear(): void {
    // Set the default policy before the application's first layout. When an individual List explicitly sets a specific clipContent value, that component's setting takes precedence.
    if (this.useStrategy) {
      this.getUIContext().applyDefaultImmersiveStrategy(ImmersiveStrategy.LIST_EXPAND_SAFE_AREA);
    }
  }

  private restartWithStrategy(): void {
    const context = this.getUIContext().getHostContext();
    if (!context) {
      return;
    }
    this.restarting = true;
    try {
      // The default policy takes effect only before the first layout. Restart and hand the mode for the next launch to StrategyAbility.
      context.getApplicationContext().restartApp({
        abilityName: 'StrategyAbility',
        parameters: { strategy: this.useStrategy ? 'off' : 'on' }
      });
    } catch (error) {
      this.restarting = false;
      hilog.error(0xF811, '[Sample_SafeAreaExpand]', 'Unable to restart: %{public}s', (error as Error).message);
      this.getUIContext().getPromptAction().showToast({ message: $r('app.string.strategy_restart_failed') });
    }
  }

  @Builder
  routeList(column: number) {
    List({ scroller: this.scrollers[column], space: 4 }) {
      ForEach(this.rows, (row: number) => {
        ListItem() {
          Text($r('app.string.trail_number', column * this.rows.length + row))
            .width('100%')
            .height(55)
            .textAlign(TextAlign.Center)
            .fontColor('#173D45')
            .backgroundColor(row % 2 === 0 ? this.colors[column] : '#F7FAF9')
        }
      }, (row: number) => row.toString())
    }
    .layoutWeight(1)
    .height('100%')
    .id(`strategy-list-${column}`)
    .scrollBar(BarState.Off)
    .onAppear(() => this.scrollers[column].scrollToIndex(4, false, ScrollAlign.START, {
      extraOffset: LengthMetrics.vp(37)
    }))
  }

  build() {
    Stack({ alignContent: Alignment.Top }) {
      Stack() {
        Row({ space: 6 }) {
          ForEach(this.columns, (column: number) => {
            this.routeList(column)
          }, (column: number) => column.toString())
        }
        .width('100%')
        .height('100%')
        .padding({ left: 8, right: 8 })
      }
      .width('100%')
      .height('100%')
      .safeAreaPadding({ top: 64, bottom: 32 })

      Button(this.useStrategy ? $r('app.string.strategy_restart_off') : $r('app.string.strategy_restart_on'))
        .id('strategy-toggle')
        .height(36)
        .constraintSize({ minWidth: 208 })
        .margin({ top: 8 })
        .backgroundColor('#256B64')
        .enabled(!this.restarting)
        .onClick(() => this.restartWithStrategy())
    }
    .width('100%')
    .height('100%')
    .background('#E8F0F2')
  }
}
```

As shown in Figure 15, the left image uses the component default clipping behavior, where the items of the three Lists are clipped at the top and bottom content area boundaries; in the right image, after the application's default safe area clipping policy is enabled, the items of all three Lists extend into the top and bottom reserved areas.

**Figure 15** Comparison of three columns of Lists before and after applying the default clipping policy

| Component Default Behavior | Application List Safe Area Clipping Policy Applied |
| --- | --- |
| ![Items of all three Lists are uniformly clipped at the top and bottom content area boundaries](figures/safe-area-guide-strategy-off.jpeg) | ![After the application's default policy is enabled, items of all three Lists can display in the top and bottom reserved areas](figures/safe-area-guide-strategy-on.jpeg) |

<!--RP1-->
### Bottom Operation Area with a Dynamically Changing Avoidance Height

Starting from API version 26.1.0, system applications can use safeAreaInset to make a bottom operation area dynamically occupy avoidance space based on its own content height. The following example uses safeAreaInset, [Scroll](../reference/apis-arkui/arkui-ts/ts-container-scroll.md), and clipContent (ContentClipMode.SAFE_AREA) so that when the operation area expands or collapses, Scroll automatically adjusts its bottom avoidance area according to the actual height of the operation area.

Running this example requires building with a system SDK that contains this API and running it signed as a system application. The steps are as follows:

1. Set `safeAreaInset({ bottom: ... })` on the host Stack so that the host Stack manages the bottom operation area, and Scroll uses the layout space remaining after subtracting the operation area.
2. Set the clipping mode of Scroll to ContentClipMode.SAFE_AREA. During scrolling, the operation area stays fixed and content can pass beneath the semi-transparent operation area.
3. Collapse the operation area and scroll to the last item. Expand the route details and then scroll to the bottom again. When the operation area grows taller, the bottom layout edge of Scroll moves up, and the lower edge of the last item stops at the new bottom layout edge.

> **NOTE:**
>
> - For the allocation rule when safeAreaPadding and safeAreaInset are used simultaneously on the same physical edge of the same container, see [Rules for Determining the Extension Area](#rules-for-determining-the-extension-area); across containers, continuously adjacent avoidance areas can still accumulate along the same direction.
>
> - If a non-system application needs to achieve the same dynamic-height avoidance effect, it can overlay a bottom operation area in an outer Stack, listen for the actual height of the operation area through [onAreaChange](../reference/apis-arkui/arkui-ts/ts-universal-component-area-change-event.md#onareachange), and update the safeAreaPadding of the inner Stack accordingly.

<!-- @[safe_area_expand_inset](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/inset/src/main/ets/scenes/Inset.ets) -->

```ts
// Expand or collapse the bottom operation area and observe how the height it occupies affects the layout and display bounds of Scroll.
// System application example; requires building with a system SDK that declares safeAreaInset.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
@Entry
@Component
struct Inset {
  @State showNote: boolean = false;
  private rows: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18];

  @Builder
  actions() {
    Column({ space: 8 }) {
      Button(this.showNote ? $r('app.string.hide_route_details') : $r('app.string.show_route_details'))
        .id('toggle-details')
        .onClick(() => {
          this.showNote = !this.showNote;
        })
      if (this.showNote) {
        Text($r('app.string.route_distance'))
          .fontColor('#17364A')
      }
    }
    .width('100%')
    .padding({ top: 8, bottom: 8 })
    .backgroundColor('#B3DEF3F9')
  }

  build() {
    Stack() {
      Scroll() {
        Column({ space: 10 }) {
          ForEach(this.rows, (item: number) => {
            Text($r('app.string.trail_number', item))
              .width('100%')
              .height(50)
              .padding({ left: 16 })
              .backgroundColor('#DDEBFF')
          }, (item: number) => item.toString())
        }
        .width('100%')
      }
      .width(LayoutPolicy.matchParent)
      .height(LayoutPolicy.matchParent)
      .id('inset-scroll')
      .clipContent(ContentClipMode.SAFE_AREA)
    }
    .width('100%')
    .height('100%')
    // Dynamically reserve the bottom avoidance area based on the actual height occupied by the operation area.
    .safeAreaInset({ bottom: { content: () => { this.actions(); } } })
  }
}
```

As shown in Figure 16, both images scroll to the bottom to compare the position of the last item with the upper edge of the bottom operation area: in the left image, when the operation area is collapsed, the last item stops above the area where the button is located; in the right image, after the route details are expanded, the operation area grows taller, the bottom layout edge of Scroll moves up accordingly, and the lower edge of the last item stops at the new bottom layout edge.

**Figure 16** Comparison of scrolling to the bottom with the dynamic edge operation area collapsed and expanded

| Scrolled to Bottom After Collapse | Scrolled to Bottom After Expansion |
| --- | --- |
| ![Bottom operation area collapsed and scrolled to the bottom; the last item stops above the button area](figures/safearea-inset-closed.jpeg) | ![Route details expanded and scrolled to the bottom; the last item moves up along with the upper edge of the operation area](figures/safe-area-guide-inset.jpeg) |
<!--RP1End-->

## Partial Extension on Multi-Region Pages

When a page consists of multiple regions with different visual characteristics (such as two left and right regions in landscape mode, or a top and bottom page with different colors for text and images), you usually do not need to extend the entire page uniformly. Instead, extend only the local region that needs to fill the edges by edge, and keep default avoidance in the other regions. This example reuses `trail_map.svg` from above and uses Row, Stack, [Image](../reference/apis-arkui/arkui-ts/ts-basic-components-image.md), and ignoreLayoutSafeArea to demonstrate extending only the left Image to the top and bottom window edges on a landscape route detail page.

The landscape route detail page displays the Image on the left and route descriptions on the right at the same time. Apply ignoreLayoutSafeArea only to the Image on the left, keep the place-name label as a sibling component of the Image within the left safe area, and let the text and buttons on the right continue to avoid the system bars under normal Row layout. When toggling the Image extension state in landscape mode, only the left Image extends to the top and bottom window edges, and the content on the right remains unchanged.

<!-- @[safe_area_expand_columns](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Columns.ets) -->

```ts
// Toggle extension of the left-column route map on a landscape split-column page and observe the positions of text and buttons in the right column.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.trail_map') is located in resources/base/media/trail_map.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct Columns {
  @State extended: boolean = false;
  @State saved: boolean = false;

  build() {
    Row() {
      Stack({ alignContent: Alignment.TopStart }) {
        Image($r('app.media.trail_map'))
          .width(LayoutPolicy.matchParent)
          .height(LayoutPolicy.matchParent)
          .objectFit(ImageFit.Cover)
          .id('route-map')
          // When the direction parameter is omitted, all edges are selected by default. This example passes an explicit empty array to disable layout extension.
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM],
            this.extended ? [LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM] : [])
        Text($r('app.string.coastal_reserve'))
          .fontSize(14)
          .fontWeight(FontWeight.Medium)
          .fontColor('#1C4C46')
          .padding(10)
          .backgroundColor('#EBF5EF')
          .borderRadius(8)
          .margin(14)
      }
      .layoutWeight(3)
      .height('100%')

      Column({ space: 12 }) {
        Text($r('app.string.route_details'))
          .fontSize(12)
          .fontColor('#436A62')
        Text($r('app.string.north_lookout'))
          .fontSize(27)
          .fontWeight(FontWeight.Bold)
          .fontColor('#173D3C')
        Text($r('app.string.column_route_stats'))
          .fontSize(15)
          .fontColor('#365B57')
        Text($r('app.string.column_route_intro'))
          .fontSize(15)
          .fontColor('#435A54')
        Button(this.saved ? $r('app.string.route_saved') : $r('app.string.save_route'))
          .id('save-route')
          .backgroundColor('#256B64')
          .onClick(() => {
            this.saved = !this.saved;
          })
        Button(this.extended ? $r('app.string.map_extended') : $r('app.string.map_safe'))
          .id('map-toggle')
          .backgroundColor('#D1E9E0')
          .fontColor('#173D3C')
          .onClick(() => {
            this.extended = !this.extended;
          })
      }
      .layoutWeight(2)
      .height('100%')
      .padding(20)
      .alignItems(HorizontalAlign.Start)
      .justifyContent(FlexAlign.Center)
      .backgroundColor('#F5F0E4')
    }
    .width('100%')
    .height('100%')
  }
}
```

As shown in Figure 17, in the left image the map on the left is confined between the top and bottom system bars; in the right image only the left map extends to the top and bottom window edges, while the route descriptions and buttons on the right continue to avoid them.

**Figure 17** Partial extension of the map area on a landscape route page

| Map Laid Out Within the Safe Area | Map Extended to the Top and Bottom Window Edges |
| --- | --- |
| ![Left map lies between the top and bottom system bars, with route details shown on the right](figures/safearea-map-default.jpeg) | ![Left map extends into the top and bottom system bars, while route descriptions and buttons on the right remain in avoidance](figures/safe-area-guide-columns.jpeg) |

## Extension and Cutout Avoidance During Screen Rotation

Screen rotation, folding and unfolding, or window form changes all alter the system avoidance areas and cutout positions around the window. As long as a component has extension configured for the corresponding edges, ArkUI automatically recalculates its layout and drawing bounds as the avoidance areas change, so there is no need to manually maintain the width and height of avoidance areas. The following uses portrait/landscape rotation and camera cutout avoidance as examples: after rotation and cutout avoidance are enabled, the background Image continues to extend toward bordering edges, and the route card is re-laid out according to the new safe area with its content area width and height updated. This example reuses `trail_map.svg` from above and uses `module.json5` configuration and background (LayoutSafeAreaEdge.ALL).

- To allow the window to rotate automatically, set the `orientation` of the corresponding UIAbility under `module.abilities` in `module.json5` to `auto_rotation`. For valid values, see [Startup Orientation Configuration](../quick-start/module-configuration-file.md#abilities).
- To enable cutout avoidance, add `{ "name": "avoid_cutout", "value": "true" }` to `module.metadata`. For configuration rules, see [Safe Area](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md).

The actual avoidance area depends on the device form and window state. Because avoidance behavior involves rotation sensors and physical camera cutouts, it is recommended that you verify it on a target physical device.

<!-- @[safe_area_expand_rotation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/Rotation.ets) -->

```ts
// Rotate the window and compare the coverage of the route background, card position, and content area size in the two orientations.
// The $r('app.string.*') resources in this example are located in resources/base/element/string.json; copy or replace them with display text when compiling standalone.
// The image resource $r('app.media.trail_map') is located in resources/base/media/trail_map.svg; copy or replace it with a local image when compiling standalone.
@Entry
@Component
struct Rotation {
  @State viewportWidth: number = 0;
  @State viewportHeight: number = 0;
  @State saved: boolean = false;

  @Builder
  map() {
    Image($r('app.media.trail_map'))
      .syncLoad(true)
      .width('100%')
      .height('100%')
      .objectFit(ImageFit.Cover)
  }

  build() {
    Stack({ alignContent: Alignment.BottomStart }) {
      Column({ space: 8 }) {
        Text($r('app.string.north_lookout'))
          .fontSize(25)
          .fontWeight(FontWeight.Bold)
          .fontColor('#183B39')
        Text($r('app.string.window_content', this.viewportWidth, this.viewportHeight))
          .fontSize(14)
          .fontColor('#335D58')
          .id('window-size')
        Button(this.saved ? $r('app.string.route_saved') : $r('app.string.save_route'))
          .backgroundColor('#256B64')
          .onClick(() => {
            this.saved = !this.saved;
          })
      }
      .alignItems(HorizontalAlign.Start)
      .padding(16)
      .margin(16)
      .borderRadius(14)
      .backgroundColor('#F7F3E8')
    }
    .width('100%')
    .height('100%')
    // The background covers bordering edges as the window changes, while the route card continues to be laid out within the current safe area.
    .background(this.map(), { ignoresLayoutSafeAreaEdges: [LayoutSafeAreaEdge.ALL] })
    .onAreaChange((_, area) => {
      this.viewportWidth = Math.round(Number(area.width));
      this.viewportHeight = Math.round(Number(area.height));
    })
  }
}
```

As shown in Figure 18, after switching between portrait and landscape, the background Image automatically extends to the bordering window edges in both orientations, and the route card is re-laid out according to the safe area of the current orientation with the displayed content area width and height updated.

**Figure 18** Window layout in portrait and landscape orientations

| Portrait | Landscape |
| --- | --- |
| ![Portrait photo showing the route card with the current content area width and height](figures/safe-area-guide-portrait.jpeg) | ![Landscape photo showing the background and route card re-laid out with the window, with the card displaying the landscape content area width and height](figures/safe-area-guide-landscape.jpeg) |

Figures 19 and 20 illustrate the layout after cutout avoidance is enabled. The actual avoidance boundary varies with the device form and window state.

**Figure 19** Portrait and landscape avoidance on a device with a centered cutout

![In portrait mode, the cutout lies within the avoidance area of the top status bar. After switching to the illustrated landscape orientation, a cutout avoidance area forms on the right, and the right boundary of the safe area shifts inward.](figures/safe-area-guide-rotation.png)

**Figure 20** Portrait and landscape avoidance on a tablet with a corner cutout

![In portrait mode on the tablet, the cutout is in the upper-right corner and avoidance applies to the top and bottom edges of the window. After rotating 90 degrees clockwise, the cutout moves to the lower-right corner and avoidance applies to the top, right, and bottom edges of the window.](figures/safearea-tablet-cutout.png)
