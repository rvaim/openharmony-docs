---
kits: ["ArkTS Kit"]
description: "Introduces the overall architecture and core capabilities of the ArkTS runtime: covering the four major subsystems of Core, Execution, Compiler, and Runtime, providing an interpreter, AOT and JIT execution modes, GC memory management, the standard library, and Node-API cross-language invocation, supporting efficient running of ArkTS, TS, and JS applications."
keywords: [ArkTS runtime, runtime architecture, interpreter, AOT, JIT, Ark bytecode, garbage collection, memory management, Node-API, cross-language invocation]
doctype: guide
status: active
---

# Overview of ArkTS Runtime
<!--Kit: ArkTS-->
<!--Subsystem: ArkCompiler-->
<!--Owner: @xiongluo96-->
<!--Designer: @xiongluo96-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=955b34c7649c9325c4766e534488bf8ac5d5cd4b translatedAt=2026-12-09T08:36:03.309Z pushedAt=2026-12-11T03:36:23.068Z nl=1 -->

ArkTS Runtime is the default language runtime for applications on OpenHarmony. It supports the bytecode of ArkTS, TS, and JS languages and related standard libraries. It provides the interpreter, Ahead-of-Time (AOT), and Just-In-Time (JIT) for efficient execution, and implements comprehensive cross-language APIs via [Node-API](../napi/napi-introduction.md), supporting multi-language hybrid development.

ArkTS Runtime is primarily composed of four subsystems:

- **Core subsystem**: consists of the foundational runtime libraries that are language-agnostic, including the File component that carries bytecode, the Tooling component that supports Debugger functionality, and the Base library component responsible for adapting system calls.

- **Execution subsystem**: includes the interpreter for executing Ark bytecode, fast-path inline caches, and [file-based modular management for runtime execution](module-principle.md).

- **Compiler subsystem**: includes the stub compiler, an IR-based compilation optimization framework, an AOT static compiler, and an experimental JIT dynamic compiler.

- **Runtime subsystem**: includes the following modules related to the execution of ArkTS/TS/JS:

  - Memory management: object allocator and [garbage collector](gc-introduction.md) (CMS-GC and Partial-Compressing-GC for concurrent marking and partial memory compression)

  - Analysis tools: DFX, and profiling tools for CPU and heap analysis

  - Concurrency management: Ark bytecode file manager in the actor model

  - Standard libraries: standard libraries defined by ECMAScript, efficient container libraries, and object models
  
  - Other: asynchronous work queues, and Node-API that interact with C++
