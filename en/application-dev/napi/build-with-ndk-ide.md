# Building an NDK Project with the DevEco Studio Template
<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @da_wei_li11-->
<!--Designer: @liyiming13-->
<!--Tester: @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->
<!-- md-trans-meta sourceCommit=4ced5c01bc25a732e296d8200e0b2d1254e2bd0c translatedAt=2026-12-10T08:11:05.898Z nl=1 -->


The NDK uses CMake and Ninja to build C/C++ code of applications. The figure below shows the build process.


![Snipaste_2023-11-03_14-41-18](figures/Snipaste_2023-11-03_14-41-18.png)


The core build process is as follows:


1. The build settings in the CMake configuration script and **externalNativeOptions** in **build-profile.json5** are compared with the settings in the native cache to generate CMake commands, and execute them.

2. Run Ninja, perform compilation and linking based on the Makefile, and synchronize the generated .so file and the .so file on which the runtime depends to the output directory to complete the build process.


You can use the application template provided by DevEco Studio to quickly generate a CMake build script and set related compilation and build parameters in **build-profile.json5**.


## CMakeLists.txt

The NDK project created using the DevEco Studio template contains the automatically generated **CMakeLists.txt** script, as shown in the following:

```txt
# the minimum version of CMake.
cmake_minimum_required(VERSION 3.4.1)
project(MyApplication) 

# Define a variable for the current module's cpp directory.
set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

# Add cpp and cpp/include to the directories CMake searches for header files.
include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

# Declare the shared library libentry.so, built from hello.cpp.
add_library(entry SHARED hello.cpp)

# Declare the system library libace_napi.z.so as a link dependency of entry.
# The NDK system library is already on the linker search path, so specify only its name.
target_link_libraries(entry PUBLIC libace_napi.z.so)
```

The default **CMakeLists.txt** specifies the source files, headers, and system libraries required for compilation. You can add custom compiler options, function declarations, and basic control logic as needed for your project.


## externalNativeOptions

The **externalNativeOptions** parameter in the module-level **build-profile.json5** file is the entry for configuring C/C++ file compilation of the NDK project. You can use **path** to specify the path to the CMake script, **arguments** to set CMake parameters, **cppFlags** to set C++ compiler parameters, and **abiFilters** to set the compilation architecture.
```json
{
  "apiType": "stageMode",
  "buildOption": {
    "arkOptions": {
    },
    "externalNativeOptions": {
      "path": "./src/main/cpp/CMakeLists.txt",
      "arguments": "",
      "cppFlags": "",
      "abiFilters": [
         "arm64-v8a",
         "x86_64"
      ]
    }
  }
}
```

The following table describes the **externalNativeOptions** parameter.

| Configuration Item| Type| Description| 
| -------- | -------- | -------- |
| path | string | Path to the CMake build script, that is, the **CMakeLists.txt** file.| 
| abiFilters | array | Local ABI. Available options are as follows:<!--Del--><br>- armeabi-v7a<!--DelEnd--><br>- arm64-v8a<br>- x86_64<br>If this parameter is not set, the **arm64-v8a** option is used.| 
| arguments | string | CMake compilation parameters.| 
| cppFlags | string | C++ compiler parameters.| 

For details about the parameters in the **build-profile.json5** file, see <!--RP1-->[build-profile.json5](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-hvigor-build-profile-V5)<!--RP1End-->.
