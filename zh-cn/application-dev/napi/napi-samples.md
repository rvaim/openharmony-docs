# NDK开发配套示例代码
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @liuhcunlin; @liudachuan3-->
<!--Designer: @liuhcunlin-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->

| 场景分类 | Sample名称 | 语言 | 场景介绍 |
| -------- | -------- | -------- | -------- |
| Node-API经典用例 | [NodeAPIApplicationScenario](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPIApplicationScenario) | ArkTS/C++ | 使用pthread_create创建新线程后通过napi_create_ark_runtime创建ArkTS运行环境。 |
| Node-API经典用例 | [NodeAPIAsynchronousTask](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPIAsynchronousTask) | ArkTS/C++ | 使用Node-API接口进行异步任务开发的Promise方式与callback方式。 |
| Node-API经典用例 | [NodeAPILoadModule](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPILoadModule) | ArkTS/C++ | 使用Node-API接口在主线程中进行系统模块加载与ArkTS单文件加载。 |
| Node-API经典用例 | [NodeAPILoadModuleWithInfo](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPILoadModuleWithInfo) | ArkTS/C++ | 使用napi_load_module_with_info接口进行模块加载。 |
| Node-API经典用例 | [NodeAPIObjectWrap](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPIObjectWrap) | ArkTS/C++ | 通过napi_wrap将ArkTS对象与Native的C++对象绑定，后续操作时再取回使用。 |
| Node-API经典用例 | [NodeAPISendable](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIClassicUseCases/NodeAPISendable) | ArkTS/C++ | 通过napi_wrap_sendable将Sendable ArkTS对象与Native的C++对象绑定。 |
| Node-API FAQ | [NodeAPICharacteristicErrorLog](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIFaqs/NodeAPICharacteristicErrorLog) | ArkTS/C++ | napi_add_env_cleanup_hook/napi_remove_env_cleanup_hook调用报错的处理方法。 |
| Node-API FAQ | [NodeAPIDeconstructInOrder](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIFaqs/NodeAPIDeconstructInOrder) | ArkTS/C++ | napi_wrap如何保证被wrap的对象按期望顺序析构。 |
| Node-API FAQ | [NodeAPIReleaseTsfn](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIFaqs/NodeAPIReleaseTsfn) | ArkTS/C++ | napi_threadsafe_function内存泄漏的处理方法。 |
| Node-API FAQ | [NodeAPIReturnErrorCode](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIFaqs/NodeAPIReturnErrorCode) | ArkTS/C++ | napi_get_uv_event_loop接口错误码说明。 |
| Node-API类型使用 | [NodeAPIArray](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIArray) | ArkTS/C++ | 使用Node-API接口进行array相关开发，在Node-API模块中直接操作ArkTS数组。 |
| Node-API类型使用 | [NodeAPIArraybuffer](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIArraybuffer) | ArkTS/C++ | ArrayBuffer数据类型相关的Node-API接口操作。 |
| Node-API类型使用 | [NodeAPIBasicDataTypes](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIBasicDataTypes) | ArkTS/C++ | Number等基础数据类型（IEEE 754双精度）相关的Node-API接口操作。 |
| Node-API类型使用 | [NodeAPIBigint](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIBigint) | ArkTS/C++ | BigInt任意精度整数数据类型相关的Node-API接口操作。 |
| Node-API类型使用 | [NodeAPIBuffer](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIBuffer) | ArkTS/C++ | Buffer二进制数据处理相关的Node-API接口操作。 |
| Node-API类型使用 | [NodeAPIClass](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIClass) | ArkTS/C++ | 使用Node-API接口处理ArkTS中的类（定义类、构造函数等）。 |
| Node-API类型使用 | [NodeAPICleanuphook](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPICleanuphook) | ArkTS/C++ | 进程退出时处理未释放资源：在Node-API模块注册清理钩子。 |
| Node-API类型使用 | [NodeAPICustomAsynchronousOperations](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPICustomAsynchronousOperations) | ArkTS/C++ | 使用Node-API的自定义异步操作功能，使ArkTS的使用更加灵活和高效。 |
| Node-API类型使用 | [NodeAPIDate](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIDate) | ArkTS/C++ | 使用Node-API中date相关接口处理ArkTS Date对象。 |
| Node-API类型使用 | [NodeAPIEnvironmentalLifeCycle](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIEnvironmentalLifeCycle) | ArkTS/C++ | 使用Node-API接口将特定数据与当前环境相关联（环境生命周期）。 |
| Node-API类型使用 | [NodeAPIError](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIError) | ArkTS/C++ | 使用Node-API接口进行错误处理开发，管理和响应运行错误。 |
| Node-API类型使用 | [NodeAPIExtendCapabilities](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIExtendCapabilities) | ArkTS/C++ | 扩展能力接口：提供额外接口进一步扩展Node-API的功能。 |
| Node-API类型使用 | [NodeAPIFunction](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIFunction) | ArkTS/C++ | 函数调用：从Node-API模块调用ArkTS函数并传递参数。 |
| Node-API类型使用 | [NodeAPILifeCycle](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPILifeCycle) | ArkTS/C++ | napi_value（ArkTS值的抽象类型）的生命周期管理。 |
| Node-API类型使用 | [NodeAPIMethodPromise](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIMethodPromise) | ArkTS/C++ | ArkTS返回值为promise时，在自己创建的ArkTS运行环境中的处理方式。 |
| Node-API类型使用 | [NodeAPIObject](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIObject) | ArkTS/C++ | 使用Node-API接口处理ArkTS对象的基本操作。 |
| Node-API类型使用 | [NodeAPIPrimitive](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIPrimitive) | ArkTS/C++ | Node-API模块与ArkTS基础类型（primitive）对象的交互。 |
| Node-API类型使用 | [NodeAPIPromise](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIPromise) | ArkTS/C++ | 使用Node-API接口处理异步操作（Promise）。 |
| Node-API类型使用 | [NodeAPIProperty](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIProperty) | ArkTS/C++ | 使用Node-API接口获取和设置ArkTS对象的属性。 |
| Node-API类型使用 | [NodeAPIString](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/NodeAPI/NodeAPIUse/NodeAPIString) | ArkTS/C++ | Node-API关于string的八个接口：实现Node-API模块与ArkTS字符串的交互。 |
| 应用信息获取 | [NativeBundleGuidelines](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/bmsSample/NativeBundleGuidelines) | ArkTS、C/C++ | 使用Native Bundle接口获取应用信息，演示在C/C++层读取appId、appIdentifier与设备类型。 |
| JSVM-API使用指引 | [UsageInstructionsOne](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsOne) | ArkTS/C++ | JSVM-API跨语言交互使用指引（一）：按照JSVM-API机制实现模块的注册和加载。 |
| JSVM-API使用指引 | [UsageInstructionsTwo](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo) | ArkTS/C++ | JSVM-API跨语言交互使用指引（二）：内存管理、堆统计与调试调优、版本号获取、严格相等判断等JSVM-API使用示例。 |
| JSVM-API调试观测 | [JsvmDebug](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmDebug) | ArkTS/C++ | JSVM-API调试与运行时观测：code cache、打开inspector、运行时任务、快照（snapshot）。 |
| JSVM-API跨语言交互 | [JsvmProcess](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmProcess) | ArkTS/C++ | 使用JSVM-API实现JS与C/C++交互的开发流程（模块注册与加载）。 |
| JSVM-API类型使用 | [JsvmAboutArray](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArray) | ArkTS/C++ | 使用JSVM-API接口进行数组（array）相关开发，在JSVM模块中直接操作数组。 |
| JSVM-API类型使用 | [JsvmAboutArraybuffer](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutArraybuffer) | ArkTS/C++ | ArrayBuffer数据类型相关的JSVM-API接口操作。 |
| JSVM-API类型使用 | [JsvmAboutBigint](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutBigint) | ArkTS/C++ | BigInt任意精度整数数据类型相关的JSVM-API接口操作。 |
| JSVM-API类型使用 | [JsvmAboutClass](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutClass) | ArkTS/C++ | 使用JSVM-API接口处理JavaScript中的类（定义类、构造函数等）。 |
| JSVM-API类型使用 | [JsvmAboutDate](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutDate) | ArkTS/C++ | 使用JSVM-API中date相关接口处理JavaScript Date对象。 |
| JSVM-API类型使用 | [JsvmAboutExternalArraybuffer](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutExternalArraybuffer) | ArkTS/C++ | 将外部内存（文件映射、硬件缓冲区等）封装为ExternalArraybuffer。 |
| JSVM-API类型使用 | [JsvmAboutObject](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutObject) | ArkTS/C++ | 使用JSVM-API接口处理JavaScript对象的基本操作。 |
| JSVM-API类型使用 | [JsvmAboutPrimitive](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutPrimitive) | ArkTS/C++ | JSVM模块与JavaScript基础类型（primitive）对象的交互。 |
| JSVM-API类型使用 | [JsvmAboutPromise](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutPromise) | ArkTS/C++ | 使用JSVM-API接口处理异步操作（Promise）。 |
| JSVM-API类型使用 | [JsvmAboutProperty](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutProperty) | ArkTS/C++ | 使用JSVM-API接口获取和设置JavaScript对象的属性。 |
| JSVM-API类型使用 | [JsvmAboutRawheap](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutRawheap) | ArkTS/C++ | JSVM-API堆内存管理：获取原始堆快照与监控堆内存阈值。 |
| JSVM-API类型使用 | [JsvmAboutString](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmAboutString) | ArkTS/C++ | 使用JSVM-API接口进行string字符串相关开发，实现JSVM模块与JavaScript字符串交互。 |
| JSVM-API类型使用 | [JsvmBasicDataTypes](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmBasicDataTypes) | ArkTS/C++ | JavaScript整数等基础数据类型相关的JSVM-API接口操作。 |
| JSVM-API类型使用 | [JsvmError](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmError) | ArkTS/C++ | 使用JSVM-API接口进行错误处理开发，管理和响应运行错误。 |
| JSVM-API类型使用 | [JsvmLifeCycle](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/JsvmLifeCycle) | ArkTS/C++ | JSVM_Value（JavaScript值的抽象类型）的生命周期管理。 |
