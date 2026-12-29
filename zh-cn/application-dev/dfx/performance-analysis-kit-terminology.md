# Performance Analysis Kit术语

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @mzyan-->
<!--Designer: @liyueric-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

## A

### Address Sanitizer (ASan)；内存地址消毒器

ASan用于检测非法地址访问。

### Anonymous Pages；匿名页

匿名页（Anonymous Pages）指的是不对应任何具体文件的内存页，通常是堆栈或堆分配的结果。

### AppFreeze；应用冻屏

用户在使用应用时，如果出现点击无反应或应用无响应等情况，并且持续时间超过一定限制，就会被定义为应用冻屏（AppFreeze），即应用无响应或卡死。

## B

### Background Task；后台任务

后台任务指用户不直接操作界面的情况下，应用在后台执行的操作或服务，如下载、同步或播放音乐等。

## C

### Call Stack；调用栈

记录线程执行到当前现场（如崩溃、冻屏等）的函数调用顺序。具体说明请参见[调用栈帧内容说明](cppcrash-guidelines.md#一般故障场景日志规格)和[JS混合栈帧内容说明](cppcrash-guidelines.md#一般故障场景日志规格)。

### Clean Pages；干净页

干净页（Clean Pages）指的是未被修改过的或者已经从磁盘正确同步过来的页面。

### CPP Crash；CPP代码崩溃

进程C++代码未处理posix崩溃异常信号时导致的异常退出，其中异常信号包含如下：

| 信号值(signo) | 信号 | 解释 | 触发原因 |
| -------- | -------- | -------- | -------- |
| 4 | SIGILL | 非法指令。 | 进程执行了非法、格式错误、未知或特权指令。 |
| 5 | SIGTRAP | 断点或陷阱异常。 | 异常或trap指令发生。 |
| 6 | SIGABRT | 进程终止。 | 进程异常终止，通常为进程自身调用标准函数库的abort()函数。 |
| 7 | SIGBUS | 非法内存访问。 | 进程访问了未对齐或者不存在的物理地址。 |
| 8 | SIGFPE | 浮点异常。 | 进程执行了错误的算术运算，如除数为0、浮点溢出、整数溢出等。 |
| 11 | SIGSEGV | 无效内存访问。 | 进程访问了无效内存引用。 |
| 16 | SIGSTKFLT | 栈错误。 | 处理器执行了错误的栈操作，如栈空时弹出、栈满时压入。 |
| 31 | SIGSYS | 错误的系统调用。 | 系统调用时使用了错误或非法参数。 |

## D

### Dirty Pages；脏页

脏页（Dirty Pages）指的是已经被修改过但还没有写回到磁盘上的缓存页面。

## F

### File-backed Pages；文件页

文件页（File-backed Pages）指的是映射自具体文件的数据页，比如程序文本、共享库等。

### Foreground Task；前台任务

前台任务指用户当前正在主动使用、界面可见并优先占用系统资源的应用或服务。

### Frame Drop；丢帧

丢帧指在视频播放、游戏渲染或图像采集过程中，因系统性能不足、硬件限制或软件问题导致帧率低于预期，造成画面卡顿或数据丢失的现象。技术角度上讲丢帧是指单帧绘制时长超过1000ms/刷新率，导致设备不能按照刷新率绘帧的现象。丢帧与单帧绘制时长的关系主要体现在：单帧绘制时长超过显示设备的刷新周期（如16.7ms/帧）会导致丢帧。

### Frame Rate；帧率

帧率为每秒显示或处理的图像帧数。

## G

### GWP-ASan；采样式内存地址消毒器

GWP-ASan是一种原生内存分配器功能，支持检测内存释放后使用和堆缓冲区溢出问题。

## H

### Hardware-Assisted Address Sanitizer (HWASan)；硬件辅助内存地址消毒器

HWASan是Clang LLVM提供的一套内存错误检测系统，用来检测C/C++中常见的内存访问错误，相比ASan，它在性能和内存开销上有不小提升。

### Hardware Composer (HWC)；硬件合成器

HWC指专用硬件辅助系统，主要用于多图层叠加送显。

## I

### Invisible Animation；不可见动效

不可见动效指在界面中不直接呈现给用户，但用于增强交互反馈或状态过渡的动画效果，如页面切换时的滑动。

## J

### JS Crash；JS/ArkTS代码崩溃

应用JS/ArkTS代码执行过程中发生的未捕获异常或错误，应用会因为无法继续正常运行而直接崩溃。

## L

### Log Version；log版本

log版本是指开启日志记录功能的系统版本。该版本会捕获应用运行状态、系统错误及调试信息等关键数据，支持通过HDC工具或第三方应用进行查看与分析，旨在协助开发者高效完成系统调试与性能优化。

在设备中，点击“设置”-&gt;搜索关键字“关于本机”-&gt;“软件版本”进行查看，log版本会以“log”结尾。如：BRA-AL00 5.0.0.36(C00E15R4P92log)是log版本。

### Low Temperature Polycrystalline Oxide (LTPO)；低温多晶氧化物

LTPO是OLED屏背板的一种驱动技术。LTPO屏支持1~120Hz的自适应刷新率，使应用在需要高刷新率的场景下提升流畅性，而在视频、静止等场景中使用低刷新率降低显示功耗，延长电池续航。通常用“LTPO”指代自适应刷新率技术。

## M

### minidump；轻量化内存转储文件

minidump（Mini Dump）指的是进程崩溃时生成的微型转储文件，包含了进程崩溃时的寄存器、线程、栈内存等信息。当前系统侧最大支持回溯400个线程。

## N

### Native Malloc Detail (NMD)；原生内存分配详情

NMD指的是进程的jemalloc快照详细信息。

### Nolog Version；nolog版本

nolog版本是指关闭日志记录功能的系统版本。该版本不记录系统运行时信息，资源开销更低、运行速度更快；但由于缺少日志数据，开发者进行系统调试与性能优化的难度较高。

在设备中，点击“设置”-&gt;搜索关键字“关于本机”-&gt;“软件版本”进行查看，nolog版本号末尾不带有“log”关键字。如：BRA-AL00 5.0.0.36(C00E15R4P92)是nolog版本。

## P

### Proportional Set Size (PSS)；比例分摊内存

PSS指的是进程实际占用的物理内存总量。计算方式为：将共享内存按使用该内存的进程数量进行分摊后，再将其与进程私有内存相加。

## R

### Redundant Drawing；冗余绘制

冗余绘制是指界面中存在被其他图层遮挡或多次重复渲染的图层，导致系统在同一像素上进行多次无效绘制，浪费GPU资源并可能引起卡顿。

### Resident Set Size (RSS)；常驻内存

RSS指的是进程中实际驻留在物理内存中的大小。

## T

### Thread Sanitizer (TSan)；线程消毒器

TSan是一个检测数据竞争的工具，具体使用方式请参见[TSan检测](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-tsan-detection)。

## U

### Undefined Behavior Sanitizer (UBSan)；未定义行为消毒器

UBSan可以检测代码中出现的未定义行为，帮助用户清除未定义行为引起运行时的错误。

## V

### Virtual Set Size (VSS)；虚拟内存

VSS指的是进程虚拟内存的大小，无论映射到该进程地址空间的内存区域是否实际存在于物理内存中，均计入统计。
