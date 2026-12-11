# Overview of CLI Commands for Agents

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b09e692fe2a985cba0032fc586c23d65a7bb28bf translatedAt=2026-12-10T08:46:40.355Z nl=1 -->

## Overview

Starting from API version 26.0.0, the command-line interface (CLI) lets agents invoke system commands. The commands are installed as standalone executables on the device, follow a common command specification, and return JSON results. They offer an alternative to ArkTS APIs for interacting with the system.

## Highlights

- **Consistent command syntax**: A common command and option format makes it easier for agents to use system capabilities.
- **Structured JSON output**: Commands return machine-readable results with error codes, reasons, and recommended actions.
- **Process independence**: CLI tools run as separate executables, independent of the caller's runtime. They are called from native code in the application.
- **Permission checks**: System permissions determine which CLI tools an application can access.

## Typical Scenarios

- **Starting an application from an agent**: Use `fork()` and `execvp()` in the application's native C/C++ code to run the CLI `start` command and start a component such as a [UIAbility](../reference/apis-ability-kit/js-apis-app-ability-uiAbility.md). Both [explicit startup](../application-models/explicit-implicit-want-mappings.md#matching-rules-of-explicit-want) and [implicit startup](../application-models/explicit-implicit-want-mappings.md#matching-rules-of-implicit-want) are supported.

> **NOTE**
>
> Both the CLI and the [aa tool](../tools/aa-tool.md#aa-commands) manage abilities, but they serve different purposes. CLI tools run as standalone executables on the device, accept long options, and return JSON. The aa tool runs remotely through hdc shell, accepts short options, and returns text. Use the CLI for in-app calls on PCs/2-in-1 devices that need JSON output. Use the aa tool for remote hdc debugging or for running commands on phones or tablets.

## Constraints

- **Device requirements**: CLI tools currently support only PCs/2-in-1 devices.
- **Permissions**: Requirements vary by command. See the documentation for each command and [Requesting CLI Access Permissions](cli-permission-guide.md).
- **Invocation**: On PCs/2-in-1 devices, use `fork()` and `execvp()` in native C/C++ code within the agent app. See [Invoking CLI Commands](cli-invocation-guide.md).