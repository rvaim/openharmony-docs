# Kernel Enhance Kit
<!--Kit: Kernel Enhance Kit-->
<!--Subsystem: Kernel-->
<!--Owner: @gatieme-->
<!--Designer: @tanyihua-->
<!--Tester: @panny060-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=6186bcaa40cd082acd9595da23541a148c2e75aa translatedAt=2026-12-09T01:16:52.044Z pushedAt=2026-12-11T01:55:50.291Z nl=1 -->

Kernel Enhance Kit provides system kernel-level enhancements, supporting Quality of Service (QoS), Purgeable Memory management, and Gewu service. Purgeable Memory refers to the purgeable memory mechanism within memory management, and the Gewu service is a high-performance service component for on-device AI inference. This kit is intended for scenarios that require fine-grained control over system resource scheduling, memory reclamation, and on-device inference performance, helping you manage task priorities and system resource allocation more efficiently, thereby improving application runtime efficiency and responsiveness.

- ArkTS API<!--kernel-arkts-->
  - [@ohos.meminfo (Memory Hardware Information)](js-apis-meminfo.md)
- C API<!--kernel-c-->
  - Modules<!--kernel-module-->
    - [QoS](capi-qos.md)
    - [memory](capi-memory.md)
  - Header Files<!--kernel-headerfile-->
    - [qos.h](capi-qos-h.md)
    - [purgeable_memory.h](capi-purgeable-memory-h.md)
  - Structs<!--kernel-struct-->
    - [OH_QoS_GewuCreateSessionResult](capi-qos-oh-qos-gewucreatesessionresult.md)
    - [OH_QoS_GewuSubmitRequestResult](capi-qos-oh-qos-gewusubmitrequestresult.md)
    - [PurgMem](capi-memory-purgmem.md)