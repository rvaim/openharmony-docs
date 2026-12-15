# Overview of Interactive Widgets
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->
<!-- md-trans-meta sourceCommit=f8a682fec17ba3b5405d09be7089a3f61d742fb5 translatedAt=2026-12-11T06:54:04.711Z nl=2 -->

Supported since API version 20, interactive widgets provide animation capabilities such as overflow animations, rich information notifications, and shallow interactions, greatly enhancing user experience.

## Scenarios

There are two types of interactive widgets: fun-based widget and scene-based widget.

### Fun-based Widget

Users can tap a fun-based widget to play a mini game. Currently, you can develop this feature only using innovative interactive widgets. For details, see [Developing a Fun-based Widget](arkts-ui-liveform-funinteraction-development.md).

**Figure 1** Example of a fun-based widget

![live-form-game-demo.gif](figures/live-form-game-demo.gif)

### Scene-based Widget

Scene-based widgets support scene animations. For example, a weather widget activates and triggers its weather animation effect when the weather changes to a thunderstorm. Once the animation ends, the widget reverts to its original display. For details, see [Developing a Scene-based Widget](arkts-ui-liveform-sceneanimation-development.md).

## Constraints
- As an enhancement of the widget functionality, interactive widgets cannot overly depend on animations.
<!--RP1--><!--RP1End-->