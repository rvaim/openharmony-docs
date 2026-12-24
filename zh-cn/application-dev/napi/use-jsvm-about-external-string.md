---
kits: ["ArkTS Kit / 方舟编程语言"]
description: "介绍如何使用JSVM-API在Native侧Latin1或UTF16编码的字符串内存上直接创建外部JavaScript字符串，并通过copied参数确认创建结果。"
keywords: [OH_JSVM_CreateExternalStringLatin1, OH_JSVM_CreateExternalStringUtf16, 外部字符串, Latin1, UTF16, ISO-8859-1, UTF16-LE]
doctype: guide
status: active
---

# 使用JSVM-API接口提供Latin1/UTF16格式字符串相关开发
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @lijin1039-->
<!--Designer: @lijin1039-->
<!--Tester: @test_lzz-->
<!--Adviser: @k1ngqaquuu-->

## 简介

JSVM-API中新增创建和使用外部字符串的接口。

## 基本概念

在JSVM-API中，在用户提供的Latin1/UTF16格式字符串所在内存上直接创建对应的JavaScript字符串，和正常的JavaScript字符串能够进行同样的操作。

## 接口说明

| 接口                                   | 功能说明                       |
|----------------------------------------|--------------------------------|
| OH_JSVM_CreateExternalStringLatin1     | 使用ISO-8859-1编码的C字符串，创建一个外部的JavaScript字符串。  |
| OH_JSVM_CreateExternalStringUtf16      | 使用UTF16-LE编码的C字符串，创建一个外部的JavaScript字符串。  |

## 使用示例

JSVM-API接口开发流程参考[使用JSVM-API实现JS与C/C++语言交互开发流程](use-jsvm-process.md)，本文仅对接口对应C++相关代码进行展示。

### 创建外部字符串

cpp部分代码：

<!-- @[oh_jsvm_create_external_string](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/JSVMAPI/JsvmUsageGuide/UsageInstructionsTwo/externalstring/src/main/cpp/hello.cpp) -->

``` C++
#include <cstring>
#include <string>

static constexpr size_t STRING_BUF_SIZE = 10;
static char g_stringLatin1[] = "hello";
static char16_t g_stringUtf16[] = u"world";

static JSVM_Value TestExternalString(JSVM_Env env, JSVM_CallbackInfo info)
{
    JSVM_VM vm;
    OH_JSVM_GetVM(env, &vm);

    JSVM_HandleScope handleScope;
    OH_JSVM_OpenHandleScope(env, &handleScope);
    JSVM_Value jsStrLatin1 = nullptr;
    bool copied = true;
    char buf[STRING_BUF_SIZE];
    OH_JSVM_CreateExternalStringLatin1(env, g_stringLatin1, strlen(g_stringLatin1), nullptr, nullptr,
                                       &jsStrLatin1, &copied);
    OH_JSVM_GetValueStringUtf8(env, jsStrLatin1, buf, STRING_BUF_SIZE, nullptr);
    OH_LOG_INFO(LOG_APP, "created latin1 string is : %{public}s", buf);
    // 这里 copied 为 true 表示创建 external string 失败，否则表示创建成功
    OH_LOG_INFO(LOG_APP, "create external string result, copied : %{public}d", copied);
    copied = true;
    JSVM_Value jsStrUTF16 = nullptr;
    OH_JSVM_CreateExternalStringUtf16(env, g_stringUtf16, std::char_traits<char16_t>::length(g_stringUtf16),
                                      nullptr, nullptr, &jsStrUTF16, &copied);
    OH_JSVM_GetValueStringUtf8(env, jsStrUTF16, buf, STRING_BUF_SIZE, nullptr);
    OH_LOG_INFO(LOG_APP, "created utf16 string is : %{public}s", buf);
    // 这里 copied 为 true 表示创建 external string 失败，否则表示创建成功
    OH_LOG_INFO(LOG_APP, "create external string result, copied : %{public}d", copied);
    OH_JSVM_CloseHandleScope(env, handleScope);

    return nullptr;
}

static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = TestExternalString},
};
static JSVM_PropertyDescriptor descriptor[] = {
    {"testExternalString", nullptr, &param[0], nullptr, nullptr, nullptr, JSVM_DEFAULT},
};
const char *SRC_CALL_NATIVE = R"JS(testExternalString();)JS";
```

## 预期输出结果
```txt
created latin1 string is : hello
create external string result, copied : 0
created utf16 string is : world
create external string result, copied : 0
```
