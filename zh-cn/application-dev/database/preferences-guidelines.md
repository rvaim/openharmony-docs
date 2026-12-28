# 通过用户首选项实现数据持久化 (C/C++)
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @cuile44-->
<!--Designer: @cuile44-->
<!--Tester: @yippo; @logic42-->
<!--Adviser: @ge-yafang-->

## 场景介绍
用户首选项（Preferences）模块主要提供轻量级Key-Value操作，支持本地存储少量数据，数据存储在文件和内存中，访问速度快。如果存在大量数据场景，请考虑使用键值型数据库或关系型数据库。

## 约束限制
- API version 18之前：ArkTS API仅支持[XML存储模式](./data-persistence-by-preferences.md#xml存储)；C API仅支持[GSKV存储模式](./data-persistence-by-preferences.md#gskv存储)；存储模式互不兼容，不支持ArkTS和C API操作同一个Preferences实例。
- API version 18及之后：ArkTS和C API均支持XML和GSKV双模式；ArkTS和C API使用相同的存储模式时，可以正常操作同一Preferences实例；禁止ArkTS和C API选择不同的存储模式，来操作同一个Preferences实例。
- Key的最大长度限制为1024个字节，Value的最大长度限制为16MB。

## 添加动态链接库

CMakeLists.txt中添加以下lib。

```txt
libohpreferences.so
```

## 引用头文件

<!--@[preferences_include](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
``` C++
#include <database/preferences/oh_preferences.h>
#include <database/preferences/oh_preferences_err_code.h>
#include <database/preferences/oh_preferences_option.h>
#include <database/preferences/oh_preferences_value.h>
```

## 开发步骤
下列实例展示如何通过Preferences实现对键值数据的修改与持久化。
1. 创建并配置PreferencesOption对象。<br/>
   使用[OH_PreferencesOption_Create()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_create)创建对象，分别通过[OH_PreferencesOption_SetFileName()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_setfilename)、[OH_PreferencesOption_SetDataGroupId()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_setdatagroupid)、[OH_PreferencesOption_SetBundleName()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_setbundlename)和[OH_PreferencesOption_SetStorageType()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_setstoragetype)设置名称、应用组ID、包名和存储模式。
   配置使用完毕后，调用[OH_PreferencesOption_Destroy()](../reference/apis-arkdata/capi-oh-preferences-option-h.md#oh_preferencesoption_destroy)销毁配置选项实例。
2. 打开Preferences实例。<br/>
   调用[OH_Preferences_Open()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_open)打开实例；使用完毕后，调用[OH_Preferences_Close()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_close)关闭实例。
   <!--@[PreferencesOpen](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 1. 创建Preferences配置选项。
   OH_PreferencesOption *option = OH_PreferencesOption_Create();
   if (option == nullptr) {
       // 错误处理
   }
   // 设置Preferences配置选项的文件名称。
   int ret = OH_PreferencesOption_SetFileName(option, "testdb");
   if (ret != PREFERENCES_OK) {
       (void)OH_PreferencesOption_Destroy(option);
       // 错误处理
   }
   // 设置Preferences配置选项的应用组ID。
   ret = OH_PreferencesOption_SetDataGroupId(option, "");
   if (ret != PREFERENCES_OK) {
       (void)OH_PreferencesOption_Destroy(option);
       // 错误处理
   }
   // 设置Preferences配置选项的包名称。
   ret = OH_PreferencesOption_SetBundleName(option, "com.example");
   if (ret != PREFERENCES_OK) {
       (void)OH_PreferencesOption_Destroy(option);
       // 错误处理
   }
   // 设置Preferences配置选项的存储模式，需要注意的是，设置之前需要调用OH_Preferences_IsStorageTypeSupported接口判断当前平台是否支持需要选择的模式。
   bool isGskvSupported = false;
   ret = OH_Preferences_IsStorageTypeSupported(Preferences_StorageType::PREFERENCES_STORAGE_GSKV, &isGskvSupported);
   if (ret != PREFERENCES_OK) {
       (void)OH_PreferencesOption_Destroy(option);
       // 错误处理
   }
   if (isGskvSupported) {
       ret = OH_PreferencesOption_SetStorageType(option, Preferences_StorageType::PREFERENCES_STORAGE_GSKV);
       if (ret != PREFERENCES_OK) {
           (void)OH_PreferencesOption_Destroy(option);
           // 错误处理
       }
   } else {
       ret = OH_PreferencesOption_SetStorageType(option, Preferences_StorageType::PREFERENCES_STORAGE_XML);
       if (ret != PREFERENCES_OK) {
           (void)OH_PreferencesOption_Destroy(option);
           // 错误处理
       }
   }
   // 2. 打开一个Preferences实例。
   int errCode = PREFERENCES_OK;
   OH_Preferences *preference = OH_Preferences_Open(option, &errCode);
   // option使用完毕后可直接释放，释放后需要将指针置空。
   (void)OH_PreferencesOption_Destroy(option);
   option = nullptr;
   if (preference == nullptr || errCode != PREFERENCES_OK) {
       // 错误处理
   }
   // option使用完毕后删除配置选项
   errCode = OH_Preferences_DeletePreferences(option);
   if (errCode != PREFERENCES_OK) {
       // 错误处理
   }
   ```
3. 订阅数据变更。<br/>
   使用[OH_Preferences_RegisterDataObserver()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_registerdataobserver)订阅指定Key的数据变更，并定义DataChangeObserverCallback作为回调函数处理变更后的键值数据。
   <!--@[DataChangeObserverCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 数据变更回调函数
   void DataChangeObserverCallback(void *context, const OH_PreferencesPair *pairs, uint32_t count)
   {
       for (uint32_t i = 0; i < count; i++) {
           // 获取索引i对应的PreferencesValue
           const OH_PreferencesValue *pValue = OH_PreferencesPair_GetPreferencesValue(pairs, i);
           // 获取PreferencesValue的数据类型
           Preference_ValueType type = OH_PreferencesValue_GetValueType(pValue);
           int ret = PREFERENCES_OK;
           if (type == PREFERENCE_TYPE_INT) {
               int intValue = 0;
               ret = OH_PreferencesValue_GetInt(pValue, &intValue);
               if (ret == PREFERENCES_OK) {
                   // 业务逻辑
               }
           } else if (type == PREFERENCE_TYPE_BOOL) {
               bool boolValue = true;
               ret = OH_PreferencesValue_GetBool(pValue, &boolValue);
               if (ret == PREFERENCES_OK) {
                   // 业务逻辑
               }
           } else if (type == PREFERENCE_TYPE_STRING) {
               char *stringValue = nullptr;
               uint32_t valueLen = 0;
               ret = OH_PreferencesValue_GetString(pValue, &stringValue, &valueLen);
               if (ret == PREFERENCES_OK) {
                   // 业务逻辑
                   OH_Preferences_FreeString(stringValue);
               }
           } else {
               // 无效类型
           }
       }
   }
   ```
   调用[OH_Preferences_RegisterDataObserver()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_registerdataobserver)注册3个Key的数据变更订阅。
   多进程场景下，通过[OH_Preferences_RegisterMultiProcessDataObserver()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_registermultiprocessdataobserver)注册订阅，通过[OH_Preferences_UnregisterMultiProcessDataObserver()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_unregistermultiprocessdataobserver)取消订阅。
   <!--@[RegisterDataObserver](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 3. 对key_int、key_bool和key_string注册数据变更订阅。
   const char *keys[] = {"key_int", "key_bool", "key_string"};
   int ret = OH_Preferences_RegisterDataObserver(preference, nullptr, DataChangeObserverCallback, keys, 3);
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   // 兼容多种类型的注册数据变更订阅。
   int contextData = 42;
   ret = OH_Preferences_RegisterMultiProcessDataObserver(preference, &contextData, DataChangeObserverCallback);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   // 取消兼容多种类型的注册数据变更订阅。
   ret = OH_Preferences_UnregisterMultiProcessDataObserver(preference, &contextData, DataChangeObserverCallback);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   ```
4. 写入并持久化键值数据。<br/>
   使用[OH_Preferences_SetInt()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_setint)、[OH_Preferences_SetBool()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_setbool)和[OH_Preferences_SetString()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_setstring)分别设置整型、布尔和字符串键值，并通过[OH_Preferences_Flush()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_flush)将数据持久化。
   对于OH_PreferencesValue类型数据，先通过[OH_PreferencesValue_Create()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_create)创建对象，再使用[OH_PreferencesValue_SetInt()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setint)设置值，最后通过[OH_Preferences_SetValue()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_setvalue)写入实例。
   <!--@[PreferencesCrud](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 4. 设置Preferences实例中的KV数据。
   ret = OH_Preferences_SetInt(preference, keys[0], 0);
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   ret = OH_Preferences_SetBool(preference, keys[1], true);
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   int32_t stringIndex = 2;
   ret = OH_Preferences_SetString(preference, keys[stringIndex], "string value");
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   ret = OH_Preferences_Flush(preference);
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   OH_PreferencesValue* setIntValue = OH_PreferencesValue_Create();
   if (setIntValue  == nullptr) {
       // 错误处理
   }
   const int value = 456;
   ret = OH_PreferencesValue_SetInt(setIntValue, value);
   if (ret != PREFERENCES_OK) {
       (void)OH_PreferencesValue_Destroy(setIntValue);
       // 错误处理
   }
   ret = OH_Preferences_SetValue(preference, "int_key", setIntValue);
   if (ret != PREFERENCES_OK) {
       (void)OH_Preferences_Close(preference);
       // 错误处理
   }
   ```
5. 读取并检查键值数据。<br/>
   使用[OH_Preferences_GetInt()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_getint)、[OH_Preferences_GetBool()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_getbool)和[OH_Preferences_GetString()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_getstring)分别读取整型、布尔和字符串键值；通过[OH_Preferences_GetValue()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_getvalue)获取OH_PreferencesValue对象，使用[OH_Preferences_GetAll()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_getall)获取全部键值对。
   通过[OH_Preferences_HasKey()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_haskey)检查指定键是否存在，并通过[OH_Preferences_ClearCache()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_clearcache)清理缓存。字符串使用完毕后，通过[OH_Preferences_FreeString()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_freestring)释放内存。
   <!--@[PreferencesCrudGet](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 5. 获取Preferences实例中的KV数据。
   int intValue = 0;
   int ret = PREFERENCES_OK;
   const char *keys[] = {"key_int", "key_bool", "key_string"};
   ret = OH_Preferences_GetInt(preference, keys[0], &intValue);
   if (ret == PREFERENCES_OK) {
       // 业务逻辑
   }
       
   bool boolValue = false;
   ret = OH_Preferences_GetBool(preference, keys[1], &boolValue);
   if (ret == PREFERENCES_OK) {
       // 业务逻辑
   }
       
   char *stringValue = nullptr;
   uint32_t valueLen = 0;
   int32_t stringIndex = 2;
   ret = OH_Preferences_GetString(preference, keys[stringIndex], &stringValue, &valueLen);
   if (ret == PREFERENCES_OK) {
       // 业务逻辑
       // 使用完OH_Preferences_GetString接口后，需要对字符串进行释放。
       OH_Preferences_FreeString(stringValue);
       stringValue = nullptr;
   }
   
   OH_PreferencesValue* getIntValue = OH_PreferencesValue_Create();
   if (getIntValue  == nullptr) {
       // 错误处理
   }
   ret = OH_Preferences_GetValue(preference, "int_key", &getIntValue);
   if (ret == PREFERENCES_OK) {
       // 业务逻辑
   }
   
   OH_PreferencesPair* pairs = nullptr;
   uint32_t count = 0;
   ret = OH_Preferences_GetAll(preference, &pairs, &count);
   if (ret == PREFERENCES_OK) {
       // 业务逻辑
       if (pairs != nullptr) {
           // 销毁例对象中所有的KV数据。
           OH_PreferencesPair_Destroy(pairs, count);
       }
   }
   
   // 查询Preferences实例中的Key是否有数据
   bool result = OH_Preferences_HasKey(preference, "int_key");
   if (result == true) {
       // 有数据 业务逻辑
   }
   
   // 清理缓存数据
   ret = OH_Preferences_ClearCache(preference);
   ```

6. 关闭Preferences实例。<br/>
   调用[OH_Preferences_Close()](../reference/apis-arkdata/capi-oh-preferences-h.md#oh_preferences_close)关闭实例，关闭后将实例指针置空。
   <!--@[PreferencesClose](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   // 6. 使用完Preferences实例后需要关闭实例，关闭后需要将指针置空。
   (void)OH_Preferences_Close(preference);
   preference = nullptr;
   ```
7. 写入并读取OH_PreferencesValue数据。<br/>
   使用[OH_PreferencesValue_Create()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_create)创建对象，分别通过[OH_PreferencesValue_SetBoolArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setboolarray)、[OH_PreferencesValue_SetStringArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setstringarray)、[OH_PreferencesValue_SetInt64Array()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setint64array)、[OH_PreferencesValue_SetDoubleArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setdoublearray)和[OH_PreferencesValue_SetBlob()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_setblob)写入对应类型的数据。
   通过[OH_PreferencesValue_GetBoolArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_getboolarray)、[OH_PreferencesValue_GetStringArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_getstringarray)、[OH_PreferencesValue_GetInt64Array()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_getint64array)、[OH_PreferencesValue_GetDoubleArray()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_getdoublearray)和[OH_PreferencesValue_GetBlob()](../reference/apis-arkdata/capi-oh-preferences-value-h.md#oh_preferencesvalue_getblob)读取数据。
   <!--@[PreferencesValueSets](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkData/Preferences/PreferencesNDKSample/entry/src/main/cpp/napi_init.cpp)-->
   
   ``` C++
   const int arg5 = 5;
   const int arg4 = 4;
   const int arg3 = 3;
   int ret = PREFERENCES_OK;
   OH_PreferencesValue* setValue = OH_PreferencesValue_Create();
   bool boolArray[] = {true, false, true, false};
   ret = OH_PreferencesValue_SetBoolArray(setValue, boolArray, arg4);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   uint32_t count = 0;
   bool* outBoolArray = nullptr;
   ret = OH_PreferencesValue_GetBoolArray(setValue, &outBoolArray, &count);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   
   const char* strArray[] = {"hello", "world", "test"};
   ret = OH_PreferencesValue_SetStringArray(setValue, strArray, arg3);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   char** outStrArray = nullptr;
   ret = OH_PreferencesValue_GetStringArray(setValue, &outStrArray, &count);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   
   int64_t int64Array[] = {1234567890LL, 9876543210LL, -1234567890LL};
   ret = OH_PreferencesValue_SetInt64Array(setValue, int64Array, arg3);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   int64_t* outArrayInt64 = nullptr;
   ret = OH_PreferencesValue_GetInt64Array(setValue, &outArrayInt64, &count);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   
   double doubleArray[] = {1.1, 2.2, 3.3, 4.4};
   ret = OH_PreferencesValue_SetDoubleArray(setValue, doubleArray, arg4);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   double* outDoubleArray = nullptr;
   ret = OH_PreferencesValue_GetDoubleArray(setValue, &outDoubleArray, &count);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   
   uint8_t blobData[] = {0x01, 0x02, 0x03, 0x04, 0x05};
   ret = OH_PreferencesValue_SetBlob(setValue, blobData, arg5);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   uint8_t* outBlob = nullptr;
   ret = OH_PreferencesValue_GetBlob(setValue, &outBlob, &count);
   if (ret != PREFERENCES_OK) {
       // 错误处理
   }
   ```
