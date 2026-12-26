# HiDebug SharedHeapObjectUsedSize Error Codes

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @leiguangyu-->
<!--Designer: @mgce1-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=27a873d75ad22140a0469c9d624bf2be28080858 translatedAt=2026-12-14T11:43:27.281Z pushedAt=2026-12-16T07:53:35.314Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 11400104 VM Instance Exception

**Error Message**

VM instance exception.

**Description**

VM instance exception.

**Possible Causes**

1. The number of threads reaches the system upper limit, and thread creation fails.
2. The number of fds reaches the upper limit, and no more fds can be applied for.
3. The system memory is insufficient, and memory mapping fails.

**Solution**

1. Close the processes that are not in use temporarily, and wait for the system to reclaim resources before reallocation.
2. Restart the system to release all occupied resources at once.
