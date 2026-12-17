---
kits: ["ArkTS Kit"]
description: "Describes the definition and selection of resident task concurrency scenarios: a resident task has a runtime that can exceed 3 minutes, is bound to a thread, and has a small concurrency volume. Typical scenarios include the main logic thread of a game middleware platform, background model prediction, and hardware testing. It is recommended to use a Worker to execute the task on a background thread."
keywords: [resident task, Worker, game middleware platform, model prediction, hardware testing, background thread, task selection]
doctype: guide
status: active
---

# Overview of Concurrency in Resident Tasks
<!--Kit: ArkTS-->
<!--Subsystem: CommonLibrary-->
<!--Owner: @huanghello-->
<!--Designer: @weng-changcheng-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=955b34c7649c9325c4766e534488bf8ac5d5cd4b translatedAt=2026-12-09T09:00:37.613Z pushedAt=2026-12-11T09:11:05.855Z nl=1 -->

In application service development, time-consuming tasks (those lasting over 3 minutes) with low concurrency are best handled in background threads using Worker. This approach prevents such tasks from blocking the UI main thread, which could otherwise lead to performance issues such as frame loss and freezing, ultimately degrading user experience.

Persistent tasks are those that last significantly longer than transient tasks and may share the same lifecycle as the UI main thread. Unlike continuous tasks, persistent tasks are more tightly bound to their threads and typically have longer single-run durations (for example, over 3 minutes).

The following describes typical service scenarios for resident tasks.

| Service Scenario| Description|
| -------- | -------- |
| Game platform scenario| A child thread is launched to serve as the main logic thread for gaming services, whereas the UI thread is only responsible for rendering.|
| Long-duration task scenario | Long-running model prediction tasks in the background, hardware testing, and so on. |
