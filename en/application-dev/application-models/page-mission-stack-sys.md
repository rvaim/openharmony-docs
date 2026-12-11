---
kits: ["Ability Kit / Program Framework Service"]
description: "Introduces the page stack navigation relationship within a UIAbility component and the launch relationship of the mission chain (MissionList), explains the page stack return mechanism and several scenarios where the mission chain disconnects, helping system application developers understand inter-mission navigation logic."
keywords: [page stack, mission chain, MissionList, Navigator, mission management, system applications, return navigation]
doctype: guide
status: active
---
# Page Stack and MissionList (for System Applications Only)

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @littlejerry1-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=f92d5a4fab1366fe913ccd9c81db56ab439390df translatedAt=2026-12-09T08:06:43.056Z pushedAt=2026-12-10T11:18:24.856Z nl=1 -->

## Page Stack

A single UIAbility component can implement multiple pages and redirection between these pages. The redirection relationship inside the UIAbility component is called page stack, which is managed by the ArkUI framework. For example, Page1 -&gt; Page2 -&gt; Page3 of UIAbility1 and PageA -&gt; PageB -&gt; PageC of UIAbility2 in the figure below are two page stacks.

**Figure 1** Page stack  
![mission-record](figures/mission-record.png)

- A page stack is formed as follows (Steps 2, 3, 5, and 6 are page redirection and managed by ArkUI):
  1. Tap the home screen icon ([startAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startability)) to launch UIAbility1. The initial page of UIAbility1 is Page1.

  2. Touch a button on Page1. The [Navigator](../reference/apis-arkui/arkui-ts/ts-container-navigator.md) method is called to redirect you to Page2.

  3. Touch a button on Page2. The [Navigator](../reference/apis-arkui/arkui-ts/ts-container-navigator.md) method is called to redirect you to Page3.

  4. Tap a page button on Page3 ([startAbility()](../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#startability)) to navigate to UIAbility2. The initial page of UIAbility2 is PageA.

  5. Touch a button on PageA. The [Navigator](../reference/apis-arkui/arkui-ts/ts-container-navigator.md) method is called to redirect you to PageB.

  6. Touch a button on PageB. The [Navigator](../reference/apis-arkui/arkui-ts/ts-container-navigator.md) method is called to redirect you to PageC.

- The page stack return is as follows (Steps 1, 2, 4, and 5 are page redirection and managed by ArkUI):
  1. Touch the **Back** button on PageC of UIAbility2 to return to PageB.

  2. Touch the **Back** button on PageB of UIAbility2 to return to PageA.

  3. Touch the **Back** button on PageA of UIAbility2 to return to Page3 of UIAbility1.

  4. Touch the **Back** button on Page3 of UIAbility1 to return to Page2.

  5. Touch the **Back** button on Page2 of UIAbility1 to return to Page1 of UIAbility1.

  6. Touch the **Back** button on Page1 of UIAbility1 to return to the home screen.


## MissionList

As described above, you can keep touching the **Back** button on the page of Ability2 to return to a page of Ability1. The MissionList records the startup relationship between missions. If Ability1 starts Ability2 through **startAbility()**, a MissionList is formed: Ability1 -> Ability2. Therefore, when you touch the **Back** button on the initial page of Ability2, a page of Ability1 is displayed.

The mission startup relationship recorded by the MissionList may be broken in the following cases:

- A user moves a mission in the middle of the MissionList to the foreground.

  ![mission-chain1](figures/mission-chain1.png)

- A user deletes a mission in the MissionList.

  ![mission-chain2](figures/mission-chain2.png)

- A UIAbility singleton is repeatedly started by different missions (including other abilities or the home screen). For example, AbilityB in the figure below is a singleton.
  
  ![mission-chain3](figures/mission-chain3.png)
