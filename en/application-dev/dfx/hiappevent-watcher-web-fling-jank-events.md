# ArkWeb Fling Jank Event Overview

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @pxlstrong-->
<!--Designer: @pxlstrong-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=7071900742d70ceb8a12df8f444ab5c138ba6370 translatedAt=2026-12-11T06:54:04.711Z nl=2 -->

## Introduction
[ArkWeb](../web/web-component-overview.md) provides the `Web` component for displaying web page content in apps, offering developers extensive control over web page behavior. Page scrolling generally consists of two phases: drag fling and fling. Drag fling refers to scrolling while touching the screen. Fling refers to the page continuing to scroll at a certain speed after the finger leaves the screen. Starting from API version 23, you can subscribe to ArkWeb fling jank events. When a user scrolls a web page in an app and a fling jank occurs with a stutter duration of 50 ms or longer, it is identified as an ArkWeb fling jank, and related jank data is generated.

This topic describes the ArkWeb fling jank event detection principles, fields, and specifications. For details about how to use the HiAppEvent APIs to subscribe to ArkWeb fling jank events, see the following documents:

- [Subscribing to ArkWeb Fling Jank Events (ArkTS)](hiappevent-watcher-web-fling-jank-events-arkts.md)

> **NOTE**
>
> ArkWeb fling jank events provide only the **web_id** of the **Web** component where frame freeze occurs, the maximum duration of frame drops, and other related data. You can use **web_id** to obtain the URL of the web page where frame drops occur by referring to the sample code in "Subscribing to ArkWeb Fling Jank Events (ArkTS)". Then, use [DevTools](../web/web-debugging-with-devtools.md) to reproduce the problem and locate the root cause.
>
> Since API version 23, ArkWeb fling jank events can be subscribed to using HiAppEvent in [application clones](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/app-clone), atomic services, and [input method applications](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/inputmethod-application-guide).

## Detection Principles

After the rendering and drawing are complete, ArkWeb generates a buffer and sends it to the graphics buffer. The graphics side obtains the buffer and displays it. During the flinging phase, the time difference between the two buffer exchanges between ArkWeb and the graphics side is checked to determine whether a timeout or a frame drop occurs on the ArkWeb side.

## params

The following table describes the **params** property of the ArkWeb fling jank events.

| Name| Type| Description|
| -------- | -------- | -------- |
| start_time | number | Start time of the fling effect, which is a timestamp.|
| duration | number | Duration of the fling effect, in ms.|
| web_id | number | Web ID of the component where frame drops occur.|
| max_app_frame_time | number | Maximum duration of consecutive frame drops during a fling, in ms.|
