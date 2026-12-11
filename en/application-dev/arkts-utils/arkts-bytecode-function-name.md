---
kits: ["ArkTS Kit"]
description: "Describes the naming rules for function names in the Ark bytecode file, including the fixed naming of the entry function func_main_0 and the prefix structure of non-entry functions composed of a scope label, scope name, and duplicate sequence number, to help developers parse function symbols."
keywords: [Ark bytecode, function naming rule, func_main_0, scope label, duplicate sequence number, name_off, "name mangling"]
doctype: guide
status: active
---

# Naming Conventions for Ark Bytecode Functions

<!--Kit: ArkTS-->
<!--Subsystem: ArkCompiler-->
<!--Owner: @jokerxd-liu-->
<!--Designer: @huyunhui1; @oatuwwutao; @zmw1-->
<!--Tester: @kirl75; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=f2cb5494a82278dc546d60569b7e6ff61b7065a7 translatedAt=2026-12-09T08:30:12.508Z pushedAt=2026-12-11T03:13:33.603Z nl=1 -->

## Overview
This document introduces the naming rule for the string pointed to by the `name_off` field of [Method](arkts-bytecode-file-format.md#method) in the Ark bytecode file. This naming rule takes effect from Ark bytecode file version `12.0.4.0`.
## Entry Function
Function executed during module loading. The function name is fixed at **func_main_0**.
## Non-Entry Function
The naming structure for other functions in the bytecode file is as follows:
```ts
##prefix#original_function_name
```
The following sections describe the [Prefix](#prefix) and the [Original Function Name](#original-function-name) in detail.
### Prefix
The prefix is composed of one or more scope levels and the scope label of the function itself, concatenated in sequence. Each scope level contains three parts: a scope label, a scope name, and a duplicate sequence number (optional). The structure is as follows:

```text
scope label 1  scope name 1  [duplicate sequence number]  ...  scope label n  scope name n  [duplicate sequence number]  function scope label
```

Where:
- The parts are concatenated directly without separators.
- `[]` indicates that the content inside can be empty. The duplicate sequence number is required only when duplicate scope names appear; otherwise, it is omitted.
- The final "function scope label" is the label corresponding to this function, and does not contain a scope name or duplicate sequence number.
 
**Scope Tag**
 
Scope tags indicate the type of scope. The table below lists the scopes and their corresponding tags. Other scopes are not included in function names.
| Scope| Scope Tag| Description|
| --- | --- | --- |
| class | `~` | Scope defined by the **class** keywords.|
| Instance function| `>` | Scope defined by the instance member functions in a class.|
| Static function| `<` | Scope defined by the static functions in a class.|
| Constructor function| `=` | Scope defined by the constructors in a class.|
| Ordinary function| `*` | Scope defined by all functions except the preceding types.|
| namespace/module | `&` | Scope defined by the **namespace** or **module** keywords.|
| enum | `%` | Scope defined by the **enum** keywords.|
 
**Scope Name**
 
The name used when a scope is defined in source code. It is an empty string for anonymous scopes. To reduce the bytecode size, the Ark compiler optimizes long scope names, in which case the scope name is represented in the form of `@hexadecimal number`. This digit represents the index of the scope name string in a string array: in the Ark bytecode file, the [Class](arkts-bytecode-file-format.md#class) corresponding to the source code has a [field](arkts-bytecode-file-format.md#field) named `scopeNames`. The value of this field is an offset pointing to a [LiteralArray](arkts-bytecode-file-format.md#literalarray), which stores a string array. The hexadecimal number represents the index of the scope name in this array. The original function name is not subject to index conversion.

Example:
<!-- @[scope_name](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/test1.ts) -->    

``` TypeScript
// test1.ts
function longFuncName() { // The function name of longFuncName is "#*#longFuncName", where "longFuncName" is the original function name and will not be converted to an index.
  function A() { } // The function name of A is "#*@0*#A", where "@0" indicates the string whose index is 0 in the corresponding LiteralArray. In this case, the string is "longFuncName", which means that the original name of this function is "#*longFuncName*#A".
  function B() { } // The function name of B is "#*@0*#B".
}
```
**Renaming Index**
 
If the source code contains entities with the same name in the same scope, a renaming index is appended to the duplicate names. The renaming index is represented as ^ followed by a hexadecimal number. For the first occurrence, no index is added (the renaming index is empty), and subsequent occurrences start from 1.

Example:
<!-- @[renaming_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
namespace A {
  function bar() { } // The function name of bar is "#&A*#bar".
}

namespace A {
  function foo() { } // The function name of foo is "#&A^1*#foo", where "^1" indicates the renaming index.
}
```
### Original Function Name
The original function name represents the name of the function in the source code. For anonymous functions, it is an empty string. Similarly, if there are duplicate function names in the same scope, a renaming index is appended to the duplicate names, including anonymous functions.

<!-- @[original_function_name](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
function foo() {}; // The original function name is "foo".
() => { }; // The original function name is "".
() => { }; // The original function name is "^1".
```

 
**Special Cases**
 
1. If an anonymous function is assigned to a variable, the variable name is the function name. For example:
   <!-- @[special_function_variable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/Index.ets) --> 
   
   ``` TypeScript
   let a = () => {} // The original function name is "a".
   ```

2. If an anonymous function is defined in an object literal and assigned to a literal property, the following cases are possible:
* If the property name does not contain a slash (`\`) or a period (`.`), the original function name is the property name.
   <!-- @[special_without_slash_period](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/test2.ts) -->  
   
   ``` TypeScript
   // test2.ts
   let B = {
     b : () => {} // The original function name is "b".
   }
   ```

* If the attribute name contains `\` or `.`, its original function name is named as an anonymous function to prevent ambiguity.
   <!-- @[special_with_slash_period](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/test3.ts) -->  

   ``` TypeScript
   // test3.ts
   let a = {
     "a.b#c^2": () => {}, // The original function name is "".
     "x\\y#": () => {} // The original function name is "^1".
   }
   ```

**You should avoid using characters other than letters, digits, and underscores (_) in function names to avoid ambiguity.**
## Examples
<!-- @[avoid_use](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkTS/ArkTSCompilationToolchain/ArkBytecode/FundamentalsAndNamingConventions/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
namespace A { // The function name of the namespace in bytecode is "#&#A".
  class B { // The function name of the constructor in bytecode is "#&A~B=#B".
    m() { // The function name of the function m in bytecode is "#&A~B>#m".
      return () => {} // The function name of the anonymous function in bytecode is "#&A~B>m*#".
    }
    static s() {} // The function name of the static function s in bytecode is "#&A~B<#s".
  }
  enum E { // The function name of enum in bytecode is "#&A%#E".

  }
}
```