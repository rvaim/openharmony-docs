---
kits: ["ArkTS Kit / Ark Programming Language"]
description: "Summarizes common issues and workarounds in the ArkTS runtime: covering scenarios such as regular expression operation results inconsistent with expected, catching and locating exceptions inside Async functions, Array.flatMap() handling Proxy arrays, and key type differences in Proxy handler and JSON.stringify() replacer compared to the ECMAScript specification."
keywords: [ArkTS common runtime issues, regular expression operation, workaround, Async function exception, unhandledRejection, Array.flatMap, Proxy, TypedArray, inline cache, JSON.stringify, parseFloat]
doctype: faq
status: active
---

# ArkTS Runtime FAQs
<!--Kit: ArkTS-->
<!--Subsystem: ArkCompiler-->
<!--Owner: @xiongluo96-->
<!--Designer: @xiongluo96-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=955b34c7649c9325c4766e534488bf8ac5d5cd4b translatedAt=2026-12-09T08:35:27.568Z pushedAt=2026-12-11T03:31:50.395Z nl=1 -->

## Unexpected Outputs in Regular Expressions

Regular expressions may produce unexpected results in the following scenarios.

### Inconsistent \b Handling

<!-- @[test_wordBoundaryInArkRegex](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let str = '\u2642';
let res = str.replace(/\b/g, '/');
console.info('res = ' + res);
// expected output: res = ♂
// actual output: res = /♂/
```

Workaround: None.

> **NOTE**
> 
> When regular expressions match \b (word boundaries), certain non-ASCII characters are incorrectly treated as ASCII characters, causing non-word boundaries to be mistakenly identified as word boundaries.

### Unexpected Output with Lookaheads ((?=pattern) or (?!pattern)) Nested in Lookbehinds ((?<=pattern) or (?<!pattern))

<!-- @[test_lookbehindWithNestedLookahead](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->    

``` TypeScript
console.info(`res:${'abcdef'.match(/(?<=ab(?=c)cd)ef/)}`);
// expected output: res:ef
// actual output: res:null
```

Workaround: Replace /(?<=ab(?=c)cd)ef/ with /(?<=abcd)ef/.

### Inconsistent Case Handling

<!-- @[test_regexIgnoreCaseCaseFolding](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let res = /\u{10400}/ui.test('\u{10428}');
console.info('res = ' + res);
// expected output: res = true
// actual output: res = false
```

Workaround: None.

### Unexpected Output of lastIndex in /()/ug

<!-- @[test_regexLastIndexWithEmptyGroupInGlobalUnicodeMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let L = '\ud800';
let T = '\udc00';
let u = /()/ug;
u.lastIndex = 1;
u.exec(L + T + L + T);
console.info('u.lastIndex = ' + u.lastIndex);
// Expected output: u.lastIndex = 0
// Actual output: u.lastIndex = 1
```

Workaround: None.

### Unexpected Output of '-' in []

<!-- @[test_beforeRegexHyphenInCharacterClass](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let str = 'a-b';
let reg = /[+-\s]/;
console.info('reg.exec(str) = ' + reg.exec(str));
// expected output: reg.exec(str) = -
// actual output: reg.exec(str) = null
```

Workaround: Use the escaped hyphen (-).

<!-- @[test_afterRegexHyphenInCharacterClass](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->  

``` TypeScript
let str = 'a-b';
let reg = /[+\-\s]/;
console.info('reg.exec(str) = ' + reg.exec(str));
```

### Unexpected Output of Named Capture Groups

<!-- @[test_namedCaptureGroupAccess](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let reg = new RegExp('(a)(?<b>b)');
let res = reg.exec('ab');
console.info('JSON.stringify(res?.groups) = ' + JSON.stringify(res?.groups));
// Expected output: JSON.stringify(res?.groups) = {'b':'b'}
// Actual output: JSON.stringify(res?.groups) = {'b':'a'}
```


Workaround: Calculate the position of the named capture group to retrieve its matched content.

<!-- @[test_getNamedGroupMatchByIndexFallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let reg = new RegExp('(a)(?<b>b)');
let res = reg.exec('ab') as Array<string>;
console.info('JSON.stringify(res?.groups) = {\'b\':' + JSON.stringify(res[2]) + '}');
```

### Unexpected Output with '|' Preceded by Empty Match

When regular expression matching is used, if the character before '|' is empty, the matching after '|' fails.

<!-- @[test_beforeRegexAlternationOperator](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let reg = /a(?:|x)$/;
let res = reg.exec('ax');
console.info('JSON.stringify(res) = ' + JSON.stringify(res));
// Expected output: JSON.stringify(res) = ['ax']
// Actual output: JSON.stringify(res) = null
```


Workaround: Replace reg1 with reg2 or reg3.

<!-- @[test_afterRegexAlternationOperator](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let reg1 = /a(?:|x)$/;
let reg2 = /a(?:x)?$/;
let reg3 = /a(?:x){0,1}$/;
```

### Inconsistent with expected when the `TypedArray.prototype.map()` interface triggers inline cache optimization and converts a numeric value number to a floating-point number in the callback

<!-- @[test_int32ArrayMapIssue](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Additional.ets) -->   

``` TypeScript
for(let i = 0; i < 1000; i++) {} // Trigger inline cache optimization.

let arr = new Int32Array([1, 2, 3, 4, 5]);
let result = arr.map(val => {
  let res = (Math.pow(val, 1)) * 100;
  return res;
})

console.info('result[0]:', result[0]);
// Expected output: result[0]:100
// Actual output: result[0]:104
```

Workaround: Use the Array.from() interface to first convert the TypedArray to an ordinary Array, and then handle the number.

<!-- @[test_int32ArrayMapWorkaround](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Additional.ets) -->  

``` TypeScript
let arr = new Int32Array([1, 2, 3, 4, 5]);

let normalArr = Array.from(arr);
let result = normalArr.map(val => {
  let res = (Math.pow(val, 1)) * 100;
  return res;
});

console.info('result[0]:', result[0]);
// Output: result[0]:100
```

### Number.parseFloat() Interface Parsing Denormalized Numbers of the Floating-Point Number Type Inconsistent with Expected

The parseFloat() interface does not support parsing denormalized numbers. When the input string represents a denormalized number of the floating-point number type, it always outputs 0.

<!-- @[test_parseFloatTinyNumber](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Additional.ets) -->  

``` TypeScript
let result = parseFloat('5e-324');
console.info('testcase: ', result);
// Expected output: testcase: 5e-324
// Actual output: testcase: 0
```

Workaround: not available. Developers should avoid using the parseFloat() interface for parsing denormalized numbers.

### Set constructor parse of a multidimensional array input parameter inconsistent with expected

<!-- @[test_setArrayFrom](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Additional.ets) -->  

``` TypeScript
const arr1: number[] = [1, 2];
const arr2: number[] = [3, 4];
const set = new Set<number[]>([arr1, arr2]);
let result = JSON.stringify(Array.from(set));
console.info('res: ', result);
// Expected output: res: [[1,2],[3,4]]
// Actual output: res: [2,4]
```

Workaround: not available. Developers should avoid constructing a Set object when the input parameter is a multidimensional array.

### Object.entries() result not as expected when handling Uint8Array and Uint16Array arrays

<!-- @[test_rangeError](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->  

``` JavaScript
// TestArray.js
const typedArr = new Uint8Array([10, 20, 30]);
try {
  const result = Object.entries(typedArr);
  console.info('no error throw');
} catch(e) {
  console.error(e);
}
// Expected output: no error throw
// Actual output: RangeError: object entries is not supported IsJSUint8Array or IsJSUint16Array
```

<!-- @[testTwo_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArrayExt.js) -->  

``` JavaScript
// TestArrayExt.js
const typedArr = new Uint16Array([10, 20, 30]);
try {
   const result = Object.entries(typedArr);
   console.info('no error throw');
} catch (e) {
   console.error(e);
}
// Expected output: no error throw
// Actual output: RangeError: object entries is not supported IsJSUint8Array or IsJSUint16Array
```

Workaround: Use the Array.from() interface to first convert the TypedArray to an ordinary array, and then use the Object.entries() interface.

<!-- @[test_nothrow](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->   

``` JavaScript
// TestArray.js
const typedArr = new Uint8Array([10, 20, 30]);
try {
  const normalArr1 = Array.from(typedArr);
  const result = Object.entries(normalArr1);
  console.info('no error throw');
} catch(e) {
  console.error(e);
}
// Output: no error throw
```

### The `replace()` Interface for a String Returns a Result Inconsistent with Expected When the First Parameter Is an Empty String

When using the string `replace()` interface, if the first parameter is an empty string, the original string is returned directly.

<!-- @[test_beforeStringReplaceWithEmptySearchValue](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->    

``` TypeScript
let str = 'dddd';
let res = str.replace('', 'abc');
console.info('res = ' + res);
// Expected output: res = abcdddd
// Actual output: res = dddd
```

Workaround: Use the regular expression `/^/` to indicate the start of the string as the first parameter.

<!-- @[test_afterStringReplaceWithEmptySearchValue](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->  

``` TypeScript
let str = 'dddd';
let res = str.replace(/^/, 'abc');
```

## Exception Handling in Async Functions

**Scenario**

In ArkTS, uncaught exceptions within the **Async** function do not terminate the process. This occurs because the function returns a rejected Promise that remains unhandled, converting the internal exception into an **unhandledRejection** that is not actually thrown.

**How to Capture Exceptions**

1. Use [errorManager.on()](../reference/apis-ability-kit/js-apis-app-ability-errorManager.md#errormanageronunhandledrejection12) to catch the unhandledRejection event produced by an Async function, and then handle the exception through the callback function registered with errorManager.on().

   <!-- @[test_safeAsyncCall](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   
   
   ``` TypeScript
   import { errorManager } from '@kit.AbilityKit';
     // ...
     errorManager.on('unhandledRejection', (a:ESObject, b:Promise<ESObject>) => {
       console.info('Async test', a);
       // ...
     })
   ```

2. Within the **Async** function, add the **try-catch** logic to code blocks that may throw exceptions to directly catch potential errors.

> **NOTE**
> 
> The **try-catch** logic must be implemented within the **Async** function. Exceptions arising internally cannot be caught from outside; they can only be listened for via **errorManager.on()**.


**How to Check Exceptions**

To check whether an exception occurs inside the **Async** function, run the following hilog command in DevEco Studio to enable debug-level log printing:

```shell
   hilog -b D
```

Click the lower **HiLog** tab and enter the filter criteria **Throw error:** to view the exception information.

![alt text](figures/arkts-runtime-faq.png)

## Array.flatMap() Issues

When the **Array.flatMap()** API is used to process an array that contains proxies, the nested proxy array is not flattened correctly, resulting in unexpected return values.

### ArkTS Scenario

<!-- @[test_arrayFlatMapCompliance](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
let arr1 = [0, 1];
let arr2 = [2, 3];
const emptyHandler = {} as ProxyHandler<number[]>;
let proxy1 = new Proxy(arr1, emptyHandler);
let proxy2 = new Proxy(arr2, emptyHandler);
let arr3 = [proxy1, proxy2];
let res = arr3.flatMap(x => x);

console.info('res length:', res.length.toString());
// Expected output: res length: 4
// Actual output: res length: 2
console.info('res[0] is: ', res[0].toString());
// Expected output: res[0] is: 0
// Actual output: res[0] is: 0,1
```

### ArkUI Scenario

The ArkUI state management framework adds a proxy layer to an Array decorated with state variable decorators (such as @State, @Trace, and @Local) to observe the changes produced by API calls. If a state decorator is combined with an Array and the Array.flatMap() interface is called, the following issue occurs.

Take state management V2 as an example:

<!-- @[test_componentV2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Local.ets) -->   

``` TypeScript
@Entry
@ComponentV2
struct Index {
  @Local p: number[] = [0, 1];
  @Local q: number[] = [2, 3];
  c: number[][] = [this.p, this.q];
  d: number[] = [];

  aboutToAppear(): void {
    this.d = this.c.flatMap(it => it);
  }

  build() {
    Column() {
      Text(`${this.d[0]}`); // expected display: 0; actual display: 0,1
    }
  }
}
```

### Array.flatMap() interface workaround

Avoid using the **Array.flatMap()** API. Instead, call **Array.map()** and then call the **Array.flat()** API with the depth of 1. The preceding ArkTS scenario is used as an example:

<!-- @[test_afterArrayFlatMapCompliance](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/Scene.ets) -->   

``` TypeScript
// Before workaround
let res = arr3.flatMap(x => x);
// ...
// After workaround
let res = arr3.map(x => x).flat();
```

### Inconsistency Between the Key Type in the Proxy Handler Object and the ECMAScript Specification Definition

In the handler function of a Proxy object, for numeric type keys, the current ArkTS implementation keeps the numeric type unchanged, but according to the ECMAScript specification, it should be converted to the string type.

<!-- @[testThree_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->

``` JavaScript
// TestArray.js
{
  let handler = {
    get(target, key) {
      console.info('get', key, typeof key);
      return Reflect.get(target, key);
    },
    set(target, key, value) {
      console.info('set', key, typeof key);
      return Reflect.set(target, key, value);
    },
    deleteProperty(target, key) {
      console.info('delete', key, typeof key);
      return Reflect.deleteProperty(target, key);
    },
    has(target, key) {
      console.info('has', key, typeof key);
      return Reflect.has(target, key);
    }
  }
  let obj = {};
  let px = new Proxy(obj, handler);
  px[1];
  // Actual output: get 1 number
  px[2] = 2;
  // Actual output: set 2 number
  3 in px;
  // Actual output: has 3 number
  delete px[2];
  // Actual output: delete 2 number
}
```
Workaround: If the service logic depends on that the key must be of the string type, explicitly convert the key of the numeric type in the **handler** function. Example:

<!-- @[testThree_two](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->

``` JavaScript
// TestArray.js
{
  let handler = {
    get(target, key) {
      if (typeof key === 'number') {
        key = String(key);
      }
      console.info('get', key, typeof key);
      return Reflect.get(target, key);
    },
    set(target, key, value) {
      if (typeof key === 'number') {
        key = String(key);
      }
      console.info('set', key, typeof key);
      return Reflect.set(target, key, value);
    },
    deleteProperty(target, key) {
      if (typeof key === 'number') {
        key = String(key);
      }
      console.info('delete', key, typeof key);
      return Reflect.deleteProperty(target, key);
    },
    has(target, key) {
      if (typeof key === 'number') {
        key = String(key);
      }
      console.info('has', key, typeof key);
      return Reflect.has(target, key);
    }
  }
  let obj = {};
  let px = new Proxy(obj, handler);
  px[1];
  // Actual output: get 1 string
  px[2] = 2;
  // Actual output: set 2 string
  3 in px;
  // Actual output: has 3 string
  delete px[2];
  // Actual output: delete 2 string
}
```

> **NOTE**
>
> Some syntaxes in the preceding demo, such as **3 in px**, **delete px[2]**, and **Reflect.deleteProperty**, are unavailable in .ets files.

### Inconsistency Between the Array Index Key Type in the replacer Function of JSON.stringify() and the ECMAScript Specification

In the replacer function of JSON.stringify(), for the key type of array indexes, the current ArkTS implementation keeps the numeric type unchanged, but according to the ECMAScript specification, it should be converted to the string type.

<!-- @[testOne_one](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->  

``` JavaScript
// TestArray.js
{
  let arr = [10, 20, 30, 40];
  function replacer(key, value) {
    if (key === '2') {
        return value * 2;
    }
    return value;
  }
  console.info(JSON.stringify(arr, replacer));
  // Actual output: [10,20,30,40]
}
```

Workaround: If the service logic depends on that the key must be of the string type, explicitly convert the key of the numeric type in the **replacer** function. Example:

<!-- @[testOne_two](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSRuntime/ArktsRuntimeFag/entry/src/main/ets/pages/TestArray.js) -->  

``` JavaScript
// TestArray.js
{
  let arr = [10, 20, 30, 40];
  function replacer(key, value) {
    if (typeof key === 'number') {
      key = String(key);
    }
    if (key === '2') {
        return value * 2;
    }
    return value;
  }
  console.info(JSON.stringify(arr, replacer));
  // Actual output: [10,20,60,40]
}
```