# 开发适用USB协议的设备驱动
<!--Kit: Driver Development Kit-->
<!--Subsystem: Driver-->
<!--Owner: @zgene94-->
<!--Designer: @w00373942-->
<!--Tester: @dong-dongzhen-->
<!--Adviser: @hu-zhiqiang1-->

## 简介

USB DDK（USB Driver Development Kit）是为开发者提供的USB驱动程序开发套件，支持开发者基于用户态，在应用层开发USB设备驱动。提供了一系列主机侧访问设备的接口，包括主机侧打开和关闭接口、管道同步读写通信、控制传输、中断传输等。

凡是采用USB总线，通过USB协议传输数据的设备都可以使用USB DDK开发设备驱动。特别是内核标准驱动不支持的扩展外设，可以通过USB DDK开发的扩展外设驱动应用实现其独特的设备能力。

### 基本概念

在进行USB DDK开发前，开发者应了解以下基本概念：

- **USB**

  USB（Universal Serial Bus，通用串行总线）是一种广泛使用的接口技术，用于连接计算机与各种外部设备，如键盘、鼠标、打印机、存储设备、智能手机等。USB 的设计目标是提供一种标准化、高效且易于使用的连接方式，以替代传统的串行和并行接口。

- **DDK**

  DDK（Driver Development Kit）是OpenHarmony基于扩展外设框架，为开发者提供的驱动应用开发的工具包，可针对非标USB设备，开发对应的驱动。

### 实现原理

非标外设应用通过扩展外设管理服务获取USB设备的ID，通过RPC将ID和要操作的动作下发给USB驱动应用。USB驱动应用通过调用USB DDK接口，可获取设备描述符与配置描述符，以及发送控制传输和中断传输等请求，DDK接口通过HDI（Hardware Device Interface，硬件设备接口）服务将指令下发至内核驱动，内核驱动使用指令与设备通信。

**图1** USB DDK调用原理

![USB_DDK原理图](figures/ddk-schematic-diagram.png)

## 约束与限制

- USB DDK开放API支持USB接口非标外设扩展驱动开发场景。

- USB DDK开放API仅允许在DriverExtensionAbility生命周期内使用。

- 使用USB DDK开放API需要在module.json5中声明匹配的ACL权限，例如ohos.permission.ACCESS_DDK_USB。

## 环境搭建

请参考[环境准备](environmental-preparation.md)完成开发前的准备工作。

## 开发指导

### 接口说明

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_Usb_Init(void)](#oh_usb_init) | 初始化USB DDK。必须在调用其他所有USB DDK方法之前调用此方法。请在使用完USB DDK后调用[OH_Usb_Release](#oh_usb_release)或[OH_Usb_ReleaseResource](#oh_usb_releaseresource)释放资源。 |
| [void OH_Usb_Release(void)](#oh_usb_release) | 释放USB DDK。在不再使用USB DDK功能时调用此接口释放资源，需在调用[OH_Usb_Init](#oh_usb_init)完成初始化后使用。 |
| [int32_t OH_Usb_ReleaseResource(void)](#oh_usb_releaseresource) | 释放USB DDK。在不再使用USB DDK功能时调用此接口释放资源，需在调用[OH_Usb_Init](#oh_usb_init)完成初始化后使用。该接口返回一个整数值，可用于判断执行结果。 |
| [int32_t OH_Usb_GetDeviceDescriptor(uint64_t deviceId, struct UsbDeviceDescriptor *desc)](#oh_usb_getdevicedescriptor) | 获取设备描述符，请确保传入的指针参数是有效的。 |
| [int32_t OH_Usb_GetConfigDescriptor(uint64_t deviceId, uint8_t configIndex, struct UsbDdkConfigDescriptor ** const config)](#oh_usb_getconfigdescriptor) | 获取配置描述符。请在描述符使用完后调用[OH_Usb_FreeConfigDescriptor](#oh_usb_freeconfigdescriptor)释放描述符，否则会造成内存泄漏。 |
| [void OH_Usb_FreeConfigDescriptor(struct UsbDdkConfigDescriptor * const config)](#oh_usb_freeconfigdescriptor) | 释放配置描述符。使用完配置描述符后必须调用此接口释放，否则会造成内存泄漏。 |
| [int32_t OH_Usb_ClaimInterface(uint64_t deviceId, uint8_t interfaceIndex, uint64_t *interfaceHandle)](#oh_usb_claiminterface) | 声明USB接口，申请USB接口的独占使用权。声明接口后，接口使用完毕时必须调用[OH_Usb_ReleaseInterface](#oh_usb_releaseinterface)释放接口。 |
| [int32_t OH_Usb_ReleaseInterface(uint64_t interfaceHandle)](#oh_usb_releaseinterface) | 释放USB接口的独占使用权。需先调用[OH_Usb_ClaimInterface](#oh_usb_claiminterface)获取interfaceHandle，接口使用完毕时调用此方法释放。 |
| [int32_t OH_Usb_SelectInterfaceSetting(uint64_t interfaceHandle, uint8_t settingIndex)](#oh_usb_selectinterfacesetting) | 激活USB接口的备用设置，在需要改变接口工作模式时调用。 |
| [int32_t OH_Usb_GetCurrentInterfaceSetting(uint64_t interfaceHandle, uint8_t *settingIndex)](#oh_usb_getcurrentinterfacesetting) | 获取USB接口当前激活的备用设置。 |
| [int32_t OH_Usb_SendControlReadRequest(uint64_t interfaceHandle, const struct UsbControlRequestSetup *setup, uint32_t timeout, uint8_t *data, uint32_t *dataLen)](#oh_usb_sendcontrolreadrequest) | 发送控制读请求，该接口为同步接口。 |
| [int32_t OH_Usb_SendControlWriteRequest(uint64_t interfaceHandle, const struct UsbControlRequestSetup *setup, uint32_t timeout, const uint8_t *data, uint32_t dataLen)](#oh_usb_sendcontrolwriterequest) | 发送控制写请求，该接口为同步接口。 |
| [int32_t OH_Usb_SendPipeRequest(const struct UsbRequestPipe *pipe, UsbDeviceMemMap *devMmap)](#oh_usb_sendpiperequest) | 发送管道请求，该接口为同步接口。中断传输和批量传输都使用该接口发送请求。 |
| [int32_t OH_Usb_SendPipeRequestWithAshmem(const struct UsbRequestPipe *pipe, DDK_Ashmem *ashmem)](#oh_usb_sendpiperequestwithashmem) | 基于共享内存发送管道请求，该接口为同步接口。中断传输和批量传输都使用该接口发送请求。 |
| [int32_t OH_Usb_CreateDeviceMemMap(uint64_t deviceId, size_t size, UsbDeviceMemMap **devMmap)](#oh_usb_createdevicememmap) | 创建缓冲区。请在缓冲区使用完后，调用[OH_Usb_DestroyDeviceMemMap](#oh_usb_destroydevicememmap)销毁缓冲区，否则会造成资源泄漏。 |
| [void OH_Usb_DestroyDeviceMemMap(UsbDeviceMemMap *devMmap)](#oh_usb_destroydevicememmap) | 销毁缓冲区。使用完缓冲区后必须调用此接口销毁，否则会造成资源泄漏。 |
| [int32_t OH_Usb_GetDevices(struct Usb_DeviceArray *devices)](#oh_usb_getdevices) | 获取USB设备ID列表。请保证传入的指针参数是有效的，申请的设备ID数组的大小建议不超过128，以避免过度占用内存。在使用完结构体之后，需释放成员内存，否则会造成资源泄漏。获取到的USB设备ID，已通过驱动配置信息中的vid进行筛选过滤。 |
| [int32_t OH_Usb_ControlTransfer(uint64_t deviceID, const struct UsbControlRequestSetup *setupPacket, uint8_t *data, uint32_t timeout)](#oh_usb_controltransfer) | 执行USB控制传输，该接口为同步接口。 |
| [int32_t OH_Usb_GetNonRootHubs(struct Usb_NonRootHubArray *nonRootHub)](#oh_usb_getnonroothubs) | 查询并返回非根集线器列表。请保证传入的指针参数是有效的，申请的非根集线器ID数组的大小建议不超过128，以避免过度占用内存。在使用完结构体之后，需释放成员内存，否则会造成资源泄漏。 |
| [UsbDdkErrCode OH_Usb_CreateDeviceMemBuffer(uint64_t deviceId, uint32_t size, uint8_t **buffer)](#oh_usb_createdevicemembuffer) | 创建设备内存缓冲区。为避免资源泄漏，请在缓冲区使用完成后调用[OH_Usb_DestroyDeviceMemBuffer](#oh_usb_destroydevicemembuffer)销毁缓冲区。 |
| [UsbDdkErrCode OH_Usb_DestroyDeviceMemBuffer(uint8_t **buffer)](#oh_usb_destroydevicemembuffer) | 销毁通过[OH_Usb_CreateDeviceMemBuffer](#oh_usb_createdevicemembuffer)创建的设备内存缓冲区。为防止资源泄漏，请在缓冲区使用完毕后及时销毁。 |
| [UsbDdkErrCode OH_Usb_WritePipe(const struct UsbRequestPipe *pipe, uint8_t *buffer, uint32_t bufferSize, uint32_t offset, uint32_t writeLength, uint32_t *transferredLength)](#oh_usb_writepipe) | 发送管道写请求。该接口为同步接口，适用于中断传输和批量传输。 |
| [UsbDdkErrCode OH_Usb_ReadPipe(const struct UsbRequestPipe *pipe, uint8_t *buffer, uint32_t bufferSize, uint32_t offset, uint32_t readLength, uint32_t *transferredLength)](#oh_usb_readpipe) | 发送管道读请求。该接口为同步接口，适用于中断传输和批量传输。 |

**版本变更说明：**

- 自API 18起新增OH_Usb_ReleaseResource，与OH_Usb_Release作用相同，均用于释放USB DDK，可任选其一调用。区别在于OH_Usb_ReleaseResource有整型返回值，可用于判断执行结果。
- 自API 26.1.0起新增设备内存缓冲区相关接口（OH_Usb_CreateDeviceMemBuffer、OH_Usb_DestroyDeviceMemBuffer、OH_Usb_WritePipe、OH_Usb_ReadPipe）。与OH_Usb_CreateDeviceMemMap配合OH_Usb_SendPipeRequest的传输方式相比，该组接口直接使用缓冲区指针，并通过bufferSize、offset、writeLength/readLength等参数指定传输位置和长度，无需通过结构体字段设置。

详细的接口说明请参考[UsbDdk](../../reference/apis-driverdevelopment-kit/capi-usbddk.md)。

### 开发步骤

以下步骤描述了如何使用 **USB DDK**开发USB驱动：

| 阶段 | 涉及步骤 | 说明 |
| -------- | -------- | -------- |
| 初始化 | 步骤1 - 3 | 初始化USB DDK，获取设备/配置描述符，声明接口，激活备用设置（可选）。 |
| 数据传输 | 步骤4 - 8 | 控制读写请求（可选），创建内存映射缓冲区或设备内存缓冲区，进行管道读写。 |
| 资源释放 | 步骤9、10 | 销毁缓冲区，释放接口及USB DDK。 |
| 设备查询 | 步骤11 | 获取匹配vid的USB设备ID列表（独立步骤，可选）。 |

**添加动态链接库**

CMakeLists.txt中添加以下lib。
```txt
libusb_ndk.z.so
```

**头文件**
```c++
#include <usb/usb_ddk_api.h>
#include <usb/usb_ddk_types.h>
```

1. 获取设备描述符。

   使用 **usb_ddk_api.h** 的 **OH_Usb_Init** 接口初始化USB DDK，并使用 **OH_Usb_GetDeviceDescriptor**获取到设备描述符。

   <!-- @[driver_usb_step1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) --> 
   
   ``` C++
   // 初始化USB DDK
   int32_t ret = OH_Usb_Init();
   OH_LOG_INFO(LOG_APP, "OH_Usb_Init ret=:%{public}d\n", ret);
   // ...
   struct UsbDeviceDescriptor devDesc;
   // 获取设备描述符
   ret = OH_Usb_GetDeviceDescriptor(g_devHandle, &devDesc);
   ```

2. 获取配置描述符及声明接口。
    
   使用 **usb_ddk_api.h** 的 **OH_Usb_GetConfigDescriptor** 接口获取配置描述符 **config**，并使用 **OH_Usb_ClaimInterface** 声明“认领”接口。

   <!-- @[driver_usb_step2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
   
   ``` C++
   struct UsbDdkConfigDescriptor *config = nullptr;
   // 获取配置描述符
   auto ret = OH_Usb_GetConfigDescriptor(g_devHandle, 1, &config);
   OH_LOG_INFO(LOG_APP, "OH_Usb_GetConfigDescriptor ret = %{public}d", ret);
   if (ret != 0) {
       OH_LOG_ERROR(LOG_APP, "get config desc failed:%{public}d", ret);
       return false;
   }
   // 从配置描述符中找到手写板相关的接口和端点
   auto [res, interface, endpoint, maxPktSize] = GetInterfaceAndEndpoint(config);
   OH_LOG_INFO(LOG_APP, "OH_Usb_GetConfigDescriptor ret = %{public}d", res);
   if (!res) {
       OH_LOG_ERROR(LOG_APP, "GetInterfaceAndEndpoint failed");
       return false;
   }
   // 释放配置描述符，防止内存泄漏
   OH_Usb_FreeConfigDescriptor(config);
   g_dataEp = endpoint;
   g_maxPktSize = maxPktSize;
   g_interface = interface;
   // 占用接口，同时也会卸载内核键盘驱动
   ret = OH_Usb_ClaimInterface(g_devHandle, g_interface, &g_interfaceHandle);
   ```

3. 获取当前激活接口的备用设置及激活备用设置（可选）。

   使用 **usb_ddk_api.h** 的 **OH_Usb_GetCurrentInterfaceSetting** 获取备用设置，并使用 **OH_Usb_SelectInterfaceSetting** 激活备用设置。

   <!-- @[driver_usb_step3](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
   
   ``` C++
   uint8_t settingIndex = 0;
   // 接口获取备用设置
   int32_t ret = OH_Usb_GetCurrentInterfaceSetting(g_interfaceHandle, &settingIndex);
   if (ret != USB_DDK_SUCCESS) {
       OH_LOG_ERROR(LOG_APP, "OH_Usb_GetCurrentInterfaceSetting failed, ret=%{public}d", ret);
   }
   
   // 激活备用设置
   ret = OH_Usb_SelectInterfaceSetting(g_interfaceHandle, settingIndex);
   if (ret != USB_DDK_SUCCESS) {
       OH_LOG_ERROR(LOG_APP, "OH_Usb_SelectInterfaceSetting failed, ret=%{public}d", ret);
   }
   ```

4. 发送控制读请求、发送控制写请求（可选）。

    使用 **usb_ddk_api.h** 的**OH_Usb_SendControlReadRequest**发送控制读请求，或者使用**OH_Usb_SendControlWriteRequest**发送控制写请求。

    <!-- @[driver_usb_step4_2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    uint8_t strDesc[100] = {0};
    // 获取产品字符串描述符
    uint32_t len = 100;
    struct UsbControlRequestSetup strDescSetup;
    strDescSetup.bmRequestType = 0x80;
    strDescSetup.bRequest = 0x06;
    strDescSetup.wValue = (0x03 << BIT_EIGHT) | (iProduct); // desc Index
    strDescSetup.wIndex = 0x409;                    // language Id
    strDescSetup.wLength = len;
    auto ret = OH_Usb_SendControlReadRequest(g_interfaceHandle, &strDescSetup, UINT32_MAX, strDesc, &len);
    ```


    <!-- @[driver_usb_step4_1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 设置feature
    uint32_t timeout = 5000;
    struct UsbControlRequestSetup strDescSetup;
    strDescSetup.bmRequestType = 0x21;
    strDescSetup.bRequest = 0x09;
    strDescSetup.wValue = ((0x03 << BIT_EIGHT) | 0x02); // desc Index
    strDescSetup.wIndex = 0x0;
    strDescSetup.wLength = 0x02;
    uint8_t data[128] = {0x02, 0x02};
    uint32_t dataLen = 2;
    int32_t ret = OH_Usb_SendControlWriteRequest(g_interfaceHandle, &strDescSetup, timeout, data, dataLen);
    ```

5. 创建内存映射缓冲区及发送请求（可选）。

    使用 **usb_ddk_api.h** 的**OH_Usb_CreateDeviceMemMap**接口创建内存映射缓冲区**devMmap**，并使用**OH_Usb_SendPipeRequest**发送请求。

    <!-- @[driver_usb_step5_1](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 创建用于存放数据的缓冲区
    int32_t ret = OH_Usb_CreateDeviceMemMap(g_devHandle, bufferLen, &devMmap);
    ```


    <!-- @[driver_usb_step5_2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->   
    
    ``` C++
    struct UsbRequestPipe pipe;
    pipe.interfaceHandle = g_interfaceHandle;
    pipe.endpoint = g_dataEp;
    pipe.timeout = 4; // 中断传输超时时间，保持和手写板bInterval保持一致
    // 读取手写板数据
    // 通过USB中断传输方式，读取键值
    ret = OH_Usb_SendPipeRequest(&pipe, devMmap);
    ```

6. 创建设备内存缓冲区（可选）。

    除了使用**OH_Usb_SendPipeRequest**进行管道传输外，开发者还可以通过**OH_Usb_CreateDeviceMemBuffer**创建设备内存缓冲区，再使用**OH_Usb_WritePipe**和**OH_Usb_ReadPipe**进行管道数据传输。该方式在读写时通过offset参数指定数据在缓冲区中的起始位置，适用于需要高效批量数据传输的场景，例如手写板等设备。

    使用**usb_ddk_api.h**的**OH_Usb_CreateDeviceMemBuffer**接口创建设备内存缓冲区。该接口根据设备ID和指定大小分配一块缓冲区。后续调用**OH_Usb_WritePipe**和**OH_Usb_ReadPipe**时，可将该缓冲区作为数据传输的载体，并通过offset参数指定数据在缓冲区中的起始位置。

    <!-- @[driver_usb_step8](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 使用OH_Usb_CreateDeviceMemBuffer创建设备内存缓冲区
    UsbDdkErrCode ret = OH_Usb_CreateDeviceMemBuffer(g_devHandle, bufferSize, &g_devMemBuffer);
    ```

7. 向USB设备的OUT端点写入数据（可选）。

    使用**usb_ddk_api.h**的**OH_Usb_WritePipe**向设备的指定端点写入数据。该接口为同步接口，适用于中断传输和批量传输。调用时需通过**UsbRequestPipe**结构体指定接口句柄、端点地址和超时时间。buffer参数为通过**OH_Usb_CreateDeviceMemBuffer**创建的缓冲区，offset参数指定数据在缓冲区中的起始位置，writeLength参数指定待写入的数据长度。

    <!-- @[driver_usb_step9](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 使用OH_Usb_WritePipe向OUT端点写入数据
    struct UsbRequestPipe pipe;
    pipe.interfaceHandle = g_interfaceHandle;
    pipe.endpoint = g_dataEpOut;
    pipe.timeout = PIPE_TIMEOUT_MS;
    uint32_t transferredLength = 0;
    errCode = OH_Usb_WritePipe(&pipe, writeBuffer, bufferSize, 0, sizeof(writeData), &transferredLength);
    ```

8. 从USB设备读取数据（可选）。

    使用**usb_ddk_api.h**的**OH_Usb_ReadPipe**从设备的指定端点读取数据。该接口为同步接口，适用于中断传输和批量传输。与**OH_Usb_WritePipe**类似，需通过**UsbRequestPipe**结构体指定管道参数。buffer参数为设备内存缓冲区，offset参数指定数据写入缓冲区的起始位置，readLength参数指定期望读取的数据长度。读取完成后，通过transferredLength输出参数获取实际传输的数据长度。

    <!-- @[driver_usb_step10](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    struct UsbRequestPipe pipe;
    pipe.interfaceHandle = g_interfaceHandle;
    pipe.endpoint = g_dataEp;
    pipe.timeout = 4; // 中断传输超时时间，保持和手写板bInterval保持一致
    // 使用OH_Usb_ReadPipe读取手写板数据
    uint32_t transferredLength = 0;
    ret = OH_Usb_ReadPipe(&pipe, g_devMemBuffer, bufferSize, 0, bufferSize, &transferredLength);
    ```

9. 销毁设备内存缓冲区。

    在设备内存缓冲区使用完成后，使用**usb_ddk_api.h**的**OH_Usb_DestroyDeviceMemBuffer**接口及时销毁缓冲区，防止资源泄漏，并通过**OH_Usb_ReleaseInterface**释放已声明的接口，调用**OH_Usb_Release**释放USB DDK。

    <!-- @[driver_usb_step11](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 销毁设备内存缓冲区
    UsbDdkErrCode ret = OH_Usb_DestroyDeviceMemBuffer(&g_devMemBuffer);
    if (ret != USB_DDK_SUCCESS) {
        OH_LOG_ERROR(LOG_APP, "OH_Usb_DestroyDeviceMemBuffer failed, ret=%{public}d", ret);
    }
    // 释放接口
    int32_t releaseRet = OH_Usb_ReleaseInterface(g_interfaceHandle);
    if (releaseRet != 0) {
        OH_LOG_ERROR(LOG_APP, "ReleaseInterface failed %{public}d", releaseRet);
    }
    // 释放USB DDK
    OH_Usb_Release();
    ```

10. 释放资源。

    在所有请求处理完毕，程序退出前，使用**usb_ddk_api.h**的**OH_Usb_DestroyDeviceMemMap**接口销毁缓冲区。使用**OH_Usb_ReleaseInterface**释放接口。使用**OH_Usb_Release**释放USB DDK。

    <!-- @[driver_usb_step6](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    // 销毁缓冲区
    OH_Usb_DestroyDeviceMemMap(devMmap);
    // 释放接口
    int32_t ret = OH_Usb_ReleaseInterface(g_interfaceHandle);
    if (ret != 0) {
        OH_LOG_ERROR(LOG_APP, "ReleaseInterface failed %{public}d", ret);
    }
    // 释放USB DDK
    OH_Usb_Release();
    ```

11. 获取可识别的USB设备列表（独立步骤，可选）。

    驱动拉起后调用**OH_Usb_GetDevices**接口获取驱动配置信息中匹配vid（vid是设备厂商的vendor id，在驱动应用里面配置，表示驱动适配哪些设备，查询到的设备ID都需要通过vid进行过滤）的设备ID，以供后续应用开发使用。

    <!-- @[driver_usb_step7](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/DriverDevelopmentKit/UsbDriverDemo/entry/src/main/cpp/hello.cpp) -->  
    
    ``` C++
    constexpr size_t maxUsbDeviceNum = 128;
    struct Usb_DeviceArray deviceArray;
    deviceArray.deviceIds = new uint64_t[maxUsbDeviceNum];
    // 获取设备列表
    int32_t ret = OH_Usb_GetDevices(&deviceArray);
    if (ret != USB_DDK_SUCCESS) {
        OH_LOG_ERROR(LOG_APP, "OH_Usb_GetDevices failed, ret=%{public}d", ret);
    }
    // ... 使用 deviceArray 的逻辑 ...
    delete[] deviceArray.deviceIds;
    ```

