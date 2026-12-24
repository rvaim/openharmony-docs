# Dynamic Import
<!--Kit: Common-->
<!--Subsystem: Demo&Sample-->
<!--Owner: @mgy917-->
<!--Designer: @jiangwensai-->
<!--Tester: @Lyuxin-->
<!--Adviser: @huipeizi-->
<!-- md-trans-meta sourceCommit=0d60b879e4b48a90384ba4313f410f462acd83be translatedAt=2026-12-19T03:44:40.167Z nl=1 -->

## Overview

Importing modules before they are needed can slow page loading and consume memory unnecessarily. For example, when the main page uses the **Navigation** component, it loads subpage modules by default. If a subpage uses the **Web** component, its shared libraries are loaded before the user navigates to that subpage.

Use dynamic import to load modules on demand rather than loading all of them when the user enters the main page. This makes the application more flexible and improves performance.

### Static Import

With static import, the main page imports the subpage component and uses a button to navigate to it. The following example uses a static `import` statement to load the subpage component.

1. Create a subpage, add a **Web** component, and load an online HTML5 page.

   ```ts
   import { webview } from '@kit.ArkWeb';

   @Builder
   export function buildPage() {
     WebViewPage()
   }

   @Component
   export struct WebViewPage {
     webController: WebviewController = new webview.WebviewController();
     url: string = 'https://gitcode.com/harmonyos-cases/cases';

     aboutToAppear(): void {
       webview.WebviewController.initializeWebEngine();
       webview.WebviewController.prepareForPageLoad(this.url, true, 2);
     }

     build() {
       Column() {
         Web({ src: this.url, controller: this.webController })
       }
     }
   }
   ```

2. Add the **Web** component created in the previous step as a subpage of the **Navigation** component on the main page.

   ```ts
   import { WebViewPage } from './WebViewPage';

   @Entry
   @Component
   export struct Page1 {
     pageStack: NavPathStack = new NavPathStack();

     @Builder
     pageMap() {
       NavDestination() {
         WebViewPage()
       }
     }

     build() {
       Stack() {
         Navigation(this.pageStack) {
           Column() {
             Button('Load Page')
               .onClick(() => {
                 this.pageStack.pushPath({ name: "" });
               })
               .margin({
                 top:30
               })
           }
           .height('100%')
           .width('100%')
         }.navDestination(this.pageMap)
       }
     }
   }
   ```

After building and running the application, capture a trace using the [Profiler tool in DevEco Studio](application-performance-analysis.md), as shown in Figure 1. The main page takes **22.9 ms** to load, from **DispatchTouchEvent** (the user taps to open the page) to **sendCommands** (the system is notified to start rendering it). The **load page** event accounts for **19 ms**. Although the main page does not use a **Web** component, loading `libwebview_napi.z.so` takes about **12 ms**. If the user stays on the main page, initializing that library adds load time and uses memory without serving any immediate purpose.

Figure 1. Main page trace with static import

![Main page trace with static import](figures/dynamic_import_normal_1.PNG)

### Dynamic Import

Loading all subpage modules at once can slow down the main page. Use dynamic import to load a subpage component only when the user navigates to it. The following example implements the same navigation flow using `import()`.

```ts
@Entry
@Component
export struct Page2 {
  pageStack: NavPathStack = new NavPathStack();
  @BuilderParam page: ESObject;

  @Builder
  pageMap() {
    NavDestination() {
      this.page();
    }
  }

  build() {
    Navigation(this.pageStack) {
      Column() {
        Button('Load Page')
          .onClick(async () => {
            import('./WebViewPage').then((result: ESObject) => {
              this.page = result.buildPage;
              this.pageStack.pushPath({ name: '' });
            })
          })
          .margin({
            top: 30
          })
      }
      .height('100%')
      .width('100%')
    }
    .navDestination(this.pageMap)
  }
}
```

Instead of statically importing the subpage, the main page loads it from the button's click handler and navigates to it using `NavPathStack.pushPath()`. After building and running the application, capture a trace using DevEco Studio Profiler. As shown in red in Figure 2, the main page loads in **7.9 ms**, **15 ms** less than with static import. The **load page** event takes about **4.3 ms**.

The trace also shows that loading `libwebview_napi.z.so` no longer takes time on the main page. Instead, the application immediately starts building the main page components, as indicated by **Build[page]**. The WebView library loads only when the user opens the subpage, as shown in white in Figure 3. This reduces unnecessary load time and memory usage on the main page.

Figure 2. Main page trace with dynamic import

![Main page trace with dynamic import](figures/dynamic_import_dynamic_1.PNG)

Figure 3. Subpage trace with dynamic import

![Subpage trace with dynamic import](figures/dynamic_import_dynamic_2.PNG)

### Performance Comparison

| Loading method | Main page load time | Shared library load time on the main page |
| --- | ---: | ---: |
| Static import | 22.9 ms | 12 ms |
| Dynamic import | 7.9 ms | 0 ms |

## Summary

Dynamic import loads subpages on demand, reducing main page load time and improving application performance and responsiveness. Consider using dynamic import for subpages that users do not need immediately or that may use a large amount of memory.

## References

[Dynamic Import](../arkts-utils/arkts-dynamic-import.md)
