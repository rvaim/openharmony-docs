# Tabs Typical Scenario Development
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @Hu_ZeQi-->
<!--Designer: @Hu_ZeQi-->
<!--Tester: @gouyuanyuan-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=1e1ec63889cb3a67f99633cb5839aee4c21c8d6d translatedAt=2026-12-22T10:55:56.380Z pushedAt=2026-12-22T11:07:03.189Z nl=1 -->

The **Tabs** component is a common content switching container in ArkUI, providing rich navigation bar styles and interaction capabilities. To help developers better master how to use the **Tabs** component in various typical scenarios, this topic summarizes development guidance and code examples for typical scenarios such as navigation bar styles, switching interactions, and page caching, based on actual development requirements.

## Restricting the Scrolling of the Navigation Bar

  By default, the navigation bar is scrollable. On some pages that require multi-level classification of content, for example, when both bottom navigation and top navigation are used, the scroll effect of the bottom navigation bar may conflict with that of the top navigation bar. In this case, the scrolling of the bottom navigation bar needs to be restricted to improve user experience.
  
  **Figure 1** Restricting the scrolling of the bottom navigation bar

![restricted-navigation](figures/restricted-navigation.gif)


The attribute that controls the scrolling is [scrollable](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#scrollable). The default value is **true**, indicating that scrolling is allowed. To restrict swipe-to-switch tabs, set this attribute to **false**.

<!-- @[swipe_locked_tab_bar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/SwipeLockedTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.End }) {
  TabContent() {
    Column() {
      Tabs() {
        // Top navigation bar content
        // ...
      }
    }
    .backgroundColor('#ff08a8f1')
    .width('100%')
  }
  // The value of app.string.homepage in the resource file is "Home page".
  .tabBar($r('app.string.homepage'))

  // Other TabContent content: Discover, Recommend, My
  // ...
}
// ...
.scrollable(false)
```


## Fixed Navigation Bar

When the content categories are relatively fixed and not scalable, a fixed navigation bar can be used. For example, it can be used for the bottom navigation bar, which generally contains 3 to 5 categories. The fixed navigation bar cannot be scrolled or dragged. The tab bar width is evenly distributed among the categories.


  **Figure 2** Fixed navigation bar 

![fixed-navigation](figures/fixed-navigation.gif)


To use a fixed navigation bar, set the [barMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#barmode10) attribute of the **Tabs** component to **BarMode.Fixed** (default).

<!-- @[fixed_tab_bar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/FixedTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.End }) {
  // TabContent content: Home page, Discover, Recommend, My
  // ...
}
.barMode(BarMode.Fixed)
```


## Scrollable Navigation Bar

The top navigation bar or side navigation bar can be set to be scrollable if the screen width cannot fully accommodate all the tabs. With a scrollable navigation bar, users can reveal tabs beyond the visible area by touching or swiping on the navigation bar.


  **Figure 3** Scrollable navigation bar

![scrollable-navigation](figures/scrollable-navigation.gif)


To use a scrollable navigation bar, set the **barMode** attribute of the **Tabs** component to **BarMode.Scrollable**.

<!-- @[scrollable_tab_bar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/ScrollableTabBar.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.Start }) {
  // TabContent content: Following, Video, Game, Digital, Technology, Sports, Film, Humanities, Art, Nature, Military
  // ...
}
.barMode(BarMode.Scrollable)
```


## Customizing the Navigation Bar

The bottom navigation bar is generally used on the home page of an application. To deliver a more vibrant experience, you can customize the style of the navigation bar, combining use of text and icons to signify the tab content.


  **Figure 4** Custom navigation bar

![custom-navigation-bar](figures/custom-navigation-bar.png)


By default, the system uses an underscore (_) to indicate the active tab. For a custom navigation bar, you need to implement the corresponding style to distinguish active tabs from inactive tabs.


To customize the navigation bar, use the **tabBar** parameter and pass in to it custom function component styles in **CustomBuilder** mode. In this example, a custom function component **tabBuilder** is declared, and the input parameters include **title** (tab title), **targetIndex** (target index of the tab), **selectedImg** (image for the selected state), and **normalImg** (image for the unselected state). The UI display style is determined based on whether the value of **currentIndex** (index of the active tab) matches that of **targetIndex** (target index of the tab).

<!-- @[custom_tab_bar_style](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/CustomTabBar.ets) -->

``` TypeScript
@State currentIndex: number = 0;

@Builder
tabBuilder(title: ResourceStr, targetIndex: number, selectedImg: Resource, normalImg: Resource) {
  Column() {
    Image(this.currentIndex === targetIndex ? selectedImg : normalImg)
      .size({ width: 25, height: 25 })
    Text(title)
      .fontColor(this.currentIndex === targetIndex ? '#1698CE' : '#6B6B6B')
  }
  .width('100%')
  .height(50)
  .justifyContent(FlexAlign.Center)
}
```


Pass the custom function component to the **tabBar** attribute corresponding to the tab content and transfer the corresponding parameters.

<!-- @[set_custom_tab_bar_style](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/CustomTabBar.ets) -->

``` TypeScript
TabContent() {
  Column() {
    // The value of app.string.mine_content in the resource file is "My content".
    Text($r('app.string.mine_content'))  
  }
  .width('100%')
  .height('100%')
  .backgroundColor('#007DFF')
}
// The value of app.string.mine in the resource file is "My".
.tabBar(this.tabBuilder($r('app.string.mine'), 0, $r('app.media.mine_selected'), $r('app.media.mine_normal')))
```


## Switching to a Specified Tab

Non-custom navigation bars follow the default switching logic. If you are using a custom navigation bar, you must manually implement the logic for switching tabs so that when the user switches to a tab, the application displays the corresponding tab page.


  **Figure 5** Content page and tab bar not synced

![Content Page and Tab Bar Not Synced](figures/tabcontent_tabbar_not_sync.gif)

Since API version 18, the **Tabs** component supports the [onSelected](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#onselected18) event method. This method listens for index changes and passes the selected element's index value to **selectIndex**, enabling tab switching functionality.

<!-- @[content_page_tab_linkage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/ContentPageNoAndTabLinkage.ets) -->

``` TypeScript

// If needed as a page entry, uncomment @Entry and delete the export keyword.
// @Entry
@Component
export struct ContentPageNoAndTabLinkage {

  @State selectIndex: number = 0;
  @Builder tabBuilder(title: Resource, targetIndex: number) {
    Column() {
      Text(title)
        .fontColor(this.selectIndex === targetIndex ? '#1698CE' : '#6B6B6B')
    }
  }
  build() {
    NavDestination() {
      Column({ space: 12 }) {
        // ...
          Tabs({ barPosition: BarPosition.End }) {
            TabContent() {
              // The value of app.string.homepage_content in the resource file is "Home page content".
              Text($r('app.string.homepage_content')).width('100%').height('100%').backgroundColor('rgb(213,213,213)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value of app.string.homepage in the resource file is "Home page".
            }.tabBar(this.tabBuilder($r('app.string.homepage'), 0))

            TabContent() {
              // The value of app.string.discover_content in the resource file is "Discover content".
              Text($r('app.string.discover_content')).width('100%').height('100%').backgroundColor('rgb(112,112,112)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value of app.string.discover in the resource file is "Discover".
            }.tabBar(this.tabBuilder($r('app.string.discover'), 1))

            TabContent() {
              // The value of app.string.recommend_content in the resource file is "Recommend content".
              Text($r('app.string.recommend_content')).width('100%').height('100%').backgroundColor('rgb(39,135,217)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value of app.string.recommend in the resource file is "Recommend".
            }.tabBar(this.tabBuilder($r('app.string.recommend'), 2))

            TabContent() {
              // The value of app.string.mine_content in the resource file is "My content".
              Text($r('app.string.mine_content')).width('100%').height('100%').backgroundColor('rgb(0,74,175)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            }
            // The value of app.string.mine in the resource file is "My".
            .tabBar(this.tabBuilder($r('app.string.mine'), 3))
          }
          .animationDuration(0)
          .backgroundColor('#F1F3F5')
          .onSelected((index: number) => {
            this.selectIndex = index;
          })
        // ...
      }
      .width('100%')
      // ...
    }
    // ...
  }
}
```
  **Figure 6** Content page and tab bar synced

![Content Page and Tab Bar Synced](figures/tabcontent_tabbar_sync.gif)

To enable switching between content pages and tabs without swiping, you can pass **currentIndex** to the **index** parameter of **Tabs**. By changing the value of **currentIndex**, you can navigate to the content page corresponding to a specific index. Alternatively, use [TabsController](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabscontroller), which is the controller for the **Tabs** component, to manage switching of tabs. By using the **changeIndex** API of **TabsController**, you can set your application to display the tab content corresponding to the specified index.
<!-- @[switch_the_tab_specific_tab](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/ContentWillChange.ets) -->

``` TypeScript
// ...
  @State currentIndex: number = 2;
  @State currentAnimationMode: AnimationMode = AnimationMode.CONTENT_FIRST;
  private controller: TabsController = new TabsController();

  // ...
              Tabs({ barPosition: BarPosition.End, index: this.currentIndex, controller: this.controller }) {
                // ...
              }
              .animationDuration(0)
              .height(300)
              .animationMode(this.currentAnimationMode)
              .onChange((index: number) => {
                this.currentIndex = index;
              })

              // The value of app.string.ContentWillChange_animationMode in the resource file is "Dynamically modify animationMode".
              Button($r('app.string.ContentWillChange_animationMode')).width('50%').margin({ top: 20 })
                .onClick(()=>{
                  if (this.currentAnimationMode === AnimationMode.CONTENT_FIRST) {
                    this.currentAnimationMode = AnimationMode.ACTION_FIRST;
                  } else if (this.currentAnimationMode === AnimationMode.ACTION_FIRST) {
                    this.currentAnimationMode = AnimationMode.NO_ANIMATION;
                  } else if (this.currentAnimationMode === AnimationMode.NO_ANIMATION) {
                    this.currentAnimationMode = AnimationMode.CONTENT_FIRST_WITH_JUMP;
                  } else if (this.currentAnimationMode === AnimationMode.CONTENT_FIRST_WITH_JUMP) {
                    this.currentAnimationMode = AnimationMode.ACTION_FIRST_WITH_JUMP;
                  } else if (this.currentAnimationMode === AnimationMode.ACTION_FIRST_WITH_JUMP) {
                    this.currentAnimationMode = AnimationMode.CONTENT_FIRST;
                  }
                })

              // The value of app.string.ContentWillChange_changeIndex in the resource file is "Dynamically modify index".
              Button($r('app.string.ContentWillChange_changeIndex')).width('50%').margin({ top: 20 })
                .onClick(() => {
                  this.currentIndex = (this.currentIndex + 1) % 4;
                })

              Button('changeIndex').width('50%').margin({ top: 20 })
                .onClick(() => {
                  let index = (this.currentIndex + 1) % 4;
                  this.controller.changeIndex(index);
                })
```
  
  **Figure 7** Switching to a specific tab page

![Switching to a Specified Tab Page](figures/TabsChange.gif)

You can use the [onContentWillChange](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#oncontentwillchange12) API of the **Tabs** component to customize the interception callback. The interception callback function is called when a new page is about to be displayed. If the callback returns **true**, the tab can switch to the new page. If the callback returns **false**, the tab cannot switch to the new page and will remain on the current page.
  
<!-- @[custom_page_toggle_interception_events](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/ContentWillChange.ets) -->

``` TypeScript
Tabs({ barPosition: BarPosition.End, index: this.currentIndex, controller: this.controllerTwo }) {
  // ...
}
// ...
.onContentWillChange((currentIndex, comingIndex) => {
  if (comingIndex === 2) {
    return false;
  }
  return true;
})
```
  **Figure 8** Customizing the page switching interception event

![TabsChange3](figures/TabsChange3.gif)

## Supporting Aging-Friendly Design

In aging-friendly scenarios with large font sizes, the bottom tab bar offers a dialog box with large fonts for content display. When the component detects a large font setting, it constructs a long-press dialog box based on the configured text and icons. After the user long-presses the tab bar and then swipes in the dialog box to switch to the next tab, the dialog box updates with content of the new tab. Upon releasing, the dialog box closes and the UI switches to the corresponding tab page.

>  **NOTE** 
>
> The dialog box is applicable only to the bottom tab bar [BottomTabBarStyle](../reference/apis-arkui/arkui-ts/ts-container-tabcontent.md#bottomtabbarstyle9).

**Figure 9** Displaying an aging-friendly dialog box by long-pressing the bottom tab bar in an aging-friendly scenario

<!--RP2-->
![Aging-Friendly Design](figures/tabs11.png)

<!-- @[age_friendly_tab](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/AgeFriendlyTabs.ets) -->

``` TypeScript
import { abilityManager, Configuration } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { uiAppearance } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
const TAG: string = 'AgeFriendlyTabs';

// If needed as a page entry, uncomment @Entry and delete the export keyword.
// @Entry
@Component
export struct AgeFriendlyTabs {
  @State fontColor: string = '#182431';
  @State selectedFontColor: string = '#007DFF';
  @State currentIndex: number = 0;
  @State currentFontSizeScale: string = '';
  @State showBuilderTab: boolean = false;
  @State fontSize: number = 15;
  private darkModeKey: string[] = Object.keys(uiAppearance.DarkMode).filter(
    key => typeof uiAppearance.DarkMode[key] === 'number');

  async setFontScale(scale: number): Promise<void> {
    let configInit: Configuration = {
      fontSizeScale: scale,
    };
    abilityManager.updateConfiguration(configInit, (err: BusinessError) => {
      if (err) {
        hilog.error(DOMAIN, TAG, 'updateConfiguration fail, err: %{public}s', JSON.stringify(err));
        this.getUIContext().getPromptAction().showToast({ message: `scale:${scale}, err:${JSON.stringify(err)}` });
      } else {
        this.currentFontSizeScale = String(scale);
        if (scale > 1) {
          this.fontSize = 8;
        } else {
          this.fontSize = 15;
        }
        hilog.info(DOMAIN, TAG, 'updateConfiguration success.');
        this.getUIContext().getPromptAction().showToast({ message: `scale:${scale}, updateConfiguration success.` });
      }
    });
  }

  darkMode(isDarkMode: boolean): void {
    let mode: uiAppearance.DarkMode = uiAppearance.DarkMode.ALWAYS_LIGHT;
    if (isDarkMode) {
      mode = uiAppearance.DarkMode.ALWAYS_DARK;
    }
    if (mode == uiAppearance.getDarkMode()) {
      hilog.info(DOMAIN, TAG, `TitleDarkMode Set ${this.darkModeKey[mode]} successfully.`);
      return;
    }
    try {
      uiAppearance.setDarkMode(mode).then(() => {
        hilog.info(DOMAIN, TAG, `TitleDarkMode Set ${this.darkModeKey[mode]} successfully.`);
      }).catch((error: Error) => {
        hilog.error(DOMAIN, TAG, `TitleDarkMode Set ${this.darkModeKey[mode]} failed, ${error.message}`);
      });
    } catch (error) {
      let message = (error as BusinessError).message;
      hilog.error(DOMAIN, TAG, `TitleDarkMode Set dark-mode failed, ${message}`);
    }
  }

  build() {
    NavDestination() {
      Column() {
        Column() {
          Row() {
            Text(`current fontSizeScale:${this.currentFontSizeScale}`)
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
          }

          Row() {
            Button('1.75')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(1.75);
              })
            Button('2')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(2);
              })
          }.margin({ top: 25 })

          Row() {
            Button('3.2')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(3.2);
              })
            Button('1')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(1);
              })
          }

          Row() {
            // The value of app.string.Dark_mode in the resource file is "Dark mode".
            Button($r('app.string.Dark_mode'))
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                this.darkMode(true);
              })
            // The value of app.string.Light_mode in the resource file is "Light mode".
            Button($r('app.string.Light_mode'))
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                this.darkMode(false);
              })
          }
        }.alignItems(HorizontalAlign.Start)

        Column() {
          Tabs({ barPosition: BarPosition.End }) {
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Pink)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'OverLength'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Yellow)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'SixLine'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Blue)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Blue'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Green)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Green'))
          }
          .vertical(false)
          .scrollable(true)
          .barMode(BarMode.Fixed)
          .onChange((index: number) => {
            hilog.info(DOMAIN, TAG, index.toString());
          })
          .width('100%')
          .backgroundColor(0xF1F3F5)
        }.width('80%').height(200)
        .margin({ top: 200 })
      }.width('100%')
    }
  }
}
```
<!--RP2End-->

## Controlling the Number of Cached Pages

Since API version 19, developers can use the [cachedMaxCount](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#cachedmaxcount19) API to set the maximum number of cached child components and the cache mode. By default, when **Tabs** is created, all TabContent components are preloaded at once, and loaded pages are not released, which may cause performance and memory issues. At this point, you can set the [cachedMaxCount](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#cachedmaxcount19) attribute to control the number of cached pages. After this attribute is set, pages are not preloaded; instead, a lazy loading mechanism is used (pages are loaded only when switched to). When switching pages, the configured [TabsCacheMode](../reference/apis-arkui/arkui-ts/ts-container-tabs.md#tabscachemode19) determines whether to retain the cache or release the page.

>  **NOTE** 
>
> - When **TabsCacheMode** is set to **CACHE_BOTH_SIDE**, the currently displayed child component and the adjacent components on both sides are cached.
>
> - When **TabsCacheMode** is set to **CACHE_LATEST_SWITCHED**, the currently displayed child component and the most recently switched child component are cached.
>
> - If a page switching animation is enabled and users switch directly from page 1 to page 3, the animation will include page 2, causing it to be temporarily loaded. If page 2 falls outside the cache range, it will be released immediately after the page switching animation completes.

**Figure 10** Page switching by clicking the yellow button with page caching enabled

![cachedMaxCount2](figures/cachedMaxCount1.gif)
<!-- @[number_of_caches_tabBar](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ScrollableComponent/entry/src/main/ets/pages/tabs/NumberOfCachesTabBar.ets) -->

``` TypeScript

// If needed as a page entry, uncomment @Entry and delete the export keyword.
// @Entry
@Component
export struct NumberOfCachesTabBar {
  build() {
    // ...
          Tabs({ barPosition: BarPosition.Start }) {
            TabContent() {
              MyComponent({ color: '#00CB87' })
            }.tabBar(SubTabBarStyle.of('green'))

            TabContent() {
              MyComponent({ color: '#007DFF' })
            }.tabBar(SubTabBarStyle.of('blue'))

            TabContent() {
              MyComponent({ color: '#FFBF00' })
            }.tabBar(SubTabBarStyle.of('yellow'))

            TabContent() {
              MyComponent({ color: '#E67C92' })
            }.tabBar(SubTabBarStyle.of('pink'))

            TabContent() {
              MyComponent({ color: '#FF0000' })
            }.tabBar(SubTabBarStyle.of('red'))
          }
          .width(360)
          .height(296)
          .backgroundColor('#F1F3F5')
          .cachedMaxCount(2, TabsCacheMode.CACHE_BOTH_SIDE)
          // ...
  }
}

@Component
struct MyComponent {
  private color: string = '';

  aboutToAppear(): void {
    console.info('aboutToAppear backgroundColor:' + this.color);
  }

  aboutToDisappear(): void {
    console.info('aboutToDisappear backgroundColor:' + this.color);
  }

  build() {
    Column()
      .width('100%')
      .height('100%')
      .backgroundColor(this.color)
  }
}
```
Based on the preceding example code, the caching behavior in different scenarios is as follows:

1. As shown in Figure 11, the default page switching animation is enabled and the **CACHE_BOTH_SIDE** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1\~3 are cached. Subsequently switching to the red page releases TabContent1 and TabContent2, while TabContent3\~5 are cached.

   **Figure 11** Default page switching animation in CACHE_BOTH_SIDE mode

   ![cachedMaxCount1](figures/cachedMaxCount1.png)

2. As shown in Figure 12, the default page switching animation is enabled and the **CACHE_LATEST_SWITCHED** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached while TabContent2 is released. Subsequently switching to the red page caches TabContent1, TabContent3, and TabContent5, while releasing TabContent4.

   **Figure 12** Default page switching animation in CACHE_LATEST_SWITCHED mode

   ![cachedMaxCount2](figures/cachedMaxCount2.png)

3. As shown in Figure 13, the page switching animation is disabled and the **CACHE_BOTH_SIDE** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached. Subsequently switching to the red page caches TabContent3 and TabContent5, while releasing TabContent1.

   **Figure 13** CACHE_BOTH_SIDE mode with the page switching animation disabled

   ![cachedMaxCount3](figures/cachedMaxCount3.png)

4. As shown in Figure 14, the page switching animation is disabled and the **CACHE_LATEST_SWITCHED** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached. Subsequently switching to the red page caches TabContent1, TabContent3, and TabContent5.

   **Figure 14** CACHE_LATEST_SWITCHED mode with the page switching animation disabled

   ![cachedMaxCount4](figures/cachedMaxCount4.png)

## Samples

For more details about the implementation of **Tabs**, see the following example:

- [Common Components and Layouts](https://gitcode.com/openharmony/codelabs/tree/master/ETSUI/ArkTSComponents)
<!--RP1--><!--RP1End-->