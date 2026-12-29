# WiFi管理工具（ohos-wifiManager）
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @qq_43802146-->
<!--Designer: @qq_43802146-->
<!--Tester: @furryfurry123-->
<!--Adviser: @zhang_yixin13-->

WiFi管理工具，支持启动WiFi扫描和查询扫描结果，适用于获取周边无线网络列表的场景。

## 启动WiFi扫描命令（scan-start）

### 场景介绍

scan-start命令用于启动一次WiFi扫描，触发设备对周边无线网络的扫描。扫描结果可通过[scan-list](#查询wifi扫描结果命令scan-list)命令获取。

### 命令格式

```bash
ohos-wifiManager scan-start
```

命令执行成功后，设备开始扫描周边无线网络。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.SET_WIFI_INFO权限。
- **状态约束**：WiFi STA模式需处于开启状态，否则命令返回错误。
- **参数约束**：本命令无参数。

### 参数说明

本命令无参数。

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| WIFI_ERROR | 1.权限不足。<br> 2.扫描服务未开启。<br>3. 启动WiFi扫描失败。 | 1.申请ohos.permission.SET_WIFI_INFO权限。<br> 2.先开启WiFi STA模式后重试。<br>3.稍后重试。|
| INTERNAL_ERROR | 内部错误。 | 检查WiFi服务是否正常运行。 |

### 示例代码

- 启动WiFi扫描：

    ```bash
    ohos-wifiManager scan-start
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"message":"WiFi scan started successfully"}}
    ```

## 查询WiFi扫描结果命令（scan-list）

### 场景介绍

scan-list命令用于查询WiFi扫描结果，返回周边无线网络列表，包括SSID、BSSID、安全类型、信号强度和频率。需先执行[scan-start](#启动wifi扫描命令scan-start)命令完成扫描，再查询结果。

### 命令格式

```bash
ohos-wifiManager scan-list
```

命令执行成功后，返回扫描到的网络列表。

### 约束限制

- **设备与权限要求**：设备要求详见[面向Agent的CLI命令概述](cli-for-agent-overview.md#约束与限制)；执行本命令需申请ohos.permission.GET_WIFI_INFO权限。
- **状态约束**：需先执行scan-start完成扫描，否则查询结果为空。
- **结果约束**：SSID或BSSID为空时以`<unknown>`占位返回。

### 参数说明

本命令无参数。

### 返回结果说明

返回结果中`data`字段包含以下信息：

| 返回信息 | 说明 |
| -------- | -------- |
| networks | 扫描到的网络列表，每项包含ssid（网络名称）、bssid（接入点MAC地址）、securityType（安全类型，数字枚举）、rssi（信号强度，单位dBm）、frequency（频率，单位MHz）。 |
| count | 扫描到的网络数量。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| ------- | -------- | -------- |
| WIFI_ERROR | 1.权限不足。<br>2.扫描服务未开启。<br>3.获取扫描结果失败。 | 1.申请ohos.permission.GET_WIFI_INFO权限。<br>2.先开启WiFi STA模式后重试。<br>3.先执行scan-start完成扫描。 |
| INTERNAL_ERROR | 内部错误。 | 检查WiFi服务是否正常运行。 |

### 示例代码

- 查询WiFi扫描结果：

    ```bash
    ohos-wifiManager scan-list
    ```

- 输出示例：

    ```json
    {"type":"result","status":"success","data":{"networks":[{"ssid":"MyWiFi","bssid":"12:34:56:78:90:AB","securityType":2,"rssi":-45,"frequency":2437}],"count":1}}
    ```
