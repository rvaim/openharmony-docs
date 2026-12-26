# timezone.h

<!--Kit: Localization Kit-->
<!--Subsystem: Global-->
<!--Owner: @yliupy-->
<!--Designer: @zw_feifei-->
<!--Tester: @lpw_work-->
<!--Adviser: @ningningW-->

## 概述

提供获取时区信息的能力。

**引用文件：** <i18n/timezone.h>

**库：** libohi18n.so

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**相关模块：** [i18n](capi-i18n.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [DateTimeRule](capi-i18n-datetimerule.md) | DateTimeRule | 时间日期规则。 |
| [InitialTimeZoneRule](capi-i18n-initialtimezonerule.md) | InitialTimeZoneRule | 起始时区规则。 |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md) | TimeArrayTimeZoneRule | 起始时间戳数组定义的时区规则。 |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md) | AnnualTimeZoneRule | 每年生效的时区规则。 |
| [TimeZoneRules](capi-i18n-timezonerules.md) | TimeZoneRules | 完整的时区规则，包括起始时区规则、起始时间戳数组定义的时区规则和每年生效的时区规则，能够全面描述时区的历史和未来规则。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md) | TimeZoneRuleQuery | 用于传入查询的信息，并接收查询的结果。 |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) | OH_i18n_TimeZone | 表示时区对象，提供时区相关的能力，包括时区名称翻译、偏移量获取和跳变规则获取等。 |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) | OH_i18n_TimeZoneArray | 表示时区对象数组，提供元素个数查询、元素访问和销毁能力。数组及其中的TimeZone对象由系统统一管理，调用方无需逐个释放。 |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) | OH_i18n_ZoneRules | 表示时区规则对象，提供查询时区跳变规则的能力。 |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) | OH_i18n_ZoneOffsetTransition | 表示时区偏移转换对象，提供解析时区跳变规则的能力。 |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) | OH_i18n_StringArray | 表示字符串数组，提供元素个数查询、元素访问和销毁能力。数组及其中的字符串由系统统一管理，调用方无需逐个释放。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [DateRuleType](#dateruletype) | DateRuleType | 日期规则类型的枚举。 |
| [TimeRuleType](#timeruletype) | TimeRuleType | 时间规则类型的枚举。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| MAX_YEAR_IN_ANNUAL_TIMEZONE_RULE 0x7fffffff | 每年生效时区规则的年份最大值。<br>**起始版本：** 22 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char\* timeZoneID, TimeZoneRules\* rules)](#oh_i18n_gettimezonerules) | 通过时区ID，获取完整的时区规则。 |
| [I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfirststartfromtimearraytimezonerule) | 根据TimeArrayTimeZoneRule，获取时区规则的首次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfirststartfromannualtimezonerule) | 根据AnnualTimeZoneRule，获取时区规则的首次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfinalstartfromtimearraytimezonerule) | 根据TimeArrayTimeZoneRule，获取时区规则的最后一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfinalstartfromannualtimezonerule) | 根据AnnualTimeZoneRule，获取时区规则的最后一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getnextstartfromtimearraytimezonerule) | 根据TimeArrayTimeZoneRule，获取时区规则在基准时间之后的下一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getnextstartfromannualtimezonerule) | 根据AnnualTimeZoneRule，获取时区规则在基准时间之后的下一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getprevstartfromtimearraytimezonerule) | 根据TimeArrayTimeZoneRule，获取时区规则在基准时间之前的上一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getprevstartfromannualtimezonerule) | 根据AnnualTimeZoneRule，获取时区规则在基准时间之前的上一次生效时间。 |
| [I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule\* rule, int32_t index, double\* result)](#oh_i18n_getstarttimeat) | 根据TimeArrayTimeZoneRule，获取时区规则指定索引的起始时间。 |
| [I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule\* rule, int32_t year, TimeZoneRuleQuery\* query)](#oh_i18n_getstartinyear) | 根据AnnualTimeZoneRule，获取时区规则在指定年份的生效时间。 |
| [I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray \*array, int32_t \*count)](#oh_i18n_stringarray_getcount) | 获取字符串数组中的元素个数。 |
| [I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray \*array, int32_t index, const char \*\*value)](#oh_i18n_stringarray_get) | 获取字符串数组中指定索引的元素。 |
| [I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray \*array)](#oh_i18n_stringarray_destroy) | 销毁字符串数组句柄，并释放数组及其中的所有字符串。 |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray \*timeZoneArray, int32_t \*count)](#oh_i18n_timezonearray_getcount) | 获取时区对象数组中的元素个数。 |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray \*timeZoneArray, int32_t index, const OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezonearray_get) | 获取时区对象数组中指定索引的元素。 |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray \*timeZoneArray)](#oh_i18n_timezonearray_destroy) | 销毁时区对象数组句柄，并释放数组及其中所有的TimeZone对象。 |
| [I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char \*zoneID, OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_createtimezonefromid) | 创建与指定时区ID对应的TimeZone对象。 |
| [I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone \*timeZone)](#oh_i18n_timezone_destroytimezone) | 销毁TimeZone对象并释放内存。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone \*timeZone, char \*\*zoneID)](#oh_i18n_timezone_getid) | 获取指定TimeZone对象的ID。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone \*timeZone, const char \*locale, bool isDST, char \*\*displayName)](#oh_i18n_timezone_getdisplayname) | 获取指定TimeZone对象在指定语言下的显示名称。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone \*timeZone, int32_t \*rawOffset)](#oh_i18n_timezone_getrawoffset) | 获取指定TimeZone对象的原始偏移量。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone \*timeZone, double date, int32_t \*offset)](#oh_i18n_timezone_getoffset) | 获取指定TimeZone对象在指定时间的偏移量。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray \*\*zoneIDArray)](#oh_i18n_timezone_getavailableids) | 获取系统支持的时区ID列表。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray \*\*cityIDArray)](#oh_i18n_timezone_getavailablezonecityids) | 获取系统支持的时区城市ID列表。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char \*cityID, const char \*locale, char \*\*displayName)](#oh_i18n_timezone_getcitydisplayname) | 获取指定时区城市在指定语言下的显示名称。 |
| [I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char \*cityID, OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_createtimezonefromcity) | 创建与指定时区城市对应的TimeZone对象。 |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray \*\*timeZoneArray)](#oh_i18n_timezonearray_createtimezonearraybylocation) | 创建与指定位置对应的时区对象数组。 |
| [I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char\* zoneID)](#oh_i18n_timezone_setappdefaulttimezonebyid) | 设置当前应用的默认时区。 |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_getappdefaulttimezone) | 获取应用所使用的默认时区对象。 |
| [I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone \*timeZone, OH_i18n_ZoneRules \*\*zoneRules)](#oh_i18n_zonerules_createzonerules) | 获取指定TimeZone对象的时区转换规则。 |
| [I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules \*zoneRules)](#oh_i18n_zonerules_destroyzonerules) | 销毁ZoneRules对象并释放内存。 |
| [I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules \*zoneRules, double date, OH_i18n_ZoneOffsetTransition \*\*transition)](#oh_i18n_zonerules_createnexttransition) | 获取指定时区规则的下一个转换对象。 |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition\* transition, double\* milliseconds)](#oh_i18n_zoneoffsettransition_getmilliseconds) | 获取时区转换点的时间戳。 |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition \*transition)](#oh_i18n_zoneoffsettransition_destroytransition) | 销毁ZoneOffsetTransition对象并释放内存。 |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition\* transition, int32_t\* offsetBefore)](#oh_i18n_zoneoffsettransition_getoffsetbefore) | 获取时区转换前的偏移量。 |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition\* transition, int32_t\* offsetAfter)](#oh_i18n_zoneoffsettransition_getoffsetafter) | 获取时区转换后的偏移量。 |

## 枚举类型说明

### DateRuleType

```c
enum DateRuleType
```

**描述：**

日期规则类型的枚举。

<!--Device-enum DateRuleType--><!--Device-enum DateRuleType-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| DOM = 0 | 当月的第几天，以2025年为例，十月十六日为：十月的第十六天。<br><!--Device-DOM = 0--><!--Device-DOM = 0-End--> |
| DOW = 1 | 当月的第几个星期几，以2025年为例，十月十六日为：十月的第三个星期四。<br><!--Device-DOW = 1--><!--Device-DOW = 1-End--> |
| DOW_GEQ_DOM = 2 | 当月第几天之后的第一个星期几，以2025年为例，十月十六日为：十月第十三天/十四天/十五天之后的第一个星期四。<br><!--Device-DOW_GEQ_DOM = 2--><!--Device-DOW_GEQ_DOM = 2-End--> |
| DOW_LEQ_DOM = 3 | 当月第几天之前的最后一个星期几，以2025年为例，十月十六日为：十月第二十天之前的最后一个星期四。<br><!--Device-DOW_LEQ_DOM = 3--><!--Device-DOW_LEQ_DOM = 3-End--> |

### TimeRuleType

```c
enum TimeRuleType
```

**描述：**

时间规则类型的枚举。

<!--Device-enum TimeRuleType--><!--Device-enum TimeRuleType-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| WALL_TIME = 0 | 本地时钟时间（不考虑时区偏移）。<br><!--Device-WALL_TIME = 0--><!--Device-WALL_TIME = 0-End--> |
| STANDARD_TIME = 1 | 本地标准时间（不考虑夏令时偏移）。<br><!--Device-STANDARD_TIME = 1--><!--Device-STANDARD_TIME = 1-End--> |
| UTC_TIME = 2 | 世界标准时间（UTC时间）。<br><!--Device-UTC_TIME = 2--><!--Device-UTC_TIME = 2-End--> |


## 函数说明

### OH_i18n_GetTimeZoneRules()

```c
I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)
```

**描述：**

通过时区ID，获取完整的时区规则。

<!--Device-I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)--><!--Device-I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* timeZoneID | 时区ID，例如“Asia/Shanghai”。 |
| [TimeZoneRules](capi-i18n-timezonerules.md)\* rules | 与时区ID对应的完整时区规则TimeZoneRules。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据TimeArrayTimeZoneRule，获取时区规则的首次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | 起始时间戳数组定义的时区规则[TimeArrayTimeZoneRule][TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetFirstStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据AnnualTimeZoneRule，获取时区规则的首次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | 每年生效的时区规则[AnnualTimeZoneRule][AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据TimeArrayTimeZoneRule，获取时区规则的最后一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | 起始时间戳数组定义的时区规则[TimeArrayTimeZoneRule][TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetFinalStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据AnnualTimeZoneRule，获取时区规则的最后一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | 每年生效的时区规则[AnnualTimeZoneRule][AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetNextStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据TimeArrayTimeZoneRule，获取时区规则在基准时间之后的下一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | 起始时间戳数组定义的时区规则[TimeArrayTimeZoneRule][TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetNextStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据AnnualTimeZoneRule，获取时区规则在基准时间之后的下一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | 每年生效的时区规则[AnnualTimeZoneRule][AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据TimeArrayTimeZoneRule，获取时区规则在基准时间之前的上一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | 起始时间戳数组定义的时区规则[TimeArrayTimeZoneRule][TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetPrevStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**描述：**

根据AnnualTimeZoneRule，获取时区规则在基准时间之前的上一次生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | 每年生效的时区规则[AnnualTimeZoneRule][AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetStartTimeAt()

```c
I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)
```

**描述：**

根据TimeArrayTimeZoneRule，获取时区规则指定索引的起始时间。

<!--Device-I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)--><!--Device-I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | 起始时间戳数组定义的时区规则[TimeArrayTimeZoneRule][TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)。 |
| int32_t index | 起始时间的索引。取值范围：[0, rule.numStartTimes - 1]。 |
| double\* result | 规则生效的起始时间，单位为毫秒（ms），采用Unix时间戳格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_GetStartInYear()

```c
I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)
```

**描述：**

根据AnnualTimeZoneRule，获取时区规则在指定年份的生效时间。

<!--Device-I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | 每年生效的时区规则[AnnualTimeZoneRule][AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)。 |
| int32_t year | 查询的年份。 |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | 用于传入查询的信息，并接收查询的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 传入参数无效。[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 预期之外的错误，例如内存错误。 |

### OH_i18n_StringArray_GetCount()

```c
I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)
```

**描述：**

获取字符串数组中的元素个数。

<!--Device-I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] 表示指向字符串数组句柄的指针。 |
| int32_t \*count | [out] 表示指向元素个数的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_StringArray_Get()

```c
I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)
```

**描述：**

获取字符串数组中指定索引的元素。

<!--Device-I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] 表示指向字符串数组句柄的指针。 |
| int32_t index | [in] 表示元素索引。取值范围：[0, count - 1]。 |
| const char \*\*value | [out] 表示指向字符串的指针。该字符串由数组句柄持有，为只读引用；调用方不得free，其生命周期与array相同。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_StringArray_Destroy()

```c
I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)
```

**描述：**

销毁字符串数组句柄，并释放数组及其中的所有字符串。

<!--Device-I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] 表示要销毁的字符串数组句柄。函数返回后该句柄不再有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZoneArray_GetCount()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)
```

**描述：**

获取时区对象数组中的元素个数。

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] 表示指向时区对象数组句柄的指针。 |
| int32_t \*count | [out] 表示指向元素个数的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZoneArray_Get()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)
```

**描述：**

获取时区对象数组中指定索引的元素。

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] 表示指向时区对象数组句柄的指针。 |
| int32_t index | [in] 表示元素索引。取值范围：[0, count - 1]。 |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] 表示指向TimeZone对象的指针。该对象由数组句柄持有，为只读引用； 调用方不得调用[OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone)释放，其生命周期与array相同。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZoneArray_Destroy()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)
```

**描述：**

销毁时区对象数组句柄，并释放数组及其中所有的TimeZone对象。

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] 表示要销毁的时区对象数组句柄。函数返回后该句柄不再有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_CreateTimeZoneFromID()

```c
I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)
```

**描述：**

创建与指定时区ID对应的TimeZone对象。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_TimeZone_DestroyTimeZone()](#oh_i18n_timezone_destroytimezone)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*zoneID | [in] 表示时区 ID，例如**Asia/Shanghai**。该值不能为 NULL。 如果值为空字符串，则使用系统时区。 |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] 表示指向所创建TimeZone对象的指针。使用[OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_DestroyTimeZone()

```c
I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)
```

**描述：**

销毁TimeZone对象并释放内存。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示要销毁的TimeZone对象指针，函数返回后该指针不再有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetID()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)
```

**描述：**

获取指定TimeZone对象的ID。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示指向TimeZone对象的指针。 |
| char \*\*zoneID | [out] 表示指向所获取时区ID的指针。 由malloc()分配内存，使用free(\*zoneID)释放字符串，随后将*zoneID置为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 意外错误，例如内存错误。</li> </ul> |

### OH_i18n_TimeZone_GetDisplayName()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)
```

**描述：**

获取指定TimeZone对象在指定语言下的显示名称。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示指向TimeZone对象的指针。 |
| const char \*locale | [in] 表示系统区域设置，由语言、文字和国家/地区组成。 如果值为空，则使用当前系统区域设置。 |
| bool isDST | [in] 表示是否显示夏令时信息。**true**表示显示，**false**表示不显示，默认值为false。 |
| char \*\*displayName | [out] 表示指向所获取显示名称的指针。 由malloc()分配内存，使用free(\*displayName)释放字符串，随后将*displayName置为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 意外错误，例如内存错误。</li> </ul> |

### OH_i18n_TimeZone_GetRawOffset()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)
```

**描述：**

获取指定TimeZone对象的原始偏移量。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示指向TimeZone对象的指针。 |
| int32_t \*rawOffset | [out] 表示指向所获取时区原始偏移量的指针，单位毫秒（ms）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetOffset()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)
```

**描述：**

获取指定TimeZone对象在指定时间的偏移量。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示指向TimeZone对象的指针。 |
| double date | [in] 表示指定时间，单位毫秒（ms）。默认值为当前系统时间。 |
| int32_t \*offset | [out] 表示指向所获取时区偏移量的指针，单位毫秒（ms）。 使用夏令时时，偏移量为原始偏移量加夏令时偏移量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetAvailableIDs()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)
```

**描述：**

获取系统支持的时区ID列表。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_StringArray_Destroy()](#oh_i18n_stringarray_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*\*zoneIDArray | [out] 表示指向所获取字符串数组句柄的指针。 使用[OH_i18n_StringArray_Destroy()](capi-timezone-h.md#oh_i18n_stringarray_destroy)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetAvailableZoneCityIDs()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)
```

**描述：**

获取系统支持的时区城市ID列表。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_StringArray_Destroy()](#oh_i18n_stringarray_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*\*cityIDArray | [out] 表示指向所获取字符串数组句柄的指针。 使用[OH_i18n_StringArray_Destroy()](capi-timezone-h.md#oh_i18n_stringarray_destroy)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetCityDisplayName()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)
```

**描述：**

获取指定时区城市在指定语言下的显示名称。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*cityID | [in] 表示时区城市ID。 |
| const char \*locale | [in] 表示系统区域设置，由语言、文字和国家/地区组成。 |
| char \*\*displayName | [out] 表示指向所获取城市显示名称的指针。 由malloc()分配内存，使用free(\*displayName)释放字符串，随后将*displayName置为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 意外错误，例如内存错误。</li> </ul> |

### OH_i18n_TimeZone_CreateTimeZoneFromCity()

```c
I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)
```

**描述：**

创建与指定时区城市对应的TimeZone对象。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_TimeZone_DestroyTimeZone()](#oh_i18n_timezone_destroytimezone)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*cityID | [in] 表示时区城市ID。该值必须是系统支持的时区城市ID。 |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] 表示指向所创建TimeZone对象的指针。使用[OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)
```

**描述：**

创建与指定位置对应的时区对象数组。

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_TimeZoneArray_Destroy()](#oh_i18n_timezonearray_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| double longitude | [in] 表示经度。取值范围为 [-180, 179.9)。正值表示东经，负值表示西经。 |
| double latitude | [in] 表示纬度。取值范围为 [-90, 89.9)。正值表示北纬，负值表示南纬。 |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*\*timeZoneArray | [out] 表示指向所获取时区对象数组句柄的指针。 无匹配时区时返回空数组（元素个数为0），不返回NULL。 使用[OH_i18n_TimeZoneArray_Destroy()](capi-timezone-h.md#oh_i18n_timezonearray_destroy)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_SetAppDefaultTimeZoneById()

```c
I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)
```

**描述：**

设置当前应用的默认时区。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* zoneID | [in] 表示要为应用设置的时区ID，例如**Asia/Shanghai**。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_TimeZone_GetAppDefaultTimeZone()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)
```

**描述：**

获取应用所使用的默认时区对象。

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] 表示指向TimeZone对象的指针。该对象是由系统内部管理的只读引用； 不得通过调用[OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone)释放它，也不得free。 如果已通过调用[OH_i18n_TimeZone_SetAppDefaultTimeZoneById()](capi-timezone-h.md#oh_i18n_timezone_setappdefaulttimezonebyid)设置了默认时区， 则返回所设置的时区对象；否则返回系统时区对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 意外错误，例如内存错误。</li> </ul> |

### OH_i18n_ZoneRules_CreateZoneRules()

```c
I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)
```

**描述：**

获取指定TimeZone对象的时区转换规则。

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_ZoneRules_DestroyZoneRules()](#oh_i18n_zonerules_destroyzonerules)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] 表示指向TimeZone对象的指针。 |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*\*zoneRules | [out] 表示指向所获取时区转换规则的指针。使用[OH_i18n_ZoneRules_DestroyZoneRules()](capi-timezone-h.md#oh_i18n_zonerules_destroyzonerules)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_ZoneRules_DestroyZoneRules()

```c
I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)
```

**描述：**

销毁ZoneRules对象并释放内存。

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*zoneRules | [in] 表示要销毁的ZoneRules对象指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_ZoneRules_CreateNextTransition()

```c
I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)
```

**描述：**

获取指定时区规则的下一个转换对象。

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**资源释放：** [OH_i18n_ZoneOffsetTransition_DestroyTransition()](#oh_i18n_zoneoffsettransition_destroytransition)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*zoneRules | [in] 表示指向ZoneRules对象的指针。 |
| double date | [in] 表示下一次转换的时间戳，单位毫秒（ms）。默认值为当前系统时间。 |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) \*\*transition | [out] 表示指向所获取ZoneOffsetTransition对象的指针。 如果不存在转换，则该值为NULL。使用[OH_i18n_ZoneOffsetTransition_DestroyTransition()](capi-timezone-h.md#oh_i18n_zoneoffsettransition_destroytransition)释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - 意外错误，例如内存错误。</li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetMilliseconds()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)
```

**描述：**

获取时区转换点的时间戳。

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] 表示指向ZoneOffsetTransition对象的指针。 |
| double\* milliseconds | [out] 表示指向所获取转换点时间戳的指针，单位毫秒（ms）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_ZoneOffsetTransition_DestroyTransition()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)
```

**描述：**

销毁ZoneOffsetTransition对象并释放内存。

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) \*transition | [in] 表示要销毁的ZoneOffsetTransition对象指针，函数返回后该指针不再有效。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetOffsetBefore()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)
```

**描述：**

获取时区转换前的偏移量。

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] 表示指向ZoneOffsetTransition对象的指针。 |
| int32_t\* offsetBefore | [out] 表示指向所获取转换前偏移量的指针，单位毫秒（ms）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetOffsetAfter()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)
```

**描述：**

获取时区转换后的偏移量。

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] 表示指向ZoneOffsetTransition对象的指针。 |
| int32_t\* offsetAfter | [out] 表示指向所获取转换后偏移量的指针，单位毫秒（ms）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | 返回执行结果。<ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - 成功。</li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - 参数校验失败。</li> </ul> |


