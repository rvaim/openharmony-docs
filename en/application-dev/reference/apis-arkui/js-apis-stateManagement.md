# @ohos.arkui.StateManagement (State Management)
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @jiyujia926; @liwenzhen3-->
<!--Designer: @zhangboren-->
<!--Tester: @TerryTsao-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=8418629a31099b4fbe082816aa720c5a374c0d98 translatedAt=2026-12-21T01:51:33.264Z pushedAt=2026-12-21T02:36:16.766Z nl=1 -->

This module provides capabilities for application data storage, data persistence management, and UIAbility (application component that contains a UI) data storage. It also covers scenarios such as environment state, tool, and UI state synchronization, helping you simplify state management logic and improve application responsiveness and data consistency.

>**NOTE**
>
> - The initial APIs of this module are supported since API version 12. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - The APIs of this module can be used only in the stage model.


T and S in this topic represent the types as described below.


| Type  | Description                                    |
| ---- | -------------------------------------- |
| T    | Class, number, boolean, string, and arrays of these types. |
| S    | number, boolean, string.                 |


## Modules to Import

```ts
import { AppStorageV2, PersistenceV2, UIUtils } from '@kit.ArkUI';
```

## AppStorageV2

AppStorageV2 provides the capability of globally sharing state variables within an application. You can bind the same key through **connect** to share data across abilities. For details about the UI usage, see [AppStorageV2: Storing Application-wide UI State](../../ui/state-management/arkts-new-appstoragev2.md).

### connect

static&nbsp;connect\<T extends object\>( <br>
  &nbsp;&nbsp;&nbsp;&nbsp;type:&nbsp;TypeConstructorWithArgs\<T\>, <br>
  &nbsp;&nbsp;&nbsp;&nbsp;keyOrDefaultCreator?:&nbsp;string&nbsp;|&nbsp;StorageDefaultCreator\<T\>, <br>
  &nbsp;&nbsp;&nbsp;&nbsp;defaultCreator?:&nbsp;StorageDefaultCreator\<T\> <br>
):&nbsp;T&nbsp;|&nbsp;undefined

Stores key-value pair data in the application memory. If the given key already exists in [AppStorageV2](../../ui/state-management/arkts-new-appstoragev2.md), the corresponding value is returned. Otherwise, a default value is constructed using the default value constructor and returned.

> **NOTE**
>
> 1. If no key is specified, the second parameter is used as the default constructor. Otherwise, the third parameter is used (if the second parameter is invalid, the third parameter is also used as the default constructor).
>
> 2. If the data has been stored in AppStorageV2, you can obtain the stored data without using the default constructor. If the data has not been stored, you must specify a default constructor; otherwise, an application exception will be thrown.
>
> 3. Ensure that the data types match the key. Matching different types of **connect** data to the same key will result in an application exception.
>
> 4. You are advised to use meaningful values for keys. The values can contain letters, digits, and underscores (_) and a maximum of 255 characters. Using invalid characters or empty characters will result in undefined behavior.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type  | Mandatory| Description              |
| -------- | ------ | ---- | ---------------------- |
| type | [TypeConstructorWithArgs\<T\>](#typeconstructorwithargst) | Yes  | Type. If no key is specified, the name of the type is used as the key.|
| keyOrDefaultCreator | string&nbsp;\|&nbsp;[StorageDefaultCreator\<T\>](#storagedefaultcreatort) | No  | Key, or constructor for obtaining the default value. The default value is **undefined**.|
| defaultCreator | [StorageDefaultCreator\<T\>](#storagedefaultcreatort) | No | Constructor for obtaining the default value. The default value is **undefined**. If the data is not stored in AppStorageV2 and no default constructor is passed, **undefined** is returned. |

**Return value**

| Type                                  | Description                                                        |
| -------------------------------------- | ------------------------------------------------------------ |
| T \| undefined | Returns data if the creation or data acquisition from AppStorageV2 is successful; returns **undefined** otherwise.|

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| ------- | -------------------------------- |
| 140103 | The specified type is not supported. |
| 140104 | The data is not stored in AppStorageV2, and the constructor used to obtain the default value is not a valid function. |
| 140107 | The default value type or the connected data type does not match the key. |
| 140116 | The key is invalid; for example, the type name cannot be resolved to a valid key. |

**Example**

```ts
import { AppStorageV2 } from '@kit.ArkUI';

@ObservedV2
class SampleClass {
  @Trace value: number = 0;
}

// Store the key-value pair with the key SampleClass and the value as a new object of SampleClass() in memory, and assign it to sampleData1.
const sampleData1: SampleClass | undefined = AppStorageV2.connect(SampleClass, () => new SampleClass());

// Store the key-value pair with the key key_as2 and the value as a new object of SampleClass() in memory, and assign it to sampleData2.
const sampleData2: SampleClass = AppStorageV2.connect(SampleClass, 'key_as2', () => new SampleClass())!;

// As the key SampleClass already exists in AppStorageV2, the value of the key SampleClass is returned to sampleData3.
const sampleData3: SampleClass = AppStorageV2.connect(SampleClass) as SampleClass;
```

### remove

static&nbsp;remove\<T\>(keyOrType:&nbsp;string&nbsp;|&nbsp;TypeConstructorWithArgs\<T\>):&nbsp;void

Removes the specified key-value pair from [AppStorageV2](../../ui/state-management/arkts-new-appstoragev2.md). If the specified key does not exist in AppStorageV2, the removal will fail.

> **NOTE**
>
> If a key that does not exist in AppStorageV2 is removed, a warning is reported.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name  | Type  | Mandatory| Description              |
| -------- | ------ | ---- | ---------------------- |
| keyOrType | string \| [TypeConstructorWithArgs](#typeconstructorwithargst)\<T\> | Yes  | Key to be removed. If a type is specified, the key to be removed is the name of that type.|

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| ------- | -------------------------------- |
| 140116 | The key is invalid: the actual type does not match the type or the string. |

**Example**

<!--code_no_check-->
```ts
// Assuming that there is a key named key_as2 in AppStorageV2, the following will remove the corresponding key-value pair from AppStorageV2.
AppStorageV2.remove('key_as2');

// Assuming that there is a key named SampleClass in AppStorageV2, the following will remove the corresponding key-value pair from AppStorageV2.
AppStorageV2.remove(SampleClass);

// Assuming there is no key named key_as1 in AppStorageV2, the following will result in a warning.
AppStorageV2.remove('key_as1');
```

### keys

static&nbsp;keys():&nbsp;Array\<string\>

Obtains all keys in [AppStorageV2](../../ui/state-management/arkts-new-appstoragev2.md).

> **NOTE**
>
> The order of keys in the array is not sequential and unrelated to the order in which keys are inserted into AppStorageV2.


**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type                                  | Description                                                        |
| -------------------------------------- | ------------------------------------------------------------ |
| Array\<string\> | All keys stored in AppStorageV2.|

**Example**

```ts
// Assuming there are two keys (key_as1 and key_as2) in AppStorageV2, the following will return an array containing these keys and assign it to keys.
const keys: Array<string> = AppStorageV2.keys();
```



## PersistenceV2

Provides persistent storage for UI states. This API is inherited from [AppStorageV2](#appstoragev2). It supports persisting application state data to disks and restoring data after application restart, making it suitable for scenarios where UI state data needs to be retained. For details about the UI usage, see [PersistenceV2: Persisting UI States](../../ui/state-management/arkts-new-persistencev2.md).

### globalConnect<sup>18+</sup>

static globalConnect\<T extends object\>(type: ConnectOptions\<T\>): T | undefined

Stores key-value pair data on the application disk. If the given key already exists in [PersistenceV2](../../ui/state-management/arkts-new-persistencev2.md), the corresponding value is returned. Otherwise, a default value is constructed using the default value constructor and returned. If the object connected through **globalConnect** is an [\@ObservedV2](../../ui/state-management/arkts-new-observedV2-and-trace.md) object, changes to its [\@Trace](../../ui/state-management/arkts-new-observedV2-and-trace.md) properties will trigger automatic refresh of the entire associated object, while changes to non-\**@Trace** properties will not be automatically persisted. To persist changes to non-\**@Trace** properties, call the [PersistenceV2.save](#save) API to manually store them.

> **NOTE**
>
> 1. If no key is specified, the class name of the data returned by the default constructor **defaultCreator** is used as the key and stored in PersistenceV2.
>
> 2. If the data has been stored in PersistenceV2, you can obtain the stored data without using the default constructor. Otherwise, you must specify a default constructor to avoid application exceptions.
>
> 3. Ensure that the data types match the key. Matching different types of **globalConnect** data to the same key will result in an application exception.
>
> 4. You are advised to use meaningful values for keys. The values can contain letters, digits, and underscores (_) and a maximum of 255 characters. Using invalid characters or empty characters will result in undefined behavior.
>
> 5. When associating an [\@Observed](../../ui/state-management/arkts-observed-and-objectlink.md) object, because the name attribute of this type is undefined, you need to specify a key or customize the name attribute.
>
> 6. The storage path for data is application-level. If different modules use the same key and the same encryption partition for **globalConnect**, only one copy of the data will be stored in the application.
>
> 7. If **globalConnect** is used with the same key but different encryption levels, the data will be stored with the encryption level of the first **globalConnect** call, and the data in PersistenceV2 will also be stored with the encryption level that uses the key first.
>
> 8. Avoid using **connect** and **globalConnect** together because they have different data copy paths. If they must be used together, make sure the keys are unique to avoid application crashes.
>
> 9. To enable EL5 encryption, configure the **ohos.permission.PROTECT_SCREEN_LOCK_DATA** field in the **module.json** file. For usage notes, see [Declaring Permissions](../../security/AccessToken/declare-permissions.md).

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name  |Type  |Mandatory  | Description                                                     |
| ------------- | ------------|-------------------|-------------------------- |
| type    |[ConnectOptions\<T\>](#connectoptionst18)    |Yes  | Configuration options of **globalConnect**, which include the specified type, key, default constructor, encryption level, and other configuration items. For details, see **ConnectOptions**. |

**Return value**

|Type  |Description                |
|----------|-----------------------------------|
|T \| undefined    |Returns the data if creation or acquisition is successful; otherwise, returns **undefined**.   |

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| ------- | -------------------------------- |
| 140103 | The specified type is not supported. |
| 140105 | The key has already been connected by connect. |
| 140106 | The specified security level is not in the range **0** to **4**. |
| 140107 | The data type does not match the key. |
| 140116 | The key is invalid; for example, the key cannot be parsed as a valid key. |

**Example**:<br>This example is provided for you to understand the usage of **globalConnect**. You need to write your own **@Entry** component for complete usage.

<!--code_no_check-->
```ts
import { PersistenceV2, Type } from '@kit.ArkUI';
import { contextConstant } from '@kit.AbilityKit';

@ObservedV2
class SampleChild {
  @Trace childId: number = 0;
  groupId: number = 1;
}

@ObservedV2
export class Sample {
  // For complex objects, use the @Type decorator to ensure successful serialization.
  @Type(SampleChild)
  @Trace father: SampleChild = new SampleChild();
}

// If no key is provided, the type name is used as the key. If the encryption level is not specified, the default EL2 level is used.
const persistedSample: Sample = PersistenceV2.globalConnect({ type: Sample, defaultCreator: () => new Sample() })!;

// Use key:global1 for connection and set the encryption level to EL1.
const persistedSample1: Sample = PersistenceV2.globalConnect({
  type: Sample,
  key: 'global1',
  defaultCreator: () => new Sample(),
  areaMode: contextConstant.AreaMode.EL1
})!;

// Use key:global2 for connection and use the constructor function. If the encryption level is not specified, the default EL2 level is used.
const persistedSample2: Sample = PersistenceV2.globalConnect({ type: Sample, key: 'global2', defaultCreator: () => new Sample() })!;

// Use key:global3 for connection and set the encryption parameter ranging from 0 to 4; otherwise, a crash occurs. In this case, EL4 is set.
const persistedSample3: Sample = PersistenceV2.globalConnect({
  type: Sample,
  key: 'global3',
  defaultCreator: () => new Sample(),
  areaMode: 3
})!;

```
### globalConnect<sup>23+</sup>

static globalConnect\<T extends CollectionType<S\>, S extends object\>( <br>
  &nbsp;&nbsp;&nbsp;&nbsp;type: ConnectOptionsCollections\<T, S\> | ConnectOptions\<T\> <br>
): T | undefined

Stores key-value pair data on the application disk. It supports the persistence of [collection types](../../ui/state-management/arkts-new-persistencev2.md#collection-types-supported-by-globalconnect) (**Array**, **Map**, **Set**, **collections.Array**, **collections.Map**, and **collections.Set**) and the **Date** type. Note that when persisting data of the `Array<ClassA>` type, you need to call [makeObserved](#makeobserved) to make the returned object observable. Multiple nested collections are not supported; for example, the persistence of `Array<Array<ClassA>>` is not supported.

> **NOTE**
>
> 1. If no key is specified, the class name of the data returned by the default constructor **defaultCreator** is used as the key and stored in PersistenceV2.
>
> 2. You are advised to use meaningful values for keys. The values can contain letters, digits, and underscores (_) and a maximum of 255 characters. Using invalid characters or empty characters will result in undefined behavior.
>
> 3. Avoid using **connect** and **globalConnect** together because they have different data copy paths. If they must be used together, make sure the keys are unique to avoid application crashes.
>
> For other general conditions, see the description of **globalConnect<sup>18+</sup>**.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type  | Mandatory| Description              |
| -------- | ------ | ---- | ---------------------- |
| type | [ConnectOptionsCollections\<T, S\>](#connectoptionscollectionst-s23) \| [ConnectOptions\<T\>](#connectoptionst18) | Yes | Configuration options of **globalConnect**. It supports **ConnectOptions** and **ConnectOptionsCollections** types, and includes configuration items such as the type, key, default creator, and collection item creator. For details, see the parameter descriptions of **ConnectOptions** and **ConnectOptionsCollections**.<br>If **defaultSubCreator** is provided in **ConnectOptionsCollections**, **defaultCreator** must be provided. Otherwise, the persistence fails. In addition, the collection item type **S** must be the same as the return type of **defaultSubCreator**. If the return types are inconsistent, an error will be reported during compilation.|

When you use `defaultSubCreator` in `globalConnect`, you must provide `defaultCreator`. The return type of the `defaultSubCreator` function must be the same as the collection item type returned by `defaultCreator`.<br>When `globalConnect` persists data of the `Array<ClassA>` type, you need to use the `defaultSubCreator` option to instruct the state management framework to create an instance of `ClassA`. The following is an example of using `globalConnect` to persist data of the `Array<ClassA>` type:

<!--code_no_check-->
```typescript
class ClassA {
  propA: number;
  // ...
}

@ComponentV2
struct Page1 {
  // The top-level persistent data type is Array<ClassA>.
  @Local arr: Array<ClassA> = PersistenceV2.globalConnect({
    type: Array<ClassA>,
    defaultCreator: () => UIUtils.makeObserved(new Array<ClassA>()),
    // Add defaultSubCreator to notify the state management framework of how to create ClassA objects.
    // Add makeObserved to the persistent data. Otherwise, the persistence will fail.
    defaultSubCreator: () => UIUtils.makeObserved(new ClassA())
  })!;
  // ...
}
```

**Return value**

|Type  |Description                |
|----------|-----------------------------------|
|T \| undefined    |Returns the data if creation or acquisition is successful; otherwise, returns **undefined**.   |

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| ------- | -------------------------------- |
| 140103 | The specified type is not supported. |
| 140105 | The key has already been connected by connect. |
| 140106 | The specified security level is not in the range **0** to **4**. |
| 140107 | The data type does not match the key. |
| 140116 | The key is invalid; for example, the key cannot be parsed as a valid key. |

**Example**

The following is the sample code for **globalConnect** to persist data of the Map type:
```typescript
import { PersistenceV2 } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Page1 {
  // globalConnect supports the persistence of data of the Map type.
  @Local map: Map<number, number> = PersistenceV2.globalConnect({
    type: Map<number, number>, defaultCreator: () => new Map<number, number>()
  })!;
  output: string[] = [];

  // Start the application. When you access the application for the first time, the following information is displayed: restored Map.size=0, map.get(0)=undefined, map.get(1)=undefined, map.get(2)=undefined.
  // Stop the application. When you access the application for the second time, the following information is displayed: restored Map.size=1, map.get(0)=0, map.get(1)=undefined, map.get(2)=undefined.
  // Stop the application. When you access the application for the third time, the following information is displayed: restored Map.size=2, map.get(0)=0, map.get(1)=1, map.get(2)=undefined.
  // Stop the application. When you access the application for the fourth time, the following information is displayed: restored Map.size=3, map.get(0)=0, map.get(1)=1, map.get(2)=2.
  aboutToAppear(): void {
    const restoredMapSize = this.map.size;
    this.output.push(`restored Map.size=${restoredMapSize}, map.get(0)=${this.map.get(0)}, map.get(1)=${this.map.get(1)}, map.get(2)=${this.map.get(2)}`);
    this.map.set(restoredMapSize, restoredMapSize);
    // Manual persistence is required.
    PersistenceV2.save('Map');
  }

  build() {
    Column() {
      Row() {
        Text(this.output.join('\n\n'))
          .fontSize(24)
      }
    }
    .width('100%')
  }
}
```
### save

static&nbsp;save\<T\>(keyOrType:&nbsp;string&nbsp;|&nbsp;TypeConstructorWithArgs\<T\>):&nbsp;void

Persists the specified key-value pair data once.

> **NOTE**
>
> Since data changes of non-[\@Trace](../../ui/state-management/arkts-new-observedV2-and-trace.md) do not trigger automatic persistence of [PersistenceV2](../../ui/state-management/arkts-new-persistencev2.md), when non-\@Trace data changes and needs to be persisted, you can call this API to persist the data of the corresponding key.
>
> Manually persisting a key that is not in the **connect** state in the current memory is meaningless.
>
> If an error occurs during persistence (such as serialization failure or quota exceeded), and a callback has been registered through [notifyOnError](#notifyonerror), the error is reported through that callback. You are advised to register a callback to detect persistence failures; otherwise, persistence failures are reported by throwing an exception or outputting an error log, depending on the error type.
>
> When the input parameter is **null** or **undefined**, no exception is thrown; only a warning is reported, and this API does not take effect.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name  | Type  | Mandatory| Description              |
| -------- | ------ | ---- | ---------------------- |
| keyOrType | string \| [TypeConstructorWithArgs\<T\>](#typeconstructorwithargst) | Yes  | Key to be persisted. If a type is specified, the key for persistence is the name of the type.|

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| ------- | -------------------------------- |
| 140103 | The specified type is not supported. |
| 140116 | The key is invalid; for example, the key cannot be parsed as a valid key. |

**Example**

<!--code_no_check-->

```ts
@ObservedV2
class SampleClass {
  @Trace value: number = 0;
}

// Assuming there is a key named key_as2 in PersistenceV2, the following will persist the data for this key-value pair.
PersistenceV2.save('key_as2');

// Assuming there is a key named SampleClass in PersistenceV2, the following will persist the data for this key-value pair.
PersistenceV2.save(SampleClass);

// Assuming there is no key named key_as1 in PersistenceV2, this operation is meaningless.
PersistenceV2.save('key_as1');
```

### notifyOnError

static notifyOnError(callback: PersistenceErrorCallback | undefined): void

Registers a callback invoked when persistence fails.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name  | Type  | Mandatory| Description              |
| -------- | ------ | ---- | ---------------------- |
| callback | [PersistenceErrorCallback](#persistenceerrorcallback) \| undefined  | Yes   | Callback invoked when persistence fails. The callback parameters include: **key** (the key where the error occurs), **reason** (the error cause type, which can be **'quota'**, **'serialization'**, or **'unknown'**), **message** (the detailed error information), and **oldValue** (the old data returned when deserialization fails, which is optional). If this API is not called (or **undefined** is passed in to unregister the callback), a persistence failure is reported to you by throwing an exception or outputting an error log based on the error type. You are advised to register the callback to detect persistence failures. |

**Example**

```ts
// Called when persistence fails.
PersistenceV2.notifyOnError((key: string, reason: string, msg: string) => {
  console.error(`error key: ${key}, reason: ${reason}, message: ${msg}`);
});
```

## ConnectOptions\<T\><sup>18+</sup>

Defines the parameter type for **globalConnect**.

**Atomic service API**: This API can be used in atomic services since API version 18.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

|Parameter  |Type   |Read-Only  |Optional   |Description     |
|--------|------------|------------|-----------|--------------|
|type        | [TypeConstructorWithArgs\<T\>](#typeconstructorwithargst)   |No  |No  |Specified type.        |
|key         | string   |No  |Yes  |Input key. If no value is passed in, the type name is used as the key.            |
|defaultCreator   | [StorageDefaultCreator\<T\>](#storagedefaultcreatort)   |No  |Yes  |Default constructor. You are advised to pass this parameter. If **globalConnect** is connected to the key for the first time, an error is reported if this parameter is not passed in.|
|areaMode      | [contextConstant.AreaMode](../apis-ability-kit/js-apis-app-ability-contextConstant.md#areamode)   |No   |Yes    |Encryption level, ranging from EL1 to EL5 (corresponding to the value from 0 to 4). For details, see [Encryption Levels](../../application-models/application-context-stage.md#obtaining-and-modifying-encryption-levels). If no value is passed in, EL2 is used by default. Different encryption levels correspond to different encryption partitions, that is, different storage paths. If the passed encryption level value is not within the range of 0 to 4, a **BusinessError** exception (140106) is thrown.<br>When the same key uses different encryption levels, the encryption level in the first **globalConnect** call is used. |
|ignoreReadOnlyProperties      | boolean   |No   |Yes    |Whether to ignore read-only properties. When the value is **false**, an error is thrown when deserializing a class that contains read-only properties (for example, a getter function decorated by [@Computed](../../ui/state-management/arkts-new-computed.md)). When the value is **true**, read-only properties are ignored and no error is thrown. The default value is **false**.<br>**Since**: 26.1.0 <br>**Atomic service API:** This API can be used in atomic services since API version 26.1.0. |

## ConnectOptionsCollections\<T, S\><sup>23+</sup>

Defines the parameter type for the [globalConnect](#globalconnect23) API. **ConnectOptionsCollections** is inherited from [ConnectOptions\<T\>](#connectoptionst18). You can use the **ConnectOptionsCollections** input parameter to persist container data (such as **Array\<S>**).

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

|Parameter  |Type   |Read-Only  |Optional   |Description     |
|--------|------------|------------|-----------|--------------|
|defaultCreator   | [StorageDefaultCreator\<T\>](#storagedefaultcreatort)   |No   |Yes   | Persists container data. **defaultSubCreator** should be provided together with **defaultCreator**; otherwise, the container data cannot be persisted. The collection item type `S` must be the same as the return type of `defaultSubCreator`. |
|defaultSubCreator   | StorageDefaultCreator\<S\> |No   |Yes   | Default constructor function of the collection item, which is used to persist container data. When this parameter is used, `defaultCreator` must also be provided; otherwise, persistence will fail. When container data is persisted, if this parameter is not passed in, or if `defaultSubCreator` returns `undefined` or `null`, the persistence operation will fail. When a collection of user-defined classes (such as `Array<ClassA>`) is persisted, the generic type `T` in `defaultCreator` is `Array<ClassA>`, and the generic type `S` in `defaultSubCreator` is `ClassA`.|

The following shows the examples of **StorageDefaultCreator\<T>** and **StorageDefaultCreator\<S>**:

**Example**
<!--code_no_check-->
```typescript
class ClassA {
  propA: number;
  // ...
}

@ComponentV2
struct Page {
  // The default creator of StorageDefaultCreator<T> is `() => UIUtils.makeObserved(new Array<ClassA>())`, in which the `T` type is `Array<ClassA>`
  // The default creator of StorageDefaultCreator<S> is `() =>UIUtils.makeObserved(new ClassA())`, in which the `S` type is `ClassA`.
  @Local arr: Array<ClassA> = PersistenceV2.globalConnect({
    type: Array<ClassA>,
    defaultCreator: () => UIUtils.makeObserved(new Array<ClassA>()),
    // Add defaultSubCreator to notify the state management framework of how to create ClassA objects.
    // Add makeObserved to the persistent data. Otherwise, the persistence will fail.
    defaultSubCreator: () => UIUtils.makeObserved(new ClassA())
  })!
  // ...
}
```

When `StorageDefaultCreator<S>` returns `undefined` or `null`, persistence will fail. When `StorageDefaultCreator<S>` is directly set to `undefined` or `null`, the state management framework persists the data according to the original type (such as the `Object` type), but the methods in the `class` object will be lost. In the following example, when `StorageDefaultCreator<S>` is directly set to `undefined` or `null`, the `report` method in the `ClassA` object will be lost during persistence.

```typescript
import { PersistenceV2, UIUtils } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

@ObservedV2
class ClassA {
  @Trace public propA: string = '';
  @Trace public propB: string = '';

  public report(): string {
    return `${this.propA} - ${this.propB}`;
  }
}

@Entry
@ComponentV2
struct Comp {
  // Persist the top-level data whose type is Array<ClassA>.
  @Local arr: Array<ClassA> = PersistenceV2.globalConnect({
    type: Array<ClassA>,
    defaultCreator: () => UIUtils.makeObserved(new Array<ClassA>()),
    // The return value of defaultSubCreator is set to `undefined` or `null` (defaultSubCreator: () => undefined), and the persistence fails.
    // If defaultSubCreator is directly set to `undefined` or `null` (defaultSubCreator: undefined), the method in `ClassA` will be lost during the persistence.
    defaultSubCreator: undefined
  })!;

  aboutToAppear(): void {
    if (this.arr.length) {
      // Step 3: Access the application again. During the persistence, the method in `ClassA` is lost. When the `report` method in the `ClassA` object is called, the error message "undefined is not callable" is displayed.
      hilog.info(0xFF00, 'testTag', '%{public}s', this.arr[0].report());
    }
  }
  build() {
    Column() {
      Repeat(this.arr)
        .each(ri => {
          Row() {
            Text(`propA '${ri.item.propA}'`)
            Text(`propB '${ri.item.propB}'`)
            Text(`report?.() '${ri.item.report?.()}'`)
          }
        })
      // Step 1: Click 'add item'. The message `propA 'a' propB 'b' report?.() 'a - b'` is displayed.
      // Step 2: Close the application.
      Button('add item')
        .onClick(() => {
          let temp: ClassA = new ClassA();
          temp.propA = 'a';
          temp.propB = 'b';
          this.arr.push(temp);
        })
    }
  }
}
```

## CollectionType<sup>23+</sup>

type CollectionType\<S\> = Array\<S\> | Map\<string | number, S\> |
Set\<S\> | collections.Array\<S\> | collections.Map\<string | number, S\> | collections.Set\<S\>

Defines the types of persistent collection data supported by **globalConnect** using the generic type of the input parameter of **globalConnect**.

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Type| Description                      |
| ---- | -------------------------- |
| Array\<S\>     | The value is of the array type.|
| Map\<string \| number, S\>     | The value is of the Map type.|
|Set\<S\>     | The value is of the Set type.|
|[collections.Array](../apis-arkts/arkts-apis-arkts-collections-Array.md)\<S\>     | The value is of the collections.Array type.|
|[collections.Map](../apis-arkts/arkts-apis-arkts-collections-Map.md)\<string \| number, S\>     | The value is of the collections.Map type.|
|[collections.Set](../apis-arkts/arkts-apis-arkts-collections-Set.md)\<S\>     | The value is of the collections.Set type.|

## ObservedResult<sup>23+</sup>

Provides the result of whether the object can be observed.

**Atomic service API**: This API can be used in atomic services since API version 23.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type| Read-Only |Optional| Description    |
| ------ | ---- | ---- | ---- | ------------ |
| isObserved | boolean | No | No | Whether an object can be observed.<br>**true**: The object can be observed.<br>**false**: The object cannot be observed. |
| reason | string | No | No | Reason for the object's observability.<br>For the object that cannot be observed: The object itself cannot be observed.<br>For the object that can be observed:<br> 1. The V1 object is decorated by the [@Observed](./../../ui/state-management/arkts-observed-and-objectlink.md) decorator or converted by the [makeV1Observed](#makev1observed19) method. <br> 2. The V1 object is decorated by the [@Observed](./../../ui/state-management/arkts-observed-and-objectlink.md) decorator or converted by the [makeV1Observed](#makev1observed19) method, but the object is not used by a UI component. <br> 3. The V1 object is converted by the [enableV2Compatibility](#enablev2compatibility19) method and then passed to a V2 component. <br> 4. The V1 object is converted by the [enableV2Compatibility](#enablev2compatibility19) method and then passed to a V2 component, but is not used by the V2 component. <br> 5. The V2 object is decorated by the [@ObservedV2/@Trace](./../../ui/state-management/arkts-new-observedV2-and-trace.md) decorator.<br> 6. The V2 object is converted by the [makeObserved](#makeobserved) method. <br> 7. The V2 object is of the **Array**, **Map**, **Set**, or **Date** type. <br> 8. The V2 object is decorated by the [@ObservedV2/@Trace](./../../ui/state-management/arkts-new-observedV2-and-trace.md) decorator, but the object is not used by a UI component. <br> 9. The V2 object is converted by the [makeObserved](#makeobserved) method, but is not used by a UI component. <br> 10. The V2 object is of the **Array**, **Map**, **Set**, or **Date** type, but is not used by a UI component. |
| decoratorInfo | Array\<[DecoratorInfo](#decoratorinfo23)\>  | No| No  | Decorator and component information associated with the observable object. If the object cannot be observed, the array is empty.|

## DecoratorInfo<sup>23+</sup>

Defines the decorator and component information associated with the observable object.

**Atomic service API**: This API can be used in atomic services since API version 23.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Parameter| Type| Read-Only | Optional| Description    |
| ------ | ---- | ---- |---- | ------------ |
| decoratorName | string  | No | No   | Decorator name. For a V1 object, the value is the name of the decorator associated with the object.<br> If the V1 object uses [@Track](./../../ui/state-management/arkts-track.md), the value is **'@Track'**.<br> If the V2 object uses [@Trace](./../../ui/state-management/arkts-new-observedV2-and-trace.md), the value is **'@Trace'**.<br> If the V2 object uses [makeObserved](#makeobserved), the value is **'MakeObserved'**.<br> If the V2 object uses [enableV2Compatibility](#enablev2compatibility19), the value is **'EnableV2Compatible'**. <br> If the V2 object uses built-in data, the value is **'ProxyObservedV2'**. |
| stateVariableName | string  | No| No  | Name of the attribute decorated by the decorator.|
| owningComponentOrClassName | string  | No | No   | Component or object name. For a V1 object, the component name is returned.<br> For a V1 object whose properties are decorated by the [@Track](./../../ui/state-management/arkts-track.md) decorator, the object name is returned.<br> For a V2 object, the object name is returned. |
| owningComponentId | number  | No | No   | Component ID. For a V1 object, the component ID is returned.<br> **If a V1 object has a property that uses [@Track](./../../ui/state-management/arkts-track.md), no component ID is available, and -1 is returned. In the same case, no component ID is available for a V2 object, and -1 is returned.** |
| dependentInfo | Array<[ElementInfo](#elementinfo23)>  | No| No  | Information about the component that uses the observable object. If the object is not used in any UI, an empty array is returned.|

## ElementInfo<sup>23+</sup>

Defines information about the components associated with the observable object, including system components and custom components.

**Atomic service API**: This API can be used in atomic services since API version 23.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Parameter| Type| Read-Only | Optional| Description    |
| ------ | ---- | ---- |---- | ------------ |
| elementName | string  | No| No  | Component name.|
| elementId | number  | No| No  | Component ID.|

## UIUtils

Provides APIs related to state management, including obtaining the original object from a proxy object, converting non-observable data into observable data, dynamically adding and removing state variable listeners, synchronously refreshing state variable modifications, and creating data bindings. It is suitable for scenarios where manual management of state observation, listening, and synchronous refresh is required.

### getTarget

static getTarget\<T extends object\>(source: T): T

Obtains the original object from a proxy object wrapped by the state management framework. For details, see [getTarget API: Obtaining Original Objects](../../ui/state-management/arkts-new-getTarget.md).

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| source | T | Yes | Data source object, that is, the proxy object wrapped by the state management framework. It is used to obtain the original object after removing the proxy. |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | Original object of the source after the proxy added by the state management framework is removed.|

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

class NonObservedClass {
  name: string = 'Tom';
}

let nonObservedClass: NonObservedClass = new NonObservedClass();

@Entry
@Component
struct Index {
  @State someClass: NonObservedClass = nonObservedClass;

  build() {
    Column() {
      Text(`this.someClass === nonObservedClass: ${this.someClass === nonObservedClass}`) // false
      Text(`UIUtils.getTarget(this.someClass) === nonObservedClass: ${UIUtils.getTarget(this.someClass) ===
        nonObservedClass}`) // true
    }
  }
}
```

### getLifecycle<sup>23+</sup>

static getLifecycle\<T extends BaseCustomComponent\>(customComponent: T): CustomComponentLifecycle

Obtains the [lifecycle of a custom component](./arkui-ts/ts-custom-component-new-lifecycle.md).

**Atomic service API**: This API can be used in atomic services since API version 23.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| customComponent | T    | Yes  | Custom component instance.|

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| [CustomComponentLifecycle](./arkui-ts/ts-custom-component-new-lifecycle.md#customcomponentlifecycle)    | Lifecycle instance of a custom component obtained.|

**Example**

```ts
import { UIUtils, ComponentAppear } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  @State lifecycleState: number = -1;

  @ComponentAppear
  myAppear() {
    // Obtain the lifecycle instance of a custom component through UIUtils.getLifecycle, and query the current lifecycle of the custom component through getCurrentState.
    // The expected lifecycle is CustomComponentLifecycleState.APPEARED = 1.
    this.lifecycleState = UIUtils.getLifecycle(this).getCurrentState();
  }

  build() {
    Text(`${this.lifecycleState}`)
  }
}
```

### canBeObserved<sup>23+</sup>

static canBeObserved\<T extends object\>(source: T): ObservedResult

Determines whether a data object can be observed and returns the observation result. For details, see [canBeObserved API: Determining Whether an Object Can Be Observed](../../ui/state-management/arkts-new-canBeObserved.md).

**Atomic service API**: This API can be used in atomic services since API version 23.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| source | T | Yes | Data object to be determined for observability. **Array**, **Map**, **Set**, and **Date** types are supported.<br>For details about the usage rules, see [canBeObserved API: Determining Whether an Object Can Be Observed](../../ui/state-management/arkts-new-canBeObserved.md). |

**Return value**

| Type| Description    |
| ---- | ------------ |
| [ObservedResult](#observedresult23)  | Returns a result about whether the object can be observed.|

**Example**

``` ts
import { UIUtils, DecoratorInfo, ElementInfo } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG = 'CanBeObserved';

class Student {
  public name?: string;

  constructor(name?: string) {
    this.name = name ?? '';
  }

  // Provide a method in the object to determine whether the object can be observed.
  test(): void {
    const result = UIUtils.canBeObserved(this);
    // Whether the object can be observed.
    const isObserved = result.isObserved;
    hilog.info(0x00, TAG, `isObserved: ${JSON.stringify(isObserved)}`);
    // Reason for the object's observability.
    const reason = result.reason;
    hilog.info(0x00, TAG, `reason: ${reason}`);
    // Decorator information associated with the observable object.
    const decoratorInfoArr = result.decoratorInfo;
    decoratorInfoArr.forEach((decorator: DecoratorInfo) => {
      // Decorator name.
      const decoratorName = decorator.decoratorName;
      hilog.info(0x00, TAG, `decoratorName: ${decoratorName}`);
      // Name of the attribute decorated by the decorator.
      const stateVariableName = decorator.stateVariableName;
      hilog.info(0x00, TAG, `stateVariableName: ${stateVariableName}`);
      // Name of the component where the decorator is located.
      const owningName = decorator.owningComponentOrClassName;
      hilog.info(0x00, TAG, `owningComponentOrClassName: ${owningName}`);
      // ID of the component where the decorator is located.
      const owningId = decorator.owningComponentId;
      hilog.info(0x00, TAG, `owningComponentId: ${owningId}`);
      // Information about the component associated with the decorator.
      const dependentInfo = decorator.dependentInfo;
      dependentInfo.forEach((elementInfo: ElementInfo) => {
        // Name of the component associated with the decorator.
        const eleName = elementInfo.elementName;
        hilog.info(0x00, TAG, `elementName: ${eleName}`);
        // ID of the component associated with the decorator.
        const eleId = elementInfo.elementId;
        hilog.info(0x00, TAG, `elementId: ${eleId}`);
      });
    });
  }
}

@Entry
@Component
struct Index {
  @State student: Student = new Student('LiMei');

  build() {
    Column({ space: 20 }) {
      Classroom({ student: this.student })
      Home({ student: this.student })
      Button('test')
        .onClick(() => {
          // You can use this API on any page to determine whether the current object can be observed.
          this.student.test();
        })
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.Center)
    .alignItems(HorizontalAlign.Center)
  }
}

@Component
export struct Classroom {
  @State student: Student = new Student();

  build() {
    Column() {
      Text('Classroom ' + this.student.name)
      School({ student: this.student })
    }
  }
}

@Component
export struct Home {
  @State student: Student = new Student();

  build() {
    Column() {
      Text('Home ' + this.student.name)
    }
  }
}

@Component
export struct School {
  @State student: Student = new Student();

  build() {
    Column() {
      Text('School ' + this.student.name)
    }
  }
}
```

### makeObserved

static makeObserved\<T extends object\>(source: T): T

Converts ordinary unobservable data into observable data. For details, see [makeObserved API: Changing Unobservable Data to Observable Data](../../ui/state-management/arkts-new-makeObserved.md).

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| source | T | Yes | Data source object. It supports classes not decorated by **@Observed** or **@ObservedV2**, objects returned by **JSON.parse**, and classes decorated by **@Sendable**.<br>**Array**, **Map**, **Set**, and **Date** types are supported.<br>collections.Array, collections.Set, and collections.Map are supported.<br>For details about the usage rules, see [makeObserved API: Changing Unobservable Data to Observable Data](../../ui/state-management/arkts-new-makeObserved.md). |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | Observable data for supported input parameter types; data source object itself for unsupported input parameter types. |

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

class NonObservedClass {
  name: string = 'Tom';
}

@Entry
@ComponentV2
struct Index {
  // Use makeObserved to make the NonObservedClass instance observable.
  observedClass: NonObservedClass = UIUtils.makeObserved(new NonObservedClass());
  nonObservedClass: NonObservedClass = new NonObservedClass();

  build() {
    Column() {
      Text(`observedClass: ${this.observedClass.name}`)
        .onClick(() => {
          this.observedClass.name = 'Jane'; // This will trigger a UI update.
        })
      Text(`nonObservedClass: ${this.nonObservedClass.name}`)
        .onClick(() => {
          this.nonObservedClass.name = 'Jane'; // This will not trigger a UI update.
        })
    }
  }
}
```

### enableV2Compatibility<sup>19+</sup>

static enableV2Compatibility\<T extends object\>(source: T): T

Enables V1 state variables to be observable in @ComponentV2. This API is primarily used in scenarios where V1 and V2 state management are mixed. For details, see [Mixed Use of State Management V1 and V2 (API Version 19 and Later)](../../ui/state-management/arkts-v1-v2-mixusage.md).

**Atomic service API**: This API can be used in atomic services since API version 19.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| source | T | Yes | Data source. Only V1 state data is supported, such as objects decorated by **@Observed** or objects converted by the **makeV1Observed** API. When non-V1 state data is passed in, the data source itself is returned. |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | If the data source is V1 state data, returns data that can be observed in \@ComponentV2; otherwise, returns the data source itself.|


**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@Observed
class ObservedClass {
  name: string = 'Tom';
}

@Entry
@Component
struct CompV1 {
  @State observedClass: ObservedClass = new ObservedClass();

  build() {
    Column() {
      Text(`@State observedClass: ${this.observedClass.name}`)
        .onClick(() => {
          this.observedClass.name = 'State'; // This will trigger a UI update.
        })
      // Enable the V2 observation capability for the V1 state variable.
      CompV2({ observedClass: UIUtils.enableV2Compatibility(this.observedClass) })
    }
  }
}

@ComponentV2
struct CompV2 {
  @Param observedClass: ObservedClass = new ObservedClass();

  build() {
    // After the V2 observation capability is enabled for the V1 state variable, the first-level changes can be observed in V2.
    Text(`@Param observedClass: ${this.observedClass.name}`)
      .onClick(() => {
        this.observedClass.name = 'Param'; // This will trigger a UI update.
      })
  }
}
```

### makeV1Observed<sup>19+</sup>
static makeV1Observed\<T extends object\>(source: T): T

Wraps an unobservable object into an object that is observable by V1 state management. This API is equivalent to @Observed and can be used to initialize @ObjectLink.

This API can be used together with [enableV2Compatibility](#enablev2compatibility19) in scenarios where state management V1 and V2 are used together. For details, see [Mixed Use of State Management V1 and V2 (API Version 19 and Later)](../../ui/state-management/arkts-v1-v2-mixusage.md).

**Atomic service API**: This API can be used in atomic services since API version 19.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| source | T    | Yes   | Data source. Common classes, **Array**, **Map**, **Set**, and **Date** types are supported.<br>[@arkts.collections (ArkTS containers)](../apis-arkts/arkts-apis-arkts-collections.md) and classes decorated by [@Sendable](../../arkts-utils/arkts-sendable.md) are not supported.<br>**undefined** and **null** are not supported. State management V2 data and the return value of [makeObserved](#makeobserved) are not supported. |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | For supported input parameter types, returns data observable by V1 state management. For unsupported input parameter types, returns the data source object itself.|

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

class Outer {
  outerValue: string = 'outer';
  inner: Inner;

  constructor(inner: Inner) {
    this.inner = inner;
  }
}

class Inner {
  interValue: string = 'inner';
}

@Entry
@Component
struct Index {
  // Use makeV1Observed to wrap the Inner instance as a V1 observable object and pass it to the Outer constructor.
  @State outer: Outer = new Outer(UIUtils.makeV1Observed(new Inner()));

  build() {
    Column() {
      // The return value of makeV1Observed can be used to initialize @ObjectLink.
      Child({ inner: this.outer.inner })
    }
    .height('100%')
    .width('100%')
  }
}

@Component
struct Child {
  @ObjectLink inner: Inner;

  build() {
    Text(`${this.inner.interValue}`)
      .onClick(() => {
        this.inner.interValue += '!';
      })
  }
}
```

### makeBinding<sup>20+</sup>
static makeBinding\<T\>(getter: GetterCallback\<T\>): Binding\<T\>

Creates a read-only one-way data binding instance, which is used to construct the arguments of the **Binding** type in the [\@Builder](../../ui/state-management/arkts-builder.md) function.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| getter | [GetterCallback\<T\>](#gettercallback20)    | Yes  | Callback used to obtain the value. Each value access triggers this function to obtain the latest value.|

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| [Binding\<T\>](#bindingt20)    | Read-only one-way data binding instance with a **value** attribute, which is used to obtain the currently bound value. The value can only be read and cannot be directly modified.|

**Example**

```ts
import { Binding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: Binding<number>) {
  Row() {
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // num1.value += 1; will throw an error because the Binding element does not support modification.
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 5;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        /**
         * Creates a read-only binding instance.
         * @param getter - Function for returning this.number1.
         * @returns Read-only Binding<number> object.
         *
         * Features:
         * 1. The value is recalculated each time .value is accessed.
         * 2. The value cannot be directly modified.
         */
        UIUtils.makeBinding<number>(
          () => this.number1 // GetterCallback
        )
      )
    }
  }
}
```

### makeBinding<sup>20+</sup>
static makeBinding\<T\>(getter: GetterCallback\<T\>, setter: SetterCallback\<T\>): MutableBinding\<T\>

Creates a mutable two-way data binding instance, which is used to construct the argument of the **MutableBinding** type in the \@Builder function.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| getter | [GetterCallback\<T\>](#gettercallback20)    | Yes  | Callback used to obtain the value. Each value access triggers this function to obtain the latest value.|
| setter | [SetterCallback\<T\>](#settercallback20)    | Yes  | Callback used to update the value. Each modification to **.value** triggers this function.|

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| [MutableBinding\<T\>](#mutablebindingt20)    | Two-way data binding instance with a **value** attribute, which allows you to read and modify data. If the value is set, the system checks whether the value type matches the generic type **T**.|

**Example**

```ts
import { MutableBinding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: MutableBinding<number>) {
  Row() {
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // MutableBinding type, which can be modified.
        num1.value += 1;
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 10;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        /**
         * Creates a mutable binding.
         * @param getter - Function that returns this.number1
         * @param setter - Callback called when the binding value is modified.
         * @returns A mutable MutableBinding<number> object.
         *
         * Features:
         * 1. Read and write operations are supported.
         * 2. The setter callback is automatically called when .value is modified.
         */
        UIUtils.makeBinding<number>(
          () => this.number1, // GetterCallback
          (val: number) => {
            this.number1 = val;
          }) // SetterCallback
      )
    }
  }
}
```

### addMonitor<sup>20+</sup>
static addMonitor(target: object, path: string | string[], monitorCallback: MonitorCallback, options?: MonitorOptions): void

Dynamically adds a listener to the state variable of state management V2. For details, see [addMonitor and clearMonitor APIs: Dynamically Adding and Removing Listeners](../../ui/state-management/arkts-new-addMonitor-clearMonitor.md).

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| target | object | Yes | Target object. Only instances of [\@ComponentV2](../../ui/state-management/arkts-create-custom-components.md#componentv2) and [\@ObservedV2](../../ui/state-management/arkts-new-observedV2-and-trace.md) are supported.<br>For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |
| path | string \| string[] | Yes | Path of the variable name to be listened for. You can specify a path or pass a string array to specify multiple variable paths to be listened for at a time.<br>Only string and string arrays are supported. For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |
| monitorCallback | [MonitorCallback](#monitorcallback20) | Yes | Callback registered for the corresponding state variable. When the state variable corresponding to the path changes, the callback is invoked.<br>For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |
| options | [MonitorOptions](#monitoroptions20)   | No  | Configuration options of the listener. For details, see [MonitorOptions](#monitoroptions20). By default, the asynchronous callback is used.|


**Error codes**
For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).
| ID| Error Message|
| ------- | -------------------------------- |
|130000|addMonitor failed because the target is illegal. The target must be an instance of @ObservedV2 (with at least one @Trace inside) or @ComponentV2.|
|130001|addMonitor failed because path must be string or Array of string.|
|130002|addMonitor failed because the monitorFunc is illegal, monitorFunc must be function or but cannot be an anonymous function.|

**Example**
In the following example:
1. In the constructor of **ObservedClass**, add the synchronous listener callback **onChange** to the **name** attribute.
2. Click the **Text** component and change the value of **name** to **Jack** and **Jane**. The **onChange** callback is triggered twice. The following logs are printed:
<!--code_no_check-->
```text
ObservedClass property name change from Tom to Jack
ObservedClass property name change from Jack to Jane
```

```Typescript
import { UIUtils } from '@kit.ArkUI';

@ObservedV2
class ObservedClass {
  @Trace name: string = 'Tom';

  onChange(mon: IMonitor) {
    mon.dirty.forEach((path: string) => {
      console.info(`ObservedClass property ${path} change from ${mon.value(path)?.before} to ${mon.value(path)?.now}`);
    });
  }

  constructor() {
    // Add the synchronous listener callback this.onChange for the name attribute to this ObservedClass instance.
    UIUtils.addMonitor(this, 'name', this.onChange, { isSynchronous: true });
  }
}

@Entry
@ComponentV2
struct Index {
  @Local observedClass: ObservedClass = new ObservedClass();

  build() {
    Column() {
      Text(`name: ${this.observedClass.name}`)
        .fontSize(20)
        .onClick(() => {
          this.observedClass.name = 'Jack';
          this.observedClass.name = 'Jane';
        })
    }
  }
}
```

### clearMonitor<sup>20+</sup>
static clearMonitor(target: object, path: string | string[], monitorCallback?: MonitorCallback): void

Deletes the listener added to the state variable of the state management V2 by calling the [addMonitor](#addmonitor20) API. For details, see [addMonitor and clearMonitor APIs: Dynamically Adding and Removing Listeners](../../ui/state-management/arkts-new-addMonitor-clearMonitor.md).

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| target | object | Yes | Target object. Only instances of [\@ComponentV2](../../ui/state-management/arkts-create-custom-components.md#componentv2) and [\@ObservedV2](../../ui/state-management/arkts-new-observedV2-and-trace.md) are supported.<br>For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |
| path | string \| string[] | Yes | Path of the variable name for which the listener is to be deleted. You can specify a single path or pass a string array to delete listeners of multiple state variables at a time.<br>Only strings and arrays are supported. For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |
| monitorCallback | [MonitorCallback](#monitorcallback20) | No | Callback to be deleted.<br>If this parameter is not passed, all listeners registered for the variable corresponding to the path are deleted.<br>For unsupported types, a runtime error is thrown. For details about the error codes, see the table below. |

**Error codes**
For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID| Error Message|
| ------- | -------------------------------- |
|130000|clearMonitor failed because the target is illegal. The target must be an instance of @ObservedV2 (with at least one @Trace inside) or @ComponentV2.|
|130001|clearMonitor failed because path must be string or Array of string.|
|130002|clearMonitor failed because the monitorFunc is illegal, monitorFunc must be function or but cannot be an anonymous function.|

**Example**
In the following example:
1. In the constructor of **ObservedClass**, add the synchronous listener callback **onChange** to the **age** attribute.
2. Click the **Text** component to trigger the auto-increment of the value of **age**, which then triggers the **onChange** callback function. The following log is printed:
   <!--code_no_check-->
   ```text
   ObservedClass property age change from 10 to 11
   ```
3. Click **clear monitor** to delete the **onChange** callback function used to listen for the **age** attribute.
4. Click the **Text** component again to trigger the auto-increment of the value of **age**, which will not trigger the **onChange** callback function.

```ts
import { UIUtils } from '@kit.ArkUI';

@ObservedV2
class ObservedClass {
  @Trace age: number = 10;

  onChange(mon: IMonitor) {
    mon.dirty.forEach((path: string) => {
      console.info(`ObservedClass property ${path} change from ${mon.value(path)?.before} to ${mon.value(path)?.now}`);
    });
  }

  constructor() {
    // Add the listener callback this.onChange for the age attribute to the ObservedClass instance this.
    UIUtils.addMonitor(this, 'age', this.onChange, { isSynchronous: true });
  }
}

@Entry
@ComponentV2
struct Index {
  @Local observedClass: ObservedClass = new ObservedClass();

  build() {
    Column() {
      Text(`age: ${this.observedClass.age}`)
        .fontSize(20)
        .onClick(() => {
          // Click to trigger age++ and the onChange callback.
          this.observedClass.age++;
        })
      Button('clear monitor')
        .onClick(() => {
          // Click clearMonitor and delete the listener function onChange of age from this.observedClass.
          // Click the button again to trigger age++ but not the listener function onChange.
          UIUtils.clearMonitor(this.observedClass, 'age', this.observedClass.onChange);
        })
    }
  }
}
```

### applySync<sup>22+</sup>

static applySync\<T\>(task: TaskCallback): T

Synchronously updates a specified state variable. This API receives a closure function and updates only the internal modifications, including the updates of [@Computed](../../ui/state-management/arkts-new-computed.md) and [@Monitor](../../ui/state-management/arkts-new-monitor.md) decorators, and re-rendering of the UI nodes. For details, see [applySync/flushUpdates/flushUIUpdates APIs: Synchronous Update](../../ui/state-management/arkts-new-applySync-flushUpdates-flushUIUpdates.md).

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                         | Mandatory| Description                                            |
| ------ | ----------------------------- | ---- | ------------------------------------------------ |
| task   | [TaskCallback](#taskcallback22) | Yes  | Closure function. The state variable modification generated in the closure will be executed synchronously.|

**Return value**

| Type| Description                      |
| ---- | -------------------------- |
| T    | Return value obtained by executing the closure function.|

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID| Error Message                                              |
| -------- | ------------------------------------------------------ |
| 140001   | The function is not allowed to be called in @Computed. |

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local columnWidth: number = 50; // Width
  @Local columnHeight: number = 50; // Height
  @Local message: string = 'Hello';

  build() {
    Column() {
      Button('change size')
        .margin(20)
        .onClick(() => {
          // Values are changed additionally before the animation is executed.
          UIUtils.applySync(() => {
            this.columnWidth = 100;
            this.columnHeight = 100;
            this.message = 'Hello World';
          });
          // The size of the column box gradually changes from (100 × 100) to (200 × 200) within 1s, and the text in the box changes to "Hello ArkUI".
          this.getUIContext().animateTo({
            duration: 1000
          }, () => {
            console.info(`animateTo-in, width=${this.columnWidth}, height=${this.columnHeight}`);
            this.columnWidth = 200;
            this.columnHeight = 200;
            this.message = 'Hello ArkUI';
            console.info(`animateTo-out, width=${this.columnWidth}, height=${this.columnHeight}`);
          });
        })
      // Column box.
      Column() {
        Text(`${this.message}`)
      }
      .backgroundColor('#ff17a98d')
      .width(this.columnWidth)
      .height(this.columnHeight)
    }
  }
}
```

### flushUpdates<sup>22+</sup>

static flushUpdates(): void

Synchronously updates all state variable modifications before this API call, including the updates of @Computed and @Monitor decorators, and re-rendering of the UI nodes. For details, see [applySync/flushUpdates/flushUIUpdates APIs: Synchronous Update](../../ui/state-management/arkts-new-applySync-flushUpdates-flushUIUpdates.md).

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID| Error Message                                              |
| -------- | ------------------------------------------------------ |
| 140001   | The function is not allowed to be called in @Computed. |
| 140002   | The function is not allowed to be called in @Monitor.  |

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local columnWidth: number = 50; // Width
  @Local columnHeight: number = 50; // Height
  @Local message: string = 'Hello';

  build() {
    Column() {
      Button('change size')
        .margin(20)
        .onClick(() => {
          // Values are changed additionally before the animation is executed.
          this.columnWidth = 100;
          this.columnHeight = 100;
          this.message = 'Hello World';
          UIUtils.flushUpdates();
          // The size of the column box gradually changes from (100 × 100) to (200 × 200) within 1s, and the text in the box changes to "Hello ArkUI".
          this.getUIContext().animateTo({
            duration: 1000
          }, () => {
            console.info(`animateTo-in, width=${this.columnWidth}, height=${this.columnHeight}`);
            this.columnWidth = 200;
            this.columnHeight = 200;
            this.message = 'Hello ArkUI';
            console.info(`animateTo-out, width=${this.columnWidth}, height=${this.columnHeight}`);
          });
        })
      // Column box.
      Column() {
        Text(`${this.message}`)
      }
      .backgroundColor('#ff17a98d')
      .width(this.columnWidth)
      .height(this.columnHeight)
    }
  }
}
```

### flushUIUpdates<sup>22+</sup>

static flushUIUpdates(): void

Processes all state variable modifications before this API call and synchronizes the [dirty](../../ui/state-management/arkts-state-management-introduce.md#triggering-updates) UI nodes. However, it does not synchronize the execution of @Computed and @Monitor decorators. For details, see [applySync/flushUpdates/flushUIUpdates APIs: Synchronous Update](../../ui/state-management/arkts-new-applySync-flushUpdates-flushUIUpdates.md).

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Error codes**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID| Error Message                                              |
| -------- | ------------------------------------------------------ |
| 140001   | The function is not allowed to be called in @Computed. |
| 140002   | The function is not allowed to be called in @Monitor.  |

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local columnWidth: number = 50; // Width
  @Local columnHeight: number = 50; // Height
  @Local message: string = 'Hello';

  build() {
    Column() {
      Button('change size')
        .margin(20)
        .onClick(() => {
          // Values are changed additionally before the animation is executed.
          this.columnWidth = 100;
          this.columnHeight = 100;
          this.message = 'Hello World';
          // Immediately process the preceding state variable modifications and synchronize the dirty UI nodes.
          UIUtils.flushUIUpdates();
          // The size of the column box gradually changes from (100 × 100) to (200 × 200) within 1s, and the text in the box changes to "Hello ArkUI".
          this.getUIContext().animateTo({
            duration: 1000
          }, () => {
            console.info(`animateTo-in, width=${this.columnWidth}, height=${this.columnHeight}`);
            this.columnWidth = 200;
            this.columnHeight = 200;
            this.message = 'Hello ArkUI';
            console.info(`animateTo-out, width=${this.columnWidth}, height=${this.columnHeight}`);
          });
        })
      // Column box.
      Column() {
        Text(`${this.message}`)
      }
      .backgroundColor('#ff17a98d')
      .width(this.columnWidth)
      .height(this.columnHeight)
    }
  }
}
```

### getCustomComponentContext

static getCustomComponentContext\<T extends BaseCustomComponent\>(customComponent: T): CustomComponentContext

Obtains [CustomComponentContext](#customcomponentcontext) of the given @Component(V1) or @ComponentV2. **CustomComponentContext** can be used to access the reuse pool of the component. For details about the reuse pool, see [Global Reuse: Centralized Component Recycling and Reuse](../../ui/state-management/arkts-global-reuse-pool.md).

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type                                | Mandatory|  Description             |
| ------- | ------------------------------------ | ---- | -------------------------------------------------- |
| customComponent  | T | Yes  | @Component or @ComponentV2 whose context is to be obtained.|

**Return value**

| Type                                             | Description                         |
| ------------------------------------------------- | ---------------------------- |
| [CustomComponentContext](#customcomponentcontext)  | Context object of the given component instance.    |

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableChild {
  aboutToRecycle() {
    console.info('ReusableChild aboutToRecycle');
  }
  aboutToReuse() {
    console.info('ReusableChild aboutToReuse');
  }

  build() {
    Text('ReusableChild')
  }
}

@Entry
@ComponentV2({ 
  reusePool: 'shared', // Declare the shared global reuse pool.
  poolAccepts: [ReusableChild], // The global reuse pool accepts the child component type ReusableChild.
  freezeWhenInactive: false // Disable the component freezing feature. This parameter must be provided when reusePool is declared. You can also enable the component freezing feature.
})
struct Index {
  @Local showChild: boolean = true;

  inspectPool() {
    // Obtain CustomComponentContext of this component.
    const context = UIUtils.getCustomComponentContext(this);
    // Access the reuse pool through the context.
    const pool = context.getReusePool();
    if (pool) {
      const info = pool.getReusableInfo(ReusableChild);
      if (info && !Array.isArray(info)) {
        console.info(`ReusableChild in the pool: count=${info.count}, maxCount=${info.maxCount}`);
      }
    }
  }

  build() {
    Column() {
      Button('Switch Child Component')
        .onClick(() => { 
          this.showChild = !this.showChild;
        })
      Button('Check Pool')
        .onClick(() => {
          this.inspectPool();
        })
      if (this.showChild) {
        ReusableChild()
      }
    }
  }
}
```

## TaskCallback<sup>22+</sup>

type TaskCallback = () => T

Defines a synchronous callback.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type| Description                      |
| ---- | -------------------------- |
| T    | Return value obtained by executing the closure function.|

## MonitorOptions<sup>20+</sup>

Defines the optional parameters for [addMonitor](#addmonitor20), which are used to configure the callback type and whether to enable the wildcard capability.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Parameter| Type| Read-Only| Optional| Description    |
| ------ | ---- | ---- | ---- | ------------ |
|isSynchronous|boolean|No|Yes|Whether the current callback is a synchronous callback. The value **true** indicates a synchronous callback. The default value is **false**, which indicates an asynchronous callback.<br>**Atomic service API:** This API can be used in atomic services since API version 20.|
|enableWildcard|boolean|No|Yes|Whether to enable the wildcard capability for the current **addMonitor**. The value **true** indicates to enable, and **false** indicates the opposite. The default value is **false**, which means to disable the capability. When the wildcard capability is disabled but the path contains a wildcard, the path is considered invalid.<br>**Since:** 26.0.0<br>**Atomic service API:** This API can be used in atomic services since API version 26.0.0.|

## MonitorCallback<sup>20+</sup>
type MonitorCallback = (monitorValue: IMonitor) => void

A listener callback function of the [IMonitor](./arkui-ts/ts-state-management-monitor.md#imonitor) type.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| monitorValue | [IMonitor](./arkui-ts/ts-state-management-monitor.md#imonitor) | Yes   | Change information passed in by the callback, including the path of the state variable change (**dirty**), values before and after the change (obtained through the **value** API), and other details. For details about specific attributes and APIs, see **IMonitor**. |

## StorageDefaultCreator\<T\>

type StorageDefaultCreator\<T\> = () => T

Obtains the default constructor.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
|   T  | Default constructor.|

**Example**

```ts
import { PersistenceV2 } from '@kit.ArkUI';

@ObservedV2
class SampleClass {
  @Trace id: number = 0;
  count: number = 1;
}

@ObservedV2
class FatherSampleClass {
  @Trace sampleClass: SampleClass = new SampleClass();
}

// Persist the key-value pair whose key is FatherSampleClass and value is new FatherSampleClass(), and assign it to source.
// StorageDefaultCreator refers to () => new FatherSampleClass().
const source: FatherSampleClass | undefined = PersistenceV2.connect(FatherSampleClass, () => new FatherSampleClass());

@Entry
@Component
struct SampleComp {
  data: FatherSampleClass | undefined = source;

  build() {
    Column() {
      Text(`${this.data?.sampleClass.id}`)
    }
  }
}
```

## TypeConstructorWithArgs\<T\>

Represents a class constructor that accepts arbitrary arguments.

### new

new(...args: any): T

Creates and returns an instance of the specified type T.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| ...args | any | No | Constructor arguments passed when creating an instance of type **T**, used to initialize the instance. |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | Instance of type **T** created using the **new** API. By default, no constructor arguments are passed. |

**Example**

```ts
import { PersistenceV2 } from '@kit.ArkUI';

@ObservedV2
class SampleClass {
  @Trace id: number = 0;
  count: number = 1;
}

@ObservedV2
class FatherSampleClass {
  @Trace sampleClass: SampleClass = new SampleClass();
}

// Persist the key-value pair with the key FatherSampleClass and the value as a new object of FatherSampleClass(), and assign it to source.
// TypeConstructorWithArgs refers to FatherSampleClass.
const source: FatherSampleClass | undefined = PersistenceV2.connect(FatherSampleClass, () => new FatherSampleClass());

@Entry
@Component
struct SampleComp {
  data: FatherSampleClass | undefined = source;

  build() {
    Column() {
      Text(`${this.data?.sampleClass.id}`)
    }
  }
}
```

## PersistenceErrorCallback

type PersistenceErrorCallback = (key: string, reason: 'quota' | 'serialization' | 'unknown', message: string, oldValue?: string) => void

Defines a callback used to return the cause of the persistence failure.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| key | string    | Yes  | Key of the error.  |
|reason| 'quota' \| 'serialization' \| 'unknown'    | Yes  | Reason of the error. The value can be **'quota'** (indicating that the storage quota exceeds the limit), **'serialization'** (indicating that serialization or deserialization fails), or **'unknown'** (indicating an unknown error).|
| message | string    | Yes  | Extra information about the error.  |
| oldValue | string    | No   | Old serialized data stored on the disk when deserialization fails. In non-deserialization failure scenarios, the default value of this parameter is **undefined**.<br> **Since:** 26.0.0.   |

**Example**

```ts
import { PersistenceV2, Type } from '@kit.ArkUI';

@ObservedV2
class SampleChild {
  @Trace id: number = 0;
  count: number = 10;
}

@ObservedV2
export class Sample {
  // For complex objects, use the @Type decorator to ensure successful serialization.
  @Type(SampleChild)
  @Trace sampleChild: SampleChild = new SampleChild();
}

// Callback used to receive persistence errors.
// PersistenceErrorCallback refers to (key: string, reason: string, msg: string, oldValue?: string) => {console.error(`error key: ${key}, reason: ${reason}, message: ${msg}, oldValue: ${oldValue}`);}.
PersistenceV2.notifyOnError((key: string, reason: string, msg: string, oldValue?: string) => {
  console.error(`error key: ${key}, reason: ${reason}, message: ${msg}, oldValue: ${oldValue}`);
});

@Entry
@ComponentV2
struct Index {
  // Create a KV pair whose key is Sample in PersistenceV2 (if the key exists, the data in PersistenceV2 is returned) and associate it with data.
  // Add @Local to decorate the data attribute that needs to change the connected object. (Changing the connected object is not recommended.)
  @Local data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;

  build() {
    Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
      .fontSize(30)
      .onClick(() => {
        this.data.sampleChild.id++;
      })
  }
}
```

## TypeConstructor\<T\>

Represents a class constructor.

### new

new(): T

Creates and returns an instance of the specified type T.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | Instance of the T type.|

**Example**

```ts
import { PersistenceV2, Type } from '@kit.ArkUI';

@ObservedV2
class SampleChild {
  @Trace id: number = 0;
  count: number = 10;
}

@ObservedV2
export class Sample {
  // For complex objects, use the @Type decorator to ensure successful serialization.
  // TypeConstructor refers to SampleChild.
  @Type(SampleChild)
  @Trace sampleChild: SampleChild = new SampleChild();
}

@Entry
@ComponentV2
struct Index {
  data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;

  build() {
    Column() {
      Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
        .fontSize(30)
        .onClick(() => {
          this.data.sampleChild.id++;
        })
    }
  }
}
```

## TypeDecorator

type TypeDecorator = \<T\>(type: TypeConstructor\<T\>) => PropertyDecorator

Defines the property decorator, which is used to decorate properties of the custom class in a nested class.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| type | [TypeConstructor\<T\>](#typeconstructort)    | Yes   | Type of the class property. Only custom class types are supported. Passing other types will cause persistence failure. |

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| PropertyDecorator    | Property decorator, used to decorate properties that belong to custom classes in nested classes. |

**Example**

```ts
import { PersistenceV2, Type } from '@kit.ArkUI';

@ObservedV2
class SampleChild {
  @Trace id: number = 0;
  count: number = 10;
}

@ObservedV2
export class Sample {
  // For complex objects, use the @Type decorator to ensure successful serialization.
  // TypeDecorator refers to @Type.
  @Type(SampleChild)
  @Trace sampleChild: SampleChild = new SampleChild();
}

@Entry
@ComponentV2
struct Index {
  data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;

  build() {
    Column() {
      Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
        .fontSize(30)
        .onClick(() => {
          this.data.sampleChild.id++;
        })
    }
  }
}
```

When @Type is used to decorate attributes of a nested class, only the custom class type is supported. If other class types are transferred, the persistence will fail.
<!--code_no_check-->
```ts
@ObservedV2
class SampleChild {
  @Trace id: number = 0;
  count: number = 10;
}

@ObservedV2
class Sample {
  // Recommended method: Decorate the sampleChild attribute of the custom Sample class, whose type is SampleChild.
  @Type(SampleChild)
  @Trace sampleChild: SampleChild = new SampleChild();

  // Not recommended. The type of the nested class of the decorated attributes is Array<number>.
  @Type(Array<number>)
  @Trace value: Array<Array<number>> = new Array();
}
```

## GetterCallback<sup>20+</sup>

type GetterCallback\<T\> = () => T

Defines a callback used to obtain a value.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type| Description                                            |
| ---- | ------------------------------------------------ |
| T    | Value obtained by the callback function. |

**Example**

```ts
import { Binding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: Binding<number>) {
  Row() {
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // num1.value += 1; will throw an error because the Binding element does not support modification.
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 5;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        // The first parameter of the UIUtils.makeBinding function must be a GetterCallback.
        UIUtils.makeBinding<number>(
          () => this.number1 // GetterCallback
        )
      )
    }
  }
}
```

## SetterCallback<sup>20+</sup>

type SetterCallback\<T\> = (newValue: T) => void

Defines a callback used to set a value.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description    |
| ------ | ---- | ---- | ------------ |
| newValue | T    | Yes  | New value to be set. This parameter is passed when the bound value is changed.  |

**Example**

```ts
import { MutableBinding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: MutableBinding<number>) {
  Row() {
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // MutableBinding supports mutability. You can change the value of num1.value
        num1.value += 1;
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 10;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        // The second parameter of the UIUtils.makeBinding function must be a SetterCallback.
        UIUtils.makeBinding<number>(
          () => this.number1, // GetterCallback
          (val: number) => {
            this.number1 = val;
          }) // SetterCallback is mandatory. Otherwise, a runtime error will be thrown.
      )
    }
  }
}
```

## Binding\<T\><sup>20+</sup>

Represents the generic class for read-only data binding, which can bind data of any type.

### value<sup>20+</sup>
get value(): T

Obtains a bound value.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type            | Description                                                        |
| -------------------- | ------------------------------------------------------------ |
| T | Currently bound value. The return value type is the generic parameter **T**, which is consistent with the type defined by **Binding\<T\>**. |

**Example**

```ts
import { Binding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: Binding<number>) {
  // The first parameter of CustomButton is Binding, which is a generic class for read-only data binding.
  Row() {
    // num1.value Binding can use the bound value.
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // num1.value += 1; will throw an error because the generic class bound to the read-only data does not support modification.
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 5;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        UIUtils.makeBinding<number>(
          () => this.number1 // GetterCallback
        )
      )
    }
  }
}
```

## MutableBinding\<T\><sup>20+</sup>

Represents a generic class for mutable data binding, which allows the read and write operations on the bound value and provides complete **get** and **set** accessors.

### value<sup>20+</sup>
set value(newValue: T)

Provides the **set** accessor to set a new value for the current bound value. The **set** accessor must be provided when the **MutableBinding** class instance is constructed. Otherwise, a runtime error will be thrown when the **set** accessor is triggered.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type  | Mandatory| Description                                  |
| ------ | ------ | ---- | -------------------------------------- |
| newValue  | T | Yes   | New value to set. This parameter is passed in when the bound value is changed. The type is the same as the generic **T** defined by **MutableBinding\<T\>**.  |

### value<sup>20+</sup>
get value(): T

Provides a **get** accessor to obtain the current bound value.

**Atomic service API**: This API can be used in atomic services since API version 20.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type            | Description                                                        |
| -------------------- | ------------------------------------------------------------ |
| T | Currently bound value. The return value type is the generic parameter **T**, which is consistent with the type defined by **MutableBinding\<T\>**. |

**Example**

```ts
import { MutableBinding, UIUtils } from '@kit.ArkUI';

@Builder
function CustomButton(num1: MutableBinding<number>) {
  // The second parameter of CustomButton is MutableBinding, which is a generic class of mutable data binding.
  Row() {
    Button(`Custom Button: ${num1.value}`)
      .onClick(() => {
        // The generic class of mutable data binding can be used to modify the bound value.
        num1.value += 1;
      })
  }
}

@Entry
@ComponentV2
struct CompV2 {
  @Local number1: number = 10;

  build() {
    Column() {
      Text('parent component')

      CustomButton(
        UIUtils.makeBinding<number>(
          () => this.number1, // GetterCallback
          (val: number) => {
            this.number1 = val;
          }) // SetterCallback is mandatory. Otherwise, a runtime error will be thrown.
      )
    }
  }
}
```

## CustomComponentContext

The `CustomComponentContext` class provides access to component-level services, including the reuse pool. You can obtain an instance through [UIUtils.getCustomComponentContext](#getcustomcomponentcontext). You must not implement or override this API on your own.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

### getReusePool

getReusePool(): IReusePool | undefined

Obtains the global reuse pool of the custom component. If the component or its upper-level component does not configure the global reuse pool using `reusePool` and `poolAccepts`, **undefined** is returned. For details about how to configure the global reuse pool, see [Global Reuse: Centralized Component Recycling and Reuse](../../../application-dev/ui/state-management/arkts-global-reuse-pool.md).

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type                                  |  Description                         |
| -------------------------------------- | ------------------------------------------------ |
| [IReusePool](#ireusepool) \| undefined | If a global reuse pool is configured for the current component, the reuse pool information is returned. Otherwise, **undefined** is returned.|

**Example**

```ts
import { UIUtils } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableChild {
  build() {
    Text('ReusableChild')
  }
}

@Entry
@ComponentV2({ reusePool: 'perInstance', poolAccepts: [ReusableChild], freezeWhenInactive: false })
struct PoolOwner {
  checkPool() {
    const pool = UIUtils.getCustomComponentContext(this).getReusePool();
    if (pool) {
      console.info('Global reuse pool configured.');
    } else {
      console.info('No global reuse pool configured.');
    }
  }

  build() {
    Column() {
      ReusableChild()
      Button('Check Pool')
        .onClick(() => {
          this.checkPool();
        })
    }
  }
}
```

### getDefaultReusePool

getDefaultReusePool(): IDefaultReusePool | undefined

Obtains the default reuse pool owned by this custom component. Unlike the global reuse pool returned by [getReusePool](#getreusepool), the default reuse pool is used to cache the direct child components recycled by this component, without requiring your configuration. If the component has a default reuse pool, the default reuse pool is returned. Otherwise, `undefined` is returned.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type | Description |
| -------- | -------- |
| [IDefaultReusePool](#idefaultreusepool) \| undefined | If the current component has a default reuse pool, the default reuse pool is returned. Otherwise, `undefined` is returned. |

**Example**

In the following example, clicking the **Recycle child** button recycles the custom component into the default reuse pool, and clicking the **Clear** button releases the components in the default reuse pool.

```ts
import { UIUtils } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableChild {
  @Param label: string = '';
  aboutToAppear() {
    console.info(`ReusableChild [${this.label}] aboutToAppear`);
  }
  aboutToDisappear() {
    console.info(`ReusableChild [${this.label}] aboutToDisappear`);
  }
  aboutToRecycle() {
    console.info(`ReusableChild [${this.label}] aboutToRecycle`);
  }
  aboutToReuse() {
    console.info(`ReusableChild [${this.label}] aboutToReuse`);
  }

  build() {
    Text(`ReusableChild: ${this.label}`)
  }
}

@Entry
@ComponentV2
struct Index {
  @Local showChild: boolean = true;

  clearDefaultPool() {
    // Obtain the default reuse pool of the current component.
    const pool = UIUtils.getCustomComponentContext(this).getDefaultReusePool();
    if (!pool) {
      console.info('No default reuse pool available.');
      return;
    }
    // Clear all components in the default reuse pool.
    pool.clearCache();
    // You can also clear only the components whose reuseId is 'A'.
    // pool.clearCache('A');
  }

  build() {
    Column() {
      if (this.showChild) {
        ReusableChild({ label: 'A' })
          .reuse({ reuseId: () => 'A' })
      }
      Button('Recycle child')
        .onClick(() => {
          // Switch the if branch to trigger child component recycling.
          this.showChild = false;
        })
      Button('Clear')
        .onClick(() => {
          // Actively clear the reuse pool.
          this.clearDefaultPool();
        })
    }
  }
}
```

### enableAsyncLoad

enableAsyncLoad(options?: CustomComponentAsyncLoadOptions): void

Sets the current custom component to asynchronous loading. The component creation (instantiation) remains synchronous, while its content construction (execution of the [build](arkui-ts/ts-custom-component-lifecycle.md#build) function) is deferred by the framework to an asynchronous task, so that it no longer blocks the construction and rendering of the current frame.

After a successful call, the custom component enters the asynchronous loading state managed by the component context.

Before loading is complete, the registered placeholder component is displayed (the placeholder template registered through [PlaceholderRegister](./arkts-apis-placeholderregister.md), when configured and found) or no content is displayed. After loading is complete, the placeholder component is automatically replaced with the actual content, and the framework automatically triggers a rendering update.

For details about the usage and restrictions, see Asynchronous Loading of Custom Components.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------- | ------------------------------------------------------------------- | ---- | ------------------------------------------------------------------------------------------------- |
| options | [CustomComponentAsyncLoadOptions](#customcomponentasyncloadoptions) | No | Asynchronous loading configuration. The default value `undefined` means that no placeholder component is displayed before loading is complete, and the default timeout threshold (1000 ms) is used. |

**Example:**

The following example calls **enableAsyncLoad** in the function decorated by **\@ComponentInit** to set the current component to asynchronous loading:

```ts
import { UIUtils, ComponentInit } from '@kit.ArkUI';

@ComponentV2
struct HeavyComponent {
  @ComponentInit
  init() {
    // Call during component construction to enter asynchronous loading (timeout defaults to 1000 ms; no placeholder is displayed before loading completes).
    UIUtils.getCustomComponentContext(this).enableAsyncLoad();
  }

  build() {
    Text('Actual content')
  }
}
```

## CustomComponentAsyncLoadOptions

Describes the configuration options for asynchronous loading of a custom component, which are used as the input parameters of [enableAsyncLoad](#enableasyncload).

### Attributes

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name        | Type                                                                         | Read-Only | Optional | Description |
| ----------- | ---------------------------------------------------------------------------- | ---- | ---- | ---- |
| placeholder | [PlaceholderOptions](./arkts-apis-placeholderregister.md#placeholderoptions) | No   | Yes   | Placeholder component displayed during asynchronous loading. **id** points to the template registered through [getPlaceholderRegister()](./arkts-apis-uicontext-uicontext.md#getplaceholderregister), and **size** indicates a layout suggestion of the [SizeOptions](arkui-ts/ts-types.md#sizeoptions) type. If configured, this size participates in measurement as the ideal size of the placeholder root node: numeric values are in vp, strings with a unit retain their unit, and the Resource type is treated as not set. If **size** is not configured, or if one of its dimensions is not set or is invalid, the placeholder component is laid out according to the settings of the placeholder template itself.<br/>If **placeholder** is not configured, or if its **id** is empty or not registered, no placeholder component is displayed before asynchronous loading completes.<br/>Default value: **undefined** |
| timeout     | number                                                                       | No   | Yes   | Timeout threshold for asynchronous loading, in ms, counted from when asynchronous loading takes effect.<br/>The value can be any number: **NaN** is handled as the default value, positive/negative infinity is handled as a negative value, and a positive decimal is rounded up to a whole millisecond. If the component is not loaded within this threshold, the framework forcibly loads the component in a subsequent frame, and the number of components forcibly loaded in a single frame does not exceed the system-defined upper limit. A value of **0** means no waiting: the component is forcibly loaded in a subsequent frame. A negative value (including positive/negative infinity) means never timing out: the component keeps waiting until asynchronous loading completes.<br/>Default value: **1000** |

**Example**

The following example configures the placeholder component and the timeout threshold. The placeholder template is registered in the same way as the scrolling placeholder registration. For details, see [\@ohos.arkui.placeholderRegister](./arkts-apis-placeholderregister.md).

```ts
import { UIUtils, ComponentInit } from '@kit.ArkUI';

@ComponentV2
struct HeavyComponent {
  @ComponentInit
  init() {
    UIUtils.getCustomComponentContext(this).enableAsyncLoad({
      placeholder: {
        // id points to the placeholder template registered through PlaceholderRegister.
        id: 'heavyPlaceholder',
        // Suggested placeholder size, in vp.
        size: { height: 120 }
      },
      // If loading is not completed within 3 seconds, the framework forces loading in subsequent frames.
      timeout: 3000
    });
  }

  build() {
    Text('Actual content')
  }
}
```

## IReusePool

The `IReusePool` API provides features related to the global reuse pool on custom components, including querying the current number and upper limit of recycled components and pre-rendering reusable components into the reuse pool. It is suitable for scenarios where you need to manually manage and optimize component reuse efficiency. You can obtain an instance through [CustomComponentContext.getReusePool](#getreusepool). You must not implement or override this API on your own.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

### getReusableInfo

getReusableInfo(constructor: ReusableComponentConstructor, reuseId?: string): IReusableInfo[] | IReusableInfo | undefined

Obtains the information about the recycling instance of a given reusable component type in this reuse pool.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name       | Type                                | Mandatory|  Description           |
| ------------ | ------------------------------------ | ---- | --------------------------------------------------------------------------------------------------------------------------- |
| constructor | [ReusableComponentConstructor](#reusablecomponentconstructor) | Yes  | Constructor of the reusable custom component to be queried.|
| reuseId      | string   | No  | Reuse ID for filtering. If specified, only the information about the reuse pool with the reuse ID is returned. The default value is **undefined**, indicating that information about all reuse pools is returned.  |

**Return value**

| Type| Description|
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [IReusableInfo](#ireusableinfo)[] \| [IReusableInfo](#ireusableinfo) \| undefined | If the reuse pool is not configured to accept the given component type, **undefined** is returned.<br>If **reuseId** is specified, a single **IReusableInfo** is returned (even if **count** is set to **0** and **maxCount** is set to the default value).<br>If the `reuseId` parameter is not specified and the reusable component is created without a reuse ID, a single **IReusableInfo** is returned.<br>If the `reuseId` parameter is not specified but the reusable component is created with a reuse ID, an `Array<IReusableInfo>` is returned, providing a separate entry for each reuse ID with a positive count or a non-default **maxCount**, plus an entry of `reuseId: undefined`.|

**Example**

```ts
import { UIUtils, IReusableInfo } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableChild {
  aboutToRecycle() {
    console.info('ReusableChild aboutToRecycle');
  }
  aboutToReuse() {
    console.info('ReusableChild aboutToReuse');
  }

  build() {
    Text('ReusableChild')
  }
}

@Entry
@ComponentV2({ reusePool: 'perInstance', poolAccepts: [ReusableChild], freezeWhenInactive: false })
struct PoolOwner {
  @Local showChild: boolean = true;

  inspectPool() {
    const pool = UIUtils.getCustomComponentContext(this).getReusePool();
    if (!pool) {
      return;
    }

    // Query the type of components accepted by the pool.
    const info = pool.getReusableInfo(ReusableChild);
    if (info === undefined) {
      console.info('No reuse pool that accepts ReusableChild');
    } else if (Array.isArray(info)) {
      // Multiple reuseId buckets are used.
      info.forEach((item: IReusableInfo, i: number) => {
        console.info(`[${i}] reuseId=${item.reuseId}, count=${item.count}, maxCount=${item.maxCount}`);
      });
    } else {
      // Single entry (reuseId is not used, or a specific reuseId is queried).
      console.info(`count=${info.count}, maxCount=${info.maxCount}`);
    }

    // Query a specific reuseId. A single IReusableInfo is always returned.
    const bucketInfo = pool.getReusableInfo(ReusableChild, 'A') as IReusableInfo;
    console.info(`reuseId 'A': count=${bucketInfo.count}, maxCount=${bucketInfo.maxCount}`);
  }

  build() {
    Column() {
      Button('Switch Child Component')
        .onClick(() => {
          this.showChild = !this.showChild;
        })
      Button('Check Pool')
        .onClick(() => this.inspectPool())
      if (this.showChild) {
        ReusableChild()
          .reuse({ reuseId: () => 'A' })
      }
    }
  }
}
```

### preRender

preRender(builder: WrappedBuilder\<[]\>, times: number): Promise\<void\>

Invokes an idle task to pre-create a reusable component and put it into the reuse pool before it is used for the first time.

> **NOTE**
>
> 1. `preRender` only places components that are configured to be accepted by the pool into the pool. Components that are not accepted by the pre-rendering pool are created and destroyed immediately.
>
> 2. During pre-rendering, components are not reused from the pool. The pool only accepts newly created instances.
>
> 3. The **@Builder** decorated function performs complete deep rendering, including nested child components.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type                | Mandatory|  Description                           |
| ------- | -------------------- | ---- | --------------------------------------------------------------------------------------------------------------------------------- |
| builder | [WrappedBuilder](././arkui-ts/ts-universal-wrapBuilder.md#wrappedbuilder)\<[]\> | Yes  | **WrappedBuilder** that contains the @Builder decorated function to be executed *times* times. One or more [@Reusable](../../ui/state-management/arkts-create-custom-components.md#reusable)/[@ReusableV2](../../ui/state-management/arkts-create-custom-components.md#reusablev2) components should be created for each execution.|
| times   | number               | Yes  | Number of times the @Builder decorated function is executed. The value is a positive integer. If 0 or a negative number is passed, the value does not take effect. If a decimal is passed, it is rounded up.|

**Return value**

| Type| Description |
| --------------- | ------------------------------------------------------------------------------------------------------------------- |
| Promise\<void\> | Promise that is fulfilled when the idle task completes successfully. This promise returns no value. If the pre-rendering task fails to be executed, the promise will be rejected.|

**Example**

```ts
import { UIUtils, IReusableInfo } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableComponent {
  @Param param: number = 8;

  aboutToAppear() {
    console.info('ReusableComponent aboutToAppear');
  }
  aboutToReuse() {
    console.info('ReusableComponent aboutToReuse');
  }

  build() {
    Column() {
      Text(`ReusableComponent ${this.param}`)
    }
  }
}

@Builder 
function preRenderBuilder() {
  ReusableComponent()
}

@Entry
@ComponentV2({ reusePool: 'shared', poolAccepts: [ReusableComponent], freezeWhenInactive: false })
struct Index {
  @Local onUIFullyLoaded: boolean = false;

  aboutToAppear() {
    // Obtain the pool and schedule pre-rendering.
    const pool = UIUtils.getCustomComponentContext(this).getReusePool();
    // Preload the reusable components in preRenderBuilder to this global reuse pool and execute preRenderBuilder once.
    pool!.preRender(new WrappedBuilder<[]>(preRenderBuilder), 1)
      .then(() => {
        console.info('ReusableComponent preRender completes');
      });
  }

  checkPool() {
    // Obtain the number of components in the global reuse pool.
    const reusePool = UIUtils.getCustomComponentContext(this).getReusePool();
    const reusableInfo: IReusableInfo = reusePool!.getReusableInfo(ReusableComponent) as IReusableInfo;
    console.info(`ReusableComponent reuse pool count=${reusableInfo.count}`);
  }

  build() {
    Column({ space: 5 }) {
      Button('Switch')
        .onClick(() => {
          this.onUIFullyLoaded = !this.onUIFullyLoaded;
        })
        .width(100)
      Button('Check pool')
        .onClick(() => {
          this.checkPool();
        })
        .width(100)
      CompA({ showFullUI: this.onUIFullyLoaded })
    }
    .width('100%')
  }
}

@ComponentV2
struct CompA {
  @Require @Param showFullUI: boolean;

  build() {
    if (this.showFullUI) {
      // This will reuse the pre-rendered instance from the pool.
      ReusableComponent()
    }
  }
}
```

## IDefaultReusePool

Provides features related to the default reuse pool on custom components, including clearing components in the reuse pool. You can obtain the instance through [CustomComponentContext.getDefaultReusePool](#getdefaultreusepool), but must not implement or override this API on your own.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

### clearCache

clearCache(reuseId?: string): void

Clears components from the reuse pool. If `reuseId` is specified, only the reusable custom components corresponding to the `reuseId` are cleared; if it is not specified, all components in the reuse pool are cleared.

> **NOTE**
>
> 1. Components that have been taken out of the reuse pool and are currently being reused are not affected.
> 2. If a nonexistent or empty-string `reuseId` is passed in, this call has no effect.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ------ | ---- | -------- |
| reuseId | string | No | Reuse ID of the reusable custom component in the reuse pool to be cleared.<br>Default value: **undefined**, which means all components in the reuse pool are cleared. |

**Example**

In the following example, clicking the **Recycle A** button or the **Recycle B** button recycles the custom components into the default reuse pool, clicking the **Clear All** button releases all components in the default reuse pool, and clicking the **Clear A** button releases the components whose reuseId is A in the default reuse pool.

```ts
import { UIUtils } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct ReusableChild {
  @Param label: string = '';
  aboutToAppear() {
    console.info(`ReusableChild [${this.label}] aboutToAppear`);
  }
  aboutToDisappear() {
    console.info(`ReusableChild [${this.label}] aboutToDisappear`);
  }
  aboutToRecycle() {
    console.info(`ReusableChild [${this.label}] aboutToRecycle`);
  }
  aboutToReuse() {
    console.info(`ReusableChild [${this.label}] aboutToReuse`);
  }

  build() {
    Text(`ReusableChild: ${this.label}`)
  }
}

@Entry
@ComponentV2
struct Index {
  @Local showA: boolean = true;
  @Local showB: boolean = true;

  build() {
    Column() {
      if (this.showA) {
        ReusableChild({ label: 'A' })
          .reuse({ reuseId: () => 'A' })
      }
      if (this.showB) {
        ReusableChild({ label: 'B' })
          .reuse({ reuseId: () => 'B' })
      }
      Button('Recycle A')
        .onClick(() => {
          // Switch the if branch to trigger child component recycling.
          this.showA = false;
        })
      Button('Recycle B')
        .onClick(() => {
          // Switch the if branch to trigger child component recycling.
          this.showB = false;
        })
      Button('Clear All')
        .onClick(() => {
          // Clear all components in the default reuse pool.
          UIUtils.getCustomComponentContext(this).getDefaultReusePool()?.clearCache();
        })
      Button('Clear A')
        .onClick(() => {
          // Clear only the components whose reuseId is 'A'.
          UIUtils.getCustomComponentContext(this).getDefaultReusePool()?.clearCache('A');
        })
    }
  }
}
```

## IReusableInfo

The **IReusableInfo** API provides information about the current number and maximum number of reusable components managed by the reuse pool.

### Attributes

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Parameter    | Type  | Read-Only| Optional|  Description                              |
| -------- | ------ | ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| count    | number | Yes  | No  | Number of components currently recycled in the pool. If **reuseId** is specified, **count** indicates the number of components with the reuse ID.                                  |
| maxCount | number | No  | No  | Maximum number of components that can be recycled in the pool. If **reuseId** is specified, **maxCount** indicates the number of components with the reuse ID. Setting **maxCount** to a value smaller than that of **count** will cause the framework to asynchronously clear redundant components. During a delay, the value of **count** may temporarily exceed that of **maxCount**. Default value: **100**; maximum value: **200**; minimum value: **0**. If the assigned value is out of range, the value close to the maximum or minimum value is used. If the assigned value is a decimal, it is rounded down.|
| reuseId  | string | Yes  | Yes  | Reuse ID specified when a component is recycled. If the component is not recycled using **reuseId**, **undefined** is used.                                |

**Example**

```ts
import { UIUtils, IReusableInfo } from '@kit.ArkUI';

@ReusableV2
@ComponentV2
struct TestChild {
  @Param label: string = '';
  aboutToAppear() {
    console.info(`TestChild [${this.label}] aboutToAppear`);
  }
  aboutToReuse() {
    console.info(`TestChild [${this.label}] aboutToReuse`);
  }
  aboutToRecycle() {
    console.info(`TestChild [${this.label}] aboutToRecycle`);
  }
  aboutToDisappear() {
    console.info(`TestChild [${this.label}] aboutToDisappear`);
  }

  build() {
    Text(`Child component: ${this.label}`)
  }
}

@Entry
@ComponentV2({ reusePool: 'perInstance', poolAccepts: [TestChild], freezeWhenInactive: false })
struct PoolOwner {
  @Local showA: boolean = true;
  @Local showB: boolean = true;

  controlPool() {
    const pool = UIUtils.getCustomComponentContext(this).getReusePool();
    if (!pool) {
      return;
    }

    // Query all recycled TestChild instances.
    const info = pool.getReusableInfo(TestChild);
    if (info && !Array.isArray(info)) {
      console.info(`TestChild: count=${info.count}, maxCount=${info.maxCount}`);
      // Limit the cache to 5 components.
      info.maxCount = 5;
    }

    // Clear specific reuseId buckets by setting maxCount to 0.
    const bucketB = pool.getReusableInfo(TestChild, 'B') as IReusableInfo;
    if (bucketB) {
      bucketB.maxCount = 0; // Evict only the 'B' reuseId bucket.
    }
  }

  build() {
    Column() {
      Button('Switch to A')
        .onClick(() => {
          this.showA = !this.showA;
        })
      Button('Switch to B')
        .onClick(() => {
          this.showB = !this.showB;
        })
      Button('Control Pool')
        .onClick(() => this.controlPool())
      if (this.showA) {
        TestChild({ label: 'A' })
          .reuse({ reuseId: () => 'A' })
      }
      if (this.showB) {
        TestChild({ label: 'B' })
          .reuse({ reuseId: () => 'B' })
      }
    }
  }
}
```

## ReusableComponentConstructor

type ReusableComponentConstructor = Function

Function for initializing the reusable custom component.

**Since**: 26.0.0

**Atomic service API**: This API can be used in atomic services since API version 26.0.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

## RecoverableStorage

Provides the capability to automatically save and restore the declared state variables when an application is terminated by resource control or exits abnormally. After a variable is declared through [connect](#connect-1), its value is automatically saved at the save timing of the system recovery link and automatically restored upon the next recovery restart. For details about the UI usage, see [RecoverableStorage: Recoverable UI State Storage](../../ui/state-management/arkts-new-recoverablestorage.md).

>**NOTE**
>
>Recoverable scenarios include:
>
>- Resource control termination (for example, low memory): restores the value saved when the application goes to the background. The prerequisite is that the application has called [setRestoreEnabled](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14)(true) to enable the recovery capability.
>
>- **JS_ERROR** and **APP_FREEZE** abnormal exit: the value at the moment the exception occurs is saved and restored after the system automatically restarts. The prerequisites are that the application has called [enableAppRecovery](../apis-ability-kit/js-apis-app-ability-appRecovery.md#apprecoveryenableapprecovery) in  **onCreate** of **AbilityStage** (the default parameters meet the requirements), called [restoreWindowStage](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#restorewindowstage) in **onCreate** of **UIAbility**, set `recoverable` to **true** for the UIAbility in the [abilities](../../quick-start/module-configuration-file.md#abilities) tag of **module.json5**, and not registered an error observer.
>
>Only the startup initiated by the system with recovery and restart parameters performs recovery. A manual startup of the application by the user is always a cold start, and [connect](#connect-1) returns the default value.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

### connect

static&nbsp;connect\<T&nbsp;extends&nbsp;object,&nbsp;S&nbsp;extends&nbsp;object\>( <br>
&nbsp;&nbsp;&nbsp;&nbsp;params:&nbsp;RecoverableConnectOptions\<T,&nbsp;S\> <br>
):&nbsp;T

Declares a recoverable state variable. If the variable already exists (in memory or in a snapshot), the stored value is returned; otherwise, the default value is constructed through [defaultCreator](#recoverableconnectoptionst-s) and returned.

> **NOTE**
>
>1. Only object types are supported, and primitive types are not. Passing a primitive type such as number, string, or boolean throws an error code.
>
>2. When the same key of the same instance is connected repeatedly with the same type, the existing reference is returned; when the type does not match, an error code is thrown.
>
>3. During recovery and restart, the recovered value takes precedence over the default value; when recovery fails, the default value constructed through [defaultCreator](#recoverableconnectoptionst-s) is returned, and the error is reported through `notifyOnError`.
>
>4. The typical usage is to modify the attributes of the connected object (for example, `this.draft.text = 'new text'`). Conversely, reassigning the variable as a whole (for example, `this.draft = new Draft()`) invalidates the stored reference, and subsequent modifications are not tracked.
>
>5. Variables are isolated by the window-level instance ID obtained from the component input parameter, and variables belonging to different window instances do not affect each other.
>
>6. The maximum serialized data size that a single instance can store is 150 KB, and the recommended total data size does not exceed 100 KB. Data exceeding the limit is not saved, and the error is reported through `notifyOnError`.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------| ---- | ---------------------- |
| params | [RecoverableConnectOptions\<T, S\>](#recoverableconnectoptionst-s) | Yes | Connection options, used to configure the component instance (**component**), variable type (**type**), and default value constructor (**defaultCreator**) of the connection. |

**Return value**

| Type | Description |
| ---- | ------------------------------------------------------------ |
| T | Recovered value or default value returned when the connection succeeds. |

**Error code:**

For details about the error codes, see [State Management Error Codes](./errorcode-stateManagement.md).

| ID | Error Message |
| -------- | -------- |
| 140124 | Unsupported type or parameters. |

**Example:**

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// Type of the recoverable state variable.
class Draft {
  public text: string = '';
  constructor(text: string = '') {
    this.text = text;
  }
}

@Entry
@Component
struct DraftPage {
  // Connect the recoverable state variable.
  @State draft: Draft = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance.
    type: Draft,
    defaultCreator: (): Draft => new Draft('')
  });

  build() {
    Column() {
      TextInput({ text: this.draft.text })
        .onChange((v: string) => { this.draft.text = v; })
    }
  }
}
```

### keys

static&nbsp;keys(component:&nbsp;BaseCustomComponent):&nbsp;Array\<string\>

Obtains the keys of all recoverable state variables registered by a specified component instance. Instances are distinguished by the window-level instance ID (the unique identifier of each window instance).

> **NOTE**
>
> The order of keys in the returned array is unrelated to the registration order.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------| ---- | ---------------------- |
| component | [BaseCustomComponent](../../ui/state-management/arkts-create-custom-components.md) | Yes | Custom component instance. When used in a custom component, pass **this** directly. |

**Return value**

| Type | Description |
| ---- | ------------------------------------------------------------ |
| Array\<string\> | All keys registered for the current instance. An empty array is returned when no variable is registered. |

**Example**

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// Type of the recoverable state variable.
class Draft {
  public text: string = '';
}

@Entry
@Component
struct MyPage {
  // Connect the recoverable state variable.
  @State draft: Draft = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance.
    type: Draft,
    defaultCreator: (): Draft => new Draft()
  });
  @State keys: string[] = [];   // Save the query result.

  build() {
    Column() {
      // Query all keys registered for the current instance.
      Button('keys').onClick(() => {
        this.keys = RecoverableStorage.keys(this);
      })
      Text(this.keys.join(','))
    }
  }
}
```

### remove

static&nbsp;remove\<T\>(component:&nbsp;BaseCustomComponent,&nbsp;keyOrType:&nbsp;string&nbsp;|&nbsp;TypeConstructorWithArgs\<T\>):&nbsp;void

Removes the recoverable state variable of the specified key in the specified component instance. Instances are distinguished by the window-level instance ID. After removal, the variable is no longer saved or restored, and the default value is returned when the key is connected again through [connect](#connect-1).

>**NOTE**
>
>A warning is generated when removing a key that does not exist.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------| ---- | ---------------------- |
| component | [BaseCustomComponent](../../ui/state-management/arkts-create-custom-components.md) | Yes | Custom component instance. When used in a custom component, pass **this** directly. |
| keyOrType | string&nbsp;\|&nbsp;[TypeConstructorWithArgs\<T\>](#typeconstructorwithargst) | Yes | Key for removal. If a type is passed, the variable whose key is the type name is removed. |

**Example**

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// Type of the recoverable state variable.
class Draft {
  public text: string = '';
}

@Entry
@Component
struct MyPage {
  // Connect the recoverable state variable. If no key is specified, the type name is used as the key.
  @State draft: Draft = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance.
    type: Draft,
    defaultCreator: (): Draft => new Draft()
  });

  build() {
    Column() {
      // Remove the recoverable state variable by key, where the key is the type name Draft.
      Button('remove by key').onClick(() => {
        RecoverableStorage.remove(this, 'Draft');
      })
      // Remove the recoverable state variable by type, which is equivalent to removing the variable whose key is the type name Draft.
      Button('remove by type').onClick(() => {
        RecoverableStorage.remove(this, Draft);
      })
    }
  }
}
```

## RecoverableConnectOptions\<T, S\>

Defines the connection options of [RecoverableStorage.connect](#connect-1), which are used to specify the component instance (**component**), variable type (**type**), and default constructor (**defaultCreator**) for connection, with optional configuration of the key, container element constructor, and error callback.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
|--------|------| ---- | ---- | ---------------------- |
| component | [BaseCustomComponent](../../ui/state-management/arkts-create-custom-components.md) | No | No | Custom component instance. When used in a custom component, pass **this** directly. |
| type | [TypeConstructorWithArgs\<T\>](#typeconstructorwithargst) | No | No | Type of the recoverable state variable.<br>Only object types are supported. |
| key | string | No | Yes | Key of the recoverable state variable.<br>If not specified, the type name is used as the key. |
| defaultCreator | [StorageDefaultCreator\<T\>](#storagedefaultcreatort) | No | No | Default constructor.<br>It is used on the first connection and as a fallback when recovery fails. |
| defaultSubCreator | StorageDefaultCreator\<S\> | No | Yes | Container element constructor, used to reconstruct nested objects in a container during recovery.<br>It is effective only for the top level of container types (**Array**/**Map**/**Set**). |
| notifyOnError | [NotifyOnErrorCallback](#notifyonerrorcallback) | No | Yes | Callback invoked when a serialization/deserialization error occurs, used to obtain the cause and the affected key when saving/recovery fails.<br>If not specified, errors are handled internally and do not cause the application to crash. |

## RecoverableStorageError

Defines the error information reported by [RecoverableStorage](#recoverablestorage) through the **notifyOnError** callback, including the error reason (**reason**), the list of affected keys (**keys**), and additional information (**message**), to help locate the cause of a save or recovery failure.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
|--------|------| ---- | ---- | ---------------------- |
| reason | 'serialization' \| 'deserialization' | No | No | Error reason. **'serialization'** indicates a saving failure (for example, the data exceeds the upper limit or contains unsupported data), and **'deserialization'** indicates a recovery failure (for example, data corruption or type mismatch). Errors at the connect entry (unsupported type or invalid parameter) are thrown directly and are not reported through this callback. |
| keys | Array\<string\> | No | No | List of keys of the recoverable state variables affected by the saving or recovery failure. |
| message | string | No | No | Additional information about the error. |

## NotifyOnErrorCallback

type&nbsp;NotifyOnErrorCallback&nbsp;=&nbsp;(error:&nbsp;RecoverableStorageError)&nbsp;=>&nbsp;void

Defines the callback type used to report serialization/deserialization errors of [RecoverableStorage](#recoverablestorage). It is set in the connection options (**notifyOnError**). The callback is executed on the UI thread and must not throw exceptions.

**Since**: 26.1.0

**Atomic service API**: This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------| ---- | ---------------------- |
| error | [RecoverableStorageError](#recoverablestorageerror) | Yes | Error message. |
