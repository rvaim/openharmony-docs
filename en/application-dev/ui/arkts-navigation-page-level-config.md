# Implementing Page-Level Immersive Effects with Navigation
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @huangxiaolinabc-->
<!--Designer: @fangzhiyuan1-->
<!--Tester: @Giacinta-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=b4568b801e826c4548b212f5330377b554788b50 translatedAt=2026-12-22T11:20:19.441Z pushedAt=2026-12-23T01:01:32.365Z nl=1 -->

An immersive page is a page form in which application content extends to system bar areas such as the status bar and navigation bar (navigation indicator), obtaining a larger display area and a stronger visual immersion. It is commonly used in scenarios such as image browsing, video playback, reading, and maps. [Navigation](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md) and [NavDestination](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md) provide **page-level** immersive capabilities: the status bar style, system bar visibility, and page display orientation all take effect and are restored automatically as pages switch, with no need for developers to listen for page display/hide events and manually call window APIs to set and restore them.

## Use Cases

**Relationship with Safe Area Extension**

Starting from API version 11, Navigation and NavDestination enable safe area extension by default. The page background can extend directly beneath the status bar and navigation bar, and in most scenarios no additional configuration is required. For details, see [Navigation and Safe Area Extension](#navigation-and-safe-area-extension).

**Choosing Between Window Immersion and Page-Level Capabilities**

Window immersion is implemented through window APIs ([setWindowLayoutFullScreen](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowlayoutfullscreen9), [setWindowSystemBarProperties](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowsystembarproperties9), [setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11), and [setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1)), and its scope is the **entire window**. The scope of Navigation page-level capabilities is a **single page**.

It should be noted that the page-level capabilities of Navigation are **still implemented based on window capabilities at the underlying layer**, but are enhanced at the page dimension: the system automatically completes the setting and restoration of the corresponding window state when a page is entered and exited, which is equivalent to consolidating the logic that developers originally had to write manually — "set on page display, restore on page hide" — into the framework. Therefore, the two are not two parallel mechanisms. The final effect of page-level capabilities is still equivalent to the corresponding window APIs (for example, enableStatusBar()/enableNavigationIndicator() is equivalent to [setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11), and preferredOrientation() is equivalent to [setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1)). They are subject to the same device and window form constraints and operate on the same window state, which is also the reason why mixing the two is not recommended.

The capabilities of the two are compared as follows:

| Comparison Item | Immersive Window | Navigation Page-Level Capability |
| --- | --- | --- |
| Scope | The entire window; a single setting takes effect globally. | A single NavDestination page. |
| Effect and Restoration | The developer needs to manually set and restore on page display and hide. | Takes effect automatically when entering the page and restores automatically when exiting the page. |
| Page Switching Linkage | Not supported; routing changes must be listened for manually. | Switches automatically with the top-of-stack page of the routing stack. |
| Prerequisites | None; any page can use it. | Requires Navigation, with the main window as a full-screen window and Navigation filling the entire page. |
| Typical Scenario | Unified immersive style across the application; the target page is not in Navigation. | Different pages have different immersive requirements, such as a light-color status bar on a list page, hidden system bars on an image browsing page, and landscape full-screen on a video page. |

Selection recommendations:

- The application already uses Navigation, and different pages have different immersive requirements: prioritize the page-level capabilities described in this document.
- The application uses a single immersive style globally, or the target page is not in Navigation: use [window immersion](../windowmanager/immersive-window-feature.md).
- **Mixing the two is not recommended**: when the same attribute (status bar style, system bar visibility, display orientation) is set by both window APIs and Navigation page-level attributes, they overlap each other, making problems difficult to locate. For specific troubleshooting, see the subsections of [Navigation Page-Level Capabilities](#navigation-page-level-capabilities).

## Navigation and Safe Area Extension

For the basic concepts of safe areas and avoidance areas and the working principles of safe area extension, see [Safe Area Extension](./arkts-layout-development-safearea-expand.md#basic-concepts). Navigation provides two capabilities related to safe area extension:

### Navigation Connecting to System Bars

Starting from API version 11, Navigation and NavDestination enable safe area extension by default (equivalent to setting [expandSafeArea()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-expand-safe-area.md#expandsafearea) by default), and the following effects are obtained without additional configuration:

- When a background color or background image is set for the Navigation/NavDestination container, the background extends beneath the status bar and navigation bar by default (only the background extends; the layout and foreground content remain within the safe area).
- When the title bar and bottom toolbar are adjacent to the system bars, their background color and blur effect extend by default, while the text and icons within the bars remain within the safe area.

If expandSafeArea() is explicitly called on Navigation, the default extension behavior is overridden by the explicit parameters.

The following example uses Navigation and [toolbarConfiguration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10) to make the bottom toolbar background connect to the system navigation area by default. If the body content also needs to extend its layout outward, hide the corresponding title bar or toolbar as required by the constraints of [Navigation.ignoreLayoutSafeArea](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#ignorelayoutsafearea12), or set it to [BarStyle.STACK](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12). The trail_map.svg used in the example must be copied from the entry/src/main/resources/base/media/ directory of the sample project to the directory of the same name in the application project.

> **NOTE**
>
> For more usage such as layout extension ([ignoreLayoutSafeArea()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#ignorelayoutsafearea12)) and safe area padding ([safeAreaPadding()](../reference/apis-arkui/arkui-ts/ts-universal-attributes-size.md#safeareapadding14)), see [Safe Area Extension](./arkts-layout-development-safearea-expand.md).

<!-- @[safe_area_expand_navigation_bars](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/SafeAreaExpand/entry/src/main/ets/scenes/NavigationBars.ets) -->

```TypeScript
// Provide the favorite action through the bottom toolbar of Navigation, and observe how the toolbar background connects to the system navigation area.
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
    // When the bottom toolbar is adjacent to the system navigation area, the bar background can extend by default.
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

As shown in the following figure, the green bottom toolbar background has extended to the system navigation area, while the toolbar text and icons remain above the navigation keys.

![](figures/safe-area-guide-navigation.jpeg)

### barStyle

The [title()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#title) attribute of Navigation/NavDestination and the [toolbarConfiguration()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#toolbarconfiguration10) attribute of Navigation both support specifying title bar (toolbar) options through the second parameter ([NavigationTitleOptions](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtitleoptions11) / [NavigationToolbarOptions](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#navigationtoolbaroptions11)). The barStyle in it specifies the layout style of the title bar (toolbar) and the content area, determining whether the content area extends beneath the title bar. For the meaning and effect of each value, see [BarStyle](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#barstyle12).

The commonly used value in immersive scenarios is BarStyle.SAFE_AREA_PADDING: the content area and the title bar maintain a top-bottom layout, but the rendering of the content area can extend beneath the title bar, and the scrolling content passes beneath the semi-transparent title bar. This mode must be used together with the [clipContent()](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#clipcontent14) attribute of the scrollable component. The default clipping mode of the scrollable component is ContentClipMode.BOUNDARY, which clips the content within the component boundary, so the rendering cannot extend beneath the title bar. It must be set to ContentClipMode.SAFE_AREA (clip by safe area) so that list items can be rendered beneath the title bar when scrolling. For the value description, see [ContentClipMode](../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#contentclipmode14).

In the following example, the NavDestination subpage sets barStyle to SAFE_AREA_PADDING, configures the title bar with semi-transparency and blur, and sets the clipping mode of the Scroll in the list component OrangeList to ContentClipMode.SAFE_AREA, so that list items can be rendered beneath the title bar when scrolling:

<!-- @[BarStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationBarStyle.ets) -->

```TypeScript
// Common list content: clipMode supports configuring the clipping mode of Scroll, used for the SAFE_AREA_PADDING subpage.
@Component
struct OrangeList {
  clipMode: ContentClipMode = ContentClipMode.BOUNDARY;
  private arr: Array<number> = [];

  aboutToAppear(): void {
    for (let i = 0; i < 30; ++i) {
      this.arr.push(i);
    }
  }

  build() {
    Scroll() {
      Column({ space: 10 }) {
        ForEach(this.arr, (item: number) => {
          Stack() {
            Text(`${item}`)
              .fontSize(20)
              .fontWeight(FontWeight.Bold)
          }
          .width('95%')
          .height(80)
          .borderRadius(10)
          .backgroundColor(Color.Orange)
        }, (item: number) => `${item}`)
      }
    }
    .width('100%')
    .height('100%')
    .clipContent(this.clipMode)
  }
}

// BarStyle.SAFE_AREA_PADDING: the content area rendering extends beneath the title bar.
@Component
struct SafeAreaPaddingTitlePage {
  build() {
    NavDestination() {
      // Clip content by safe area: list items can be rendered beneath the title bar when scrolling.
      OrangeList({ clipMode: ContentClipMode.SAFE_AREA })
    }
    .title('SAFE_AREA_PADDING', {
      backgroundColor: '#55EEb44f',
      backgroundBlurStyle: BlurStyle.BACKGROUND_THIN,
      barStyle: BarStyle.SAFE_AREA_PADDING
    })
  }
}

@Entry
@Component
struct NavigationBarStyle {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column({ space: 12 }) {
        Button('SAFE_AREA_PADDING')
          .width('80%')
          .onClick(() => {
            this.pageStack.pushPathByName('SafeAreaPaddingTitlePage', null);
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .title('barStyle')
    .navDestination(this.pageMap)
    .width('100%')
    .height('100%')
  }

  @Builder
  pageMap(name: string) {
    if (name === 'SafeAreaPaddingTitlePage') {
      SafeAreaPaddingTitlePage()
    }
  }
}
```

![navigation-page-level-config-barStyle-SafeAreaPadding](figures/navigation-page-level-config-barStyle-SafeAreaPadding.gif)

## Navigation Page-Level Capabilities

### Setting Page-Level Status Bar Style

You can use [systemBarStyle()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#systembarstyle12) to set the color of status bar content (text, icons, etc.) when a page is displayed. Both Navigation and NavDestination can be configured. The configuration guidance and constraints are as follows:

- Configuration position: When set on Navigation, it takes effect on the Navigation home page (when there is no NavDestination in the routing stack). When set on NavDestination, it takes effect when the page is displayed at the top of the stack.
- Style effect and restoration: During page switching, the system uses the style set on the home page or the top-of-stack NavDestination as the reference. That is, if the top-of-stack page has a valid style set, that style is used; otherwise, the style backed up before the initial setting is recovered. When a page has a different style set, it takes effect at the start of the page transition.
- Split mode: In Split mode, when there is no NavDestination in the content area, the setting of the Navigation home page is followed; otherwise, the setting of the top-of-stack NavDestination is followed.
- Usage constraints: It is supported only on the main page of the main window, and Navigation must fill the entire page. It does not take effect in non-full-screen windows (floating windows, split screens, etc.). It is not recommended to mix it with the window status bar setting APIs (such as [setWindowSystemBarProperties](../reference/apis-arkui/arkts-apis-window-Window.md#setwindowsystembarproperties9)).

With systemBarStyle(), you can configure light-color status bar content for pages with a dark background and dark-color status bar content for pages with a light background. No developer listening is required throughout for page switching or manual calls to window APIs to record and restore the style.

The following example contains three pages: the home page, a light-color page, and a dark-color page. All of them use [hideTitleBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#hidetitlebar) to hide the title bar to focus on the status bar linkage effect: the system default title bar text is dark, so on a dark background you need to customize the title to set the text to light color, and you can simply hide it when no title is required. The background color of the three pages is set on NavDestination (or Navigation) rather than on the inner content container, so that the corresponding background color is applied to the entire page area (including the title bar area).

<!-- @[SystemBarStyle](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationSystemBarStyle.ets) -->

```TypeScript
import { window } from '@kit.ArkUI';

// Unified control panel: contains buttons for navigating to the light-color and dark-color pages, and is referenced by the home page, light-color page, and dark-color page.
// Obtain the routing stack of the owning Navigation through queryNavigationInfo, without passing it from each page.
@Component
struct ControlPanel {
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    Column({ space: 12 }) {
      Button('push LightPage')
        .onClick(() => {
          this.stack?.pushPathByName('LightPage', null)
        })
      Button('push DarkPage')
        .onClick(() => {
          this.stack?.pushPathByName('DarkPage', null)
        })
    }
    .justifyContent(FlexAlign.Center)
  }
}

// Home page: light-color background, with dark status bar content.
@Entry
@Component
struct NavigationSystemBarStyleDemo {
  private pageStack: NavPathStack = new NavPathStack();
  private homeBarStyle: window.SystemBarStyle = { statusBarContentColor: '#000000' };

  build() {
    Navigation(this.pageStack) {
      Column({ space: 20 }) {
        Text('MainPage')
          .fontSize(20)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // Set the background on Navigation so that the background color is applied to the entire page area.
    .backgroundColor('#FFF5F5F5')
    .systemBarStyle(this.homeBarStyle)
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'LightPage') {
      LightPage()
    } else if (name === 'DarkPage') {
      DarkPage()
    }
  }
}

// Light-color page: light-color background, with dark status bar content.
@Component
struct LightPage {
  private lightBarStyle: window.SystemBarStyle = { statusBarContentColor: '#000000' };

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('LightPage')
          .fontSize(20)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // Set the background on NavDestination so that the background color is applied to the entire page area.
    .backgroundColor('#FFE8E8E8')
    .systemBarStyle(this.lightBarStyle)
  }
}

// Dark-color page: dark background, with light-color status bar content.
@Component
struct DarkPage {
  private darkBarStyle: window.SystemBarStyle = { statusBarContentColor: '#FFFFFF' };

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('DarkPage')
          .fontSize(20)
          .fontColor(Color.White)
        ControlPanel()
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    // Set the background on NavDestination so that the background color is applied to the entire page area.
    .backgroundColor('#FF1A1A1A')
    .systemBarStyle(this.darkBarStyle)
  }
}
```

![navigation-page-level-config-systemBarStyle](figures/navigation-page-level-config-systemBarStyle.gif)

**Troubleshooting When Settings Do Not Take Effect**

When systemBarStyle() is set but the status bar style does not change, the possible reasons are as follows:

1. The API is used in non-main-window scenarios of the application, such as in a sub-window.
2. The application is in a non-full-screen window state, such as a floating window state.
3. The corresponding Navigation does not fill the entire main page size, for example, a width value of '90%' is set.
4. The corresponding NavDestination is not the top-of-stack page.
5. The window API is also used to set the system status bar style.

Solution:

1. The usage conditions of the API must be met.
2. It is recommended not to mix the Navigation page-level property APIs with the corresponding global window APIs, because there may be overlap issues.

### Setting Page-Level Status Bar and Navigation Bar Visibility

Starting from API version 19, NavDestination uses [enableStatusBar()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#enablestatusbar19) and [enableNavigationIndicator()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#enablenavigationindicator19) to control the display and hiding of the system status bar and navigation bar after entering a page. It takes effect automatically when entering the page and restores automatically when exiting the page.

Effective conditions (the two APIs are the same, and all must be met):

1. NavDestination belongs to the main window page of the application, and the main window is a full-screen window.
2. The Navigation to which NavDestination belongs fills the entire page.
3. NavDestination fills the entire Navigation component.
4. The NavDestination type is [NavDestinationMode.STANDARD](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationmode11).

In the following example, the home page does not set the enableStatusBar() and enableNavigationIndicator() attributes, so the status bar and navigation bar are displayed by default. The full-screen image browsing sub-page sets hiding of the status bar and navigation bar, and after hiding, the page layout automatically extends to the original status bar and navigation bar areas.

<!-- @[EnableStatusBar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationStatusBar.ets) -->

```TypeScript
// Home page: enableStatusBar/enableNavigationIndicator are not set, so the status bar and navigation bar are displayed by default.
@Entry
@Component
struct NavigationStatusBar {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column({ space: 20 }) {
        Text('MainPage')
          .fontSize(20)
        Button('push PhotoPage')
          .onClick(() => {
            this.pageStack.pushPathByName('PhotoPage', null)
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .hideTitleBar(true)
    .navDestination(this.pageMap)
  }

  @Builder
  pageMap(name: string) {
    if (name === 'PhotoPage') {
      PhotoPage()
    }
  }
}

@Component
struct PhotoPage {
  build() {
    NavDestination() {
      // Replace $r('app.media.startIcon') with the actual image resource.
      Image($r('app.media.startIcon'))
        .width('100%')
        .height('100%')
        .objectFit(ImageFit.Contain)
    }
    .width('100%')
    .height('100%')
    .backgroundColor(Color.Black)
    .hideTitleBar(true)
    .enableStatusBar(false, true) // Hide the status bar when entering the page.
    .enableNavigationIndicator(false) // Hide the navigation bar when entering the page.
  }
}
```

After entering the image browsing page, the status bar and navigation bar are automatically hidden. After returning to the home page, they are automatically restored to display. Throughout the process, you do not need to listen for page switching or manually call window APIs to set and restore. The actual effect depends on device support and is equivalent to the capability of the window API [setSpecificSystemBarEnabled](../reference/apis-arkui/arkts-apis-window-Window.md#setspecificsystembarenabled11).

![navigation-page-level-config-enableStatusBar](figures/navigation-page-level-config-enableStatusBar.gif)

**Troubleshooting When Settings Do Not Take Effect**

When enableStatusBar()/enableNavigationIndicator() are set but the system bar visibility does not change, the possible reasons are as follows:

1. The API is used on PC/2-in-1 devices or in free multi-window mode.
2. The API is used on a non-main page of the application, such as in a full modal or half modal.
3. The API is used in non-main-window scenarios of the application, such as in a sub-window.
4. The application is in a non-full-screen window state, such as a floating window state.
5. The API is used in a UEC provider.
6. The corresponding Navigation does not fill the entire main page size, for example, a width value of '90%' is set.
7. NavDestination does not fill the entire page size, for example, Navigation is set to Auto mode, but it enters the split state after switching to landscape.

Solution:

1. The above effective conditions must be met.
2. It is recommended not to set Navigation to Auto mode, because in Auto mode it is easy to enter the split state due to window breakpoints, which causes the page-level attributes to fail to take effect.
3. It is recommended not to mix the Navigation page-level property APIs with the corresponding global window APIs, because there may be overlap issues.

### Setting Page-Level Orientation

For scenarios such as video playback, code scanning, and games where pages often need to be displayed in landscape mode independently, starting from API version 19, the [preferredOrientation()](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#preferredorientation19) of NavDestination can be used to set the display orientation corresponding to the page. After transitioning to this page, the system automatically switches the application main window to the specified orientation, and automatically restores it after exiting the page, where:

- Effective condition: the main window is a full-screen window, Navigation fills the entire page, and the page type is [NavDestinationMode.STANDARD](../reference/apis-arkui/arkui-ts/ts-basic-components-navdestination.md#navdestinationmode11).
- The actual effect depends on device support, same as the window [setPreferredOrientation](../reference/apis-arkui/arkts-apis-window-Window.md#setpreferredorientation9-1) API.

In the following example, there are four pages in addition to the home page, fixed to portrait (Portrait), landscape (Landscape), reverse portrait (PortraitInverted), and reverse landscape (LandscapeInverted), respectively. The four pages differ only in the value of preferredOrientation(), and users can navigate between any pages through a shared navigation panel: when entering a page, the window automatically rotates to the orientation configured for that page; when pop() returns, the orientation of the previous page is automatically restored. Throughout the process, there is no need for developers to manually call window APIs to record and restore the orientation.

<!-- @[Orientation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationOrientation.ets) -->

```TypeScript
import { window } from '@kit.ArkUI';

// Navigation panel: shared by the home page and the four orientation pages, used to navigate between pages of different orientations.
@Component
struct OrientationPanel {
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    Column({ space: 12 }) {
      Button('push Portrait')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('PortraitPage', null)
        })
      Button('push Landscape')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('LandscapePage', null);
        })
      Button('push PortraitInverted')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('PortraitInvertedPage', null);
        })
      Button('push LandscapeInverted')
        .width('80%')
        .onClick(() => {
          this.stack?.pushPathByName('LandscapeInvertedPage', null);
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

// Orientation page: after entering the page, the window automatically rotates to the specified orientation, and after exiting, the orientation of the previous page is automatically restored.
@Component
struct OrientationPage {
  pageTitle: string = '';
  orientation: window.Orientation = window.Orientation.PORTRAIT;
  bgColor: ResourceColor = Color.White;

  build() {
    NavDestination() {
      OrientationPanel()
    }
    .title(this.pageTitle)
    .preferredOrientation(this.orientation)
    .backgroundColor(this.bgColor)
  }
}

@Entry
@Component
struct NavigationOrientation {
  private pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      OrientationPanel()
    }
    .title('MainPage')
    .navDestination(this.pageMap)
    // Display the specified single-column mode to prevent the window from switching to split layout in Auto mode after rotating to landscape/reverse landscape.
    .mode(NavigationMode.Stack)
    .width('100%')
    .height('100%')
  }

  @Builder
  pageMap(name: string) {
    if (name === 'PortraitPage') {
      // Portrait
      OrientationPage({ pageTitle: 'Portrait', orientation: window.Orientation.PORTRAIT, bgColor: Color.White })
    } else if (name === 'LandscapePage') {
      // Landscape
      OrientationPage({ pageTitle: 'Landscape', orientation: window.Orientation.LANDSCAPE, bgColor: '#fff6fcf5' })
    } else if (name === 'PortraitInvertedPage') {
      // Reverse portrait
      OrientationPage({
        pageTitle: 'PortraitInverted',
        orientation: window.Orientation.PORTRAIT_INVERTED,
        bgColor: '#fffffbf0'
      })
    } else if (name === 'LandscapeInvertedPage') {
      // Reverse landscape
      OrientationPage({
        pageTitle: 'LandscapeInverted',
        orientation: window.Orientation.LANDSCAPE_INVERTED,
        bgColor: '#fff7f7f7'
      })
    }
  }
}
```

![navigation-page-level-config-preferredOrientation](figures/navigation-page-level-config-preferredOrientation.gif)

**Troubleshooting When Settings Do Not Take Effect**

The common reasons and solutions for preferredOrientation() not taking effect are the same as those in [Setting Page-Level Status Bar and Navigation Bar Visibility](#setting-page-level-status-bar-and-navigation-bar-visibility). In addition, note that you must not use the window API to set the application Orientation at the same time, as the two will overlap each other.

### Switching Between Portrait Mini-Window and Landscape Full-Screen Video

In a video application, the video detail page plays in a portrait mini window. Tapping the full-screen icon in the lower-right corner of the mini window switches to landscape full-screen playback, and tapping the exit full-screen icon in the lower-right corner of the full-screen page restores the portrait mini window. This scenario combines the following capabilities:

- Set page-level orientation: the detail page is fixed in portrait and the full-screen page is fixed in landscape. When `pushPath()` enters the full-screen page, the window automatically rotates to landscape; when `pop()` returns, it automatically restores portrait.
- Share the video node: the video component is carried by [NodeController](../reference/apis-arkui/js-apis-arkui-nodeController.md) and `BuilderNode`. The detail page and the full-screen page mount the same video node through `NodeContainer` in sequence, so playback is not interrupted during switching.
- One-shot transition: register a custom transition through [customNavContentTransition()](../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#customnavcontenttransition11), so that the picture appears as if the video component itself rotates and scales to full screen, rather than the two pages each playing a separate animation.

The following provides an example of this scenario. The example consists of two files: `VideoCommon.ets` provides the shared video component and node controller, and `NavigationVideoDemo.ets` contains the two pages and the transition animation. The implementation steps are as follows:

1. Use `NodeController` to carry the shared video node.

   To keep playback uninterrupted when the video switches between the two pages, the detail page and the full-screen page must mount **the same** video node. In the example, `BuilderNode` carries the video component, and a `NodeController` manages the node in a unified manner: `makeNode()` decides whether to return the node or `null` based on the `isRemove` flag, `Init()` proactively creates the node, and `OnRemove()` unloads the node from the current `NodeContainer` through "set `isRemove` → `rebuild()` → reset `isRemove`", so that the next page's `NodeContainer` can obtain the same node when mounting. The video component needs an `id`, which is used in step 4 to query the area where the mini window is located.

   <!-- @[VideoCommon](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/VideoCommon.ets) -->

   ```TypeScript
   // VideoCommon.ets: shared video component and node controller
   import { BuilderNode, FrameNode, NodeController, UIContext } from '@kit.ArkUI';
   
   @Component
   struct MyVideoComponent {
     build() {
       Stack({ alignContent: Alignment.Center }) {
         // For demonstration purposes, a Stack component is used here. In actual use, replace the Stack component with a Video component to play the video.
         Stack() {
           Text('VideoArea')
         }
         .width('75%')
         .height('75%')
         .backgroundColor('#fffffbf0')
       }
       .width('100%')
       .height('100%')
       .backgroundColor(Color.Black)
     }
   }
   
   @Builder
   function VideoBuilder() {
     // The id is used to obtain the video area in the mini window through componentUtils.getRectangleById before push.
     MyVideoComponent()
       .width('100%')
       .height('100%')
       .id('myVideoComponent')
   }
   
   export class VideoNodeController extends NodeController {
     private rootNode: BuilderNode<[]> | null = null;
     private wrapBuilder: WrappedBuilder<[]> = wrapBuilder(VideoBuilder);
     private needCreate: boolean = false;
     private isRemove: boolean = false;
   
     constructor(create: boolean) {
       super();
       this.needCreate = create;
     }
   
     makeNode(uiContext: UIContext): FrameNode | null {
       if (this.isRemove) {
         return null;
       }
       if (this.needCreate && this.rootNode === null) {
         this.rootNode = new BuilderNode(uiContext);
         this.rootNode.build(this.wrapBuilder);
       }
       return this.rootNode?.getFrameNode() ?? null;
     }
   
     // Proactively create the video node.
     Init(uiContext: UIContext): void {
       this.rootNode = new BuilderNode(uiContext);
       this.rootNode.build(this.wrapBuilder)
     }
   
     // Unload the video node from the currently mounted NodeContainer:
     // Set isRemove and call rebuild to trigger the mounted container to call makeNode again and obtain null, thereby unloading the node;
     // Then reset isRemove so that makeNode can return the node normally when the next page's NodeContainer mounts it.
     OnRemove(): void {
       this.isRemove = true;
       this.rebuild();
       this.isRemove = false;
     }
   }
   ```

2. Build the transition callback registry and global state.

   `customNavContentTransition()` can be registered only once on `Navigation`, while the animation effect needs to be defined by each page itself. Therefore, a registry keyed by `navDestinationId` is required: a page registers its own animation callback in `onReady()` and unregisters it in `onDisAppear()`. When a transition is triggered, the corresponding callbacks are retrieved by the `navDestinationId` of `from` and `to` and then called. At the same time, a module-level variable holds the shared video node, and `WindowUtils` records the window size. The window size must be synchronized dynamically: during the transition, the window orientation always maintains the orientation of the initial page, and only at the end of the transition does it switch to the orientation of the target page in one frame, with the width and height swapped accordingly. Therefore, listen for `windowSizeChange` to synchronize the size for use in the next transition calculation. In addition, the mini-window video area is queried by component `id` through `getComponentUtils().getRectangleById()`. If the component has been translated or scaled, the area must be calculated based on the transformed area.

   <!-- @[CustomTransition](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```TypeScript
   // One-shot switching between the video detail page (portrait mini window) and the full-screen playback page (landscape full screen)
   import { componentUtils, UIContext, window } from '@kit.ArkUI';
   import { VideoNodeController } from './VideoCommon';
   
   // Shared video node (global singleton; the two pages mount the same node in sequence)
   let myVideoController: VideoNodeController | undefined;
   
   function createVideoNode(context: UIContext): void {
     myVideoController = new VideoNodeController(false);
     myVideoController.Init(context);
   }
   
   function getVideoNode(): VideoNodeController | undefined {
     return myVideoController;
   }
   
   // Custom transition callback registry
   // Register each page's transition animation keyed by the page's navDestinationId; when customNavContentTransition triggers a transition, retrieve and call it by key.
   interface AnimateCallback {
     animation: ((isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => void) | undefined;
   }
   
   const customTransitionMap: Map<string, AnimateCallback> = new Map();
   
   class CustomTransition {
     private constructor() {
     }
   
     private static delegate: CustomTransition = new CustomTransition();
   
     static GetInstance(): CustomTransition {
       return CustomTransition.delegate;
     }
   
     RegisterNavParam(pageId: string,
       animationCallback: (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => void): void {
       let params: AnimateCallback = { animation: animationCallback };
       customTransitionMap.set(pageId, params);
     }
   
     UnregisterNavParam(pageId: string): void {
       customTransitionMap.delete(pageId);
     }
   
     GetAnimateParam(pageId: string): AnimateCallback {
       return {
         animation: customTransitionMap.get(pageId)?.animation
       }
     }
   }
   
   // Mini-window video area information
   class RectInfoInPx {
     public left: number = 0;
     public top: number = 0;
     public right: number = 0;
     public bottom: number = 0;
     public width: number = 0;
     public height: number = 0;
   }
   
   class ComponentAttrUtils {
     // Obtain the component's actual area in the window (px) by its id; if the component has been translated or scaled, calculate based on the transformed area.
     public static GetRectInfoById(context: UIContext, id: string): RectInfoInPx {
       let componentInfo: componentUtils.ComponentInfo = context.getComponentUtils().getRectangleById(id);
       let rstRect: RectInfoInPx = new RectInfoInPx();
       const widthScaleGap = componentInfo.size.width * (1 - componentInfo.scale.x) / 2;
       const heightScaleGap = componentInfo.size.width * (1 - componentInfo.scale.y) / 2;
       rstRect.left = componentInfo.translate.x + componentInfo.windowOffset.x + widthScaleGap;
       rstRect.top = componentInfo.translate.y + componentInfo.windowOffset.y + heightScaleGap;
       rstRect.right =
         componentInfo.translate.x + componentInfo.windowOffset.x + componentInfo.size.width - widthScaleGap;
       rstRect.bottom =
         componentInfo.translate.y + componentInfo.windowOffset.y + componentInfo.size.height - heightScaleGap;
       rstRect.width = rstRect.right - rstRect.left;
       rstRect.height = rstRect.bottom - rstRect.top;
       return rstRect;
     }
   }
   
   // Window size information (input for transition animation calculation)
   class WindowUtils {
     public static window: window.Window | undefined = undefined;
     public static windowWidthPx: number = 0;
     public static windowHeightPx: number = 0;
   }
   ```

3. Implement the one-shot animation.

   The key to the one-shot effect is to make the content container of the full-screen page completely coincide with the mini window of the detail page at the start of the transition, and then animate it to scale to full screen. From the transition timing in step 2, during the transition the entering page has already completed layout according to the size and orientation of the target window, but the whole page is rotated by the system. Therefore, the content container must first rotate 90° in reverse and translate to a position that coincides with the mini window to offset this rotation. The initial translation is the difference between the "mini-window video center" and the "full-screen content center" in the landscape coordinate system, which depends on the current window width and height. Then the animation scales the width and height to 100% and restores the translation and rotation to 0, so that visually it appears as if the video component itself rotates and scales to full screen. When `pop()` returns, the reverse animation is played, and after the animation ends the video node is handed over: first remount the detail page through a callback, then unload the node from the full-screen page. The same `BuilderNode` is used throughout, so playback is not interrupted. At the end of the animation, `proxy.finishTransition()` must be called to notify the system that the transition is complete; otherwise, the transition keeps waiting until the timeout expires.

   <!-- @[AnimationProperties](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // One-shot transition animation
   // Animation attributes of the full-screen page's content container:
   // The initial state of push is the area coinciding with the portrait mini-window video (equal width and height + 90° orientation rotation + translation),
   // The animation scales the width and height to 100% and restores the translation and rotation to 0; pop plays the reverse animation.
   export class AnimationProperties {
     public width: number | string = '100%';
     public height: number | string = '100%';
     public translateX: number | string = 0;
     public translateY: number | string = 0;
     public rotate: number = 0;
   
     public DoAnimation(uiContext: UIContext, nodeInfoInPx: RectInfoInPx, isPush: boolean, isExit: boolean,
       transitionProxy: NavigationTransitionProxy, prePageOnFinish: () => void,
       myNodeController: VideoNodeController | undefined): void {
       if (isPush && !isExit) {
         // push enters the full-screen page: forward animation.
         // Initial translation = target center - current center. Target center: the mini-window video center converted to the full-screen page (landscape) coordinate system;
         // Current center: the content container's own center at the start of the transition. The NavDestination content area centers child components horizontally by default and
         // aligns them to the top vertically. The container's initial height is set to the mini-window height, so the current center =
         // (half the page width windowHeightPx/2, half the container's own height nodeInfoInPx.height/2).
         // Note: The correspondence between portrait and landscape axes is handled by rotate(-90) (rotate rotates around the component's own center without changing the center position),
         // Therefore, fullCenter can take the layout position before rotation.
         let notFullCenterX: number = nodeInfoInPx.top + nodeInfoInPx.height / 2;
         let notFullCenterY: number = WindowUtils.windowWidthPx - (nodeInfoInPx.left + nodeInfoInPx.width / 2);
         let fullCenterX: number = WindowUtils.windowHeightPx / 2;
         let fullCenterY: number = nodeInfoInPx.height / 2;
         let initTranslateX: number = notFullCenterX - fullCenterX;
         let initTranslateY: number = notFullCenterY - fullCenterY;
   
         // Initial state: the content area has the same width and height as the mini-window video, is rotated -90° in reverse, and is translated to the position that matches it.
         this.width = uiContext.px2vp(nodeInfoInPx.width);
         this.height = uiContext.px2vp(nodeInfoInPx.height);
         this.translateX = uiContext.px2vp(initTranslateX);
         this.translateY = uiContext.px2vp(initTranslateY);
         this.rotate = -90;
   
         // End state: the width and height are scaled to full screen, and the translation and rotation are restored.
         uiContext.animateTo({
           duration: 500,
           curve: Curve.EaseInOut,
           onFinish: () => {
             transitionProxy.finishTransition();
           }
         }, () => {
           this.width = '100%';
           this.height = '100%';
           this.translateX = 0;
           this.translateY = 0;
           this.rotate = 0;
         })
       } else if (!isPush && isExit) {
         // pop exits the full-screen page: reverse animation, restoring from full screen to the area that matches the portrait mini window.
         let notFullCenterX: number = nodeInfoInPx.top + nodeInfoInPx.height / 2;
         let notFullCenterY: number = WindowUtils.windowHeightPx - (nodeInfoInPx.left + nodeInfoInPx.width / 2);
         let fullCenterX: number = WindowUtils.windowWidthPx / 2;
         let fullCenterY: number = nodeInfoInPx.height / 2;
         let initTranslateX: number = notFullCenterX - fullCenterX;
         let initTranslateY: number = notFullCenterY - fullCenterY;
   
         uiContext.animateTo({
           duration: 500,
           curve: Curve.EaseInOut,
           onFinish: () => {
             transitionProxy.finishTransition();
             // Hand over the video node after the animation ends:
             // First remount the video node on the detail page through a callback, then unload the video node from the full-screen page.
             prePageOnFinish();
             if (myNodeController != undefined) {
               myNodeController.OnRemove();
             }
           }
         }, () => {
           this.width = uiContext.px2vp(nodeInfoInPx.width);
           this.height = uiContext.px2vp(nodeInfoInPx.height);
           this.translateX = uiContext.px2vp(initTranslateX);
           this.translateY = uiContext.px2vp(initTranslateY);
           this.rotate = -90;
         })
       }
     }
   }
   ```

4. The detail page records the mini-window area and hands over the video node.

   The detail page is fixed in portrait. When the full-screen icon is clicked, the area of the video in the mini window is recorded first, and it is passed to the full-screen page as a routing parameter together with the callback for remounting the node after the animation ends. Then pushPath() is executed, and the video node is unloaded from the NodeContainer on this page for the full-screen page to mount. The detail page itself does not display a transition animation, but customNavContentTransition() requires both the entering side and the exiting side of the transition to register callbacks, so an empty implementation is registered here.

   <!-- @[VideoDetailPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // Video detail page: portrait mini-window playback.
   @Component
   struct VideoDetailPage {
     @State nodeController: VideoNodeController | undefined = new VideoNodeController(false);
     private stack: NavPathStack | null = null;
     private pageId: string = '';
   
     aboutToAppear(): void {
       let node = getVideoNode();
       if (node === undefined) {
         createVideoNode(this.getUIContext());
       }
       this.nodeController = getVideoNode();
     }
   
     // pop returns to this page; remount the shared video node after the transition animation ends.
     private DoFinishTransition(): void {
       this.nodeController = getVideoNode();
     }
   
     PushLandscape(): void {
       // Record the area of the video in the mini window before push, and pass it to the full-screen page as a parameter together with the callback.
       let nodeInfo: RectInfoInPx = ComponentAttrUtils.GetRectInfoById(this.getUIContext(), 'myVideoComponent');
       let param: Record<string, Object> = {};
       param['nodeRectInfo'] = nodeInfo;
       param['DoDefaultTransition'] = (): void => {
         this.DoFinishTransition();
       };
       if (this.stack) {
         this.stack.pushPath({ name: 'VideoFullscreenPage', param: param });
       }
       // Unload the video node from the NodeContainer on this page for the full-screen page to mount.
       if (this.nodeController != undefined) {
         this.nodeController.OnRemove();
       }
     }
   
     build() {
       NavDestination() {
         Column() {
           // Mini-window video area: width 100%, height 35%, located at the top of the page.
           Stack({ alignContent: Alignment.BottomEnd }) {
             NodeContainer(this.nodeController)
               .width('100%')
               .height('100%')
             // Full-screen icon in the lower-right corner: click to switch to the landscape full-screen page.
             SymbolGlyph($r('sys.symbol.arrow_up_left_and_arrow_down_right'))
               .fontSize(28)
               .fontColor([Color.White])
               .margin(12)
               .onClick(() => {
                 this.PushLandscape()
               })
           }
           .width('100%')
           .height('35%')
         }
         .width('100%')
         .height('100%')
       }
       .hideTitleBar(true)
       // The detail page is fixed in portrait.
       .preferredOrientation(window.Orientation.PORTRAIT)
       .width('100%')
       .height('100%')
       .onDisAppear(() => {
         CustomTransition.GetInstance().UnregisterNavParam(this.pageId);
         if (this.nodeController != undefined) {
           this.nodeController.OnRemove();
         }
       })
       .onReady((ctx: NavDestinationContext) => {
         this.pageId = ctx.navDestinationId ?? '';
         this.stack = ctx.pathStack;
         // The detail page itself does not display a transition animation; register an empty implementation (customNavContentTransition requires both sides of the transition to register callbacks).
         CustomTransition.GetInstance().RegisterNavParam(this.pageId,
           (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => {})
       })
     }
   }
   ```

5. The full-screen page carries the animation and receives the parameters.

   The full-screen page is fixed in landscape and hides the status bar and navigation bar to obtain a complete viewing area. The content container binds the width and height, translation, and rotation of AnimationProperties, driven by the animation in step 3. The page background must remain transparent: during the transition, the content container is smaller than the page size, so the detail page underneath must show through for the one-shot picture to remain continuous. In onReady(), the mini-window area and callback passed from the detail page are received, and the forward (push enter) and reverse (pop exit) animations are registered.

   <!-- @[VideoFullscreenPage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   // Full-screen playback page: landscape full-screen playback; the page content container carries the one-shot transition animation.
   @Component
   struct VideoFullscreenPage {
     @State nodeController: VideoNodeController | undefined = new VideoNodeController(false);
     @State animationProperties: AnimationProperties = new AnimationProperties();
     private stack: NavPathStack | null = null;
     private pageId: string = '';
     private prePageDoFinishTransition: () => void = () => {};
     private nodeRectInfo: RectInfoInPx = new RectInfoInPx();
   
     aboutToAppear(): void {
       this.nodeController = getVideoNode();
     }
   
     build() {
       NavDestination() {
         Stack({ alignContent: Alignment.BottomEnd }) {
           NodeContainer(this.nodeController)
             .width('100%')
             .height('100%')
           // Exit full-screen icon in the lower-right corner: click to return to the portrait detail page.
           SymbolGlyph($r('sys.symbol.arrow_down_right_and_arrow_up_left'))
             .fontSize(28)
             .fontColor([Color.White])
             .margin(16)
             .onClick(() => {
               this.stack?.pop();
             })
         }
         // The content container binds animation attributes: at the start of the transition, the width and height are the mini-window video area, rotated -90° in reverse and translated to the matching position.
         .width(this.animationProperties.width)
         .height(this.animationProperties.height)
         .translate({ x: this.animationProperties.translateX, y: this.animationProperties.translateY })
         .rotate({ angle: this.animationProperties.rotate })
       }
       .hideTitleBar(true)
        // The full-screen page is fixed in landscape and hides the status bar and navigation bar to obtain a complete full-screen viewing area.
        .preferredOrientation(window.Orientation.LANDSCAPE)
       .enableStatusBar(false, false)
       .enableNavigationIndicator(false)
       .width('100%')
       .height('100%')
       // The background must remain transparent: during the transition animation, the content container is smaller than the page, so the detail page underneath must show through for the one-shot picture to remain continuous.
       .backgroundColor(Color.Transparent)
       .onDisAppear(() => {
         CustomTransition.GetInstance().UnregisterNavParam(this.pageId);
       })
       .onReady((ctx: NavDestinationContext) => {
         this.pageId = ctx.navDestinationId ?? '';
         this.stack = ctx.pathStack;
         // Receive the mini-window video area and callback passed in when the detail page pushes.
         let param = ctx.pathInfo?.param as Record<string, Object>;
         this.nodeRectInfo = param['nodeRectInfo'] as RectInfoInPx;
         this.prePageDoFinishTransition = param['DoDefaultTransition'] as () => void;
         // Register the transition animation: push enter plays the forward animation, and pop exit plays the reverse animation.
         CustomTransition.GetInstance().RegisterNavParam(this.pageId,
           (isPush: boolean, isExit: boolean, transitionProxy: NavigationTransitionProxy) => {
             this.animationProperties.DoAnimation(this.getUIContext(), this.nodeRectInfo, isPush, isExit,
               transitionProxy, this.prePageDoFinishTransition, this.nodeController);
           });
       })
     }
   }
   ```

6. The entry page assembles and dispatches the transition entry.

   In aboutToAppear(), obtain the main window, record the window size, and listen for windowSizeChange. In the callback of customNavContentTransition(), first determine whether this transition occurs between the detail page and the full-screen page: if not, return undefined to use the system default animation; if yes, retrieve the callbacks registered by both sides, and execute them with isExit=true for the exiting side and isExit=false for the entering side. Here mode(NavigationMode.Stack) is explicitly specified to prevent the Auto mode from switching to split layout after the window rotates to landscape.

   <!-- @[NavigationVideoDemo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/NavigationSample/entry/src/main/ets/pages/navigation/pagelevel/NavigationVideoDemo.ets) -->

   ```Typescript
   @Entry
   @Component
   struct NavigationVideoDemo {
     private pageStack: NavPathStack = new NavPathStack();
   
     private InitParam(win: window.Window): void {
       WindowUtils.window = win;
       WindowUtils.windowWidthPx = win.getWindowProperties().windowRect.width;
       WindowUtils.windowHeightPx = win.getWindowProperties().windowRect.height;
       // At the end of the transition, the window orientation switches to the target page orientation in one frame, and the width and height are swapped accordingly;
       // Listen for windowSizeChange to synchronize, for use in the next transition calculation.
       win.on('windowSizeChange', (data) => {
         WindowUtils.windowWidthPx = data.width;
         WindowUtils.windowHeightPx = data.height;
       });
     }
   
     aboutToAppear(): void {
       // Obtain the main window and record the window size.
       let ctx = this.getUIContext().getHostContext();
       if (ctx) {
         window.getLastWindow(ctx).then((win: window.Window) => {
           this.InitParam(win);
         })
       }
     }
   
     // Enable the one-shot transition only between the detail page and the full-screen page; for other transitions (such as between the home page and the detail page), return undefined to use the system default animation.
     CustomTransition(from: NavContentInfo, to: NavContentInfo,
       operation: NavigationOperation): NavigationAnimatedTransition | undefined {
       let fromPortraitToLandscape: boolean = from.name === 'VideoDetailPage' && to.name === 'VideoFullscreenPage';
       let fromLandscapeToPortrait: boolean = from.name === 'VideoFullscreenPage' && to.name === 'VideoDetailPage';
       if (!fromPortraitToLandscape && !fromLandscapeToPortrait) {
         return undefined;
       }
       let fromParam: AnimateCallback = CustomTransition.GetInstance().GetAnimateParam(from.navDestinationId ?? '');
       let toParam: AnimateCallback = CustomTransition.GetInstance().GetAnimateParam(to.navDestinationId ?? '');
       if (fromParam.animation === undefined || toParam.animation === undefined) {
         return undefined;
       }
       return {
         timeout: 2000,
         transition: (transitionProxy: NavigationTransitionProxy) => {
           // Both sides of the transition execute their registered animations: isExit=true for the exiting side, isExit=false for the entering side.
           if (fromParam.animation) {
             fromParam.animation(operation === NavigationOperation.PUSH, true, transitionProxy);
           }
           if (toParam.animation) {
             toParam.animation(operation === NavigationOperation.PUSH, false, transitionProxy);
           }
         }
       };
     }
   
     build() {
       Navigation(this.pageStack) {
         Column({ space: 12 }) {
           Button('push VideoDetailPage')
             .width('80%')
             .onClick(() => {
               this.pageStack.pushPathByName('VideoDetailPage', null);
             })
         }
         .width('100%')
         .height('100%')
         .justifyContent(FlexAlign.Center)
       }
       .title('MainPage')
       .navDestination(this.pageMap)
       // Explicitly specify the single-column mode to prevent the Auto mode from switching to split layout after the window rotates to landscape.
       .mode(NavigationMode.Stack)
       .customNavContentTransition(this.CustomTransition)
       .width('100%')
       .height('100%')
     }
   
     @Builder
     pageMap(name: string) {
       if (name === 'VideoDetailPage') {
         VideoDetailPage()
       } else if (name === 'VideoFullscreenPage') {
         VideoFullscreenPage()
       }
     }
   }
   ```

![navigation-page-level-config-videoDemo](figures/navigation-page-level-config-videoDemo.gif)
