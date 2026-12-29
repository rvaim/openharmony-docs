# Wi-Fi Management Tool (ohos-wifiManager)
<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @qq_43802146-->
<!--Designer: @qq_43802146-->
<!--Tester: @furryfurry123-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=0ab4a6b1fa9074a4c45017d980c971e6b308ea68 translatedAt=2026-12-29T01:52:25.737Z nl=1 -->

Use ohos-wifiManager to scan for nearby Wi-Fi networks and view the scan results.

## Starting a Wi-Fi Scan (scan-start)

### When to Use

Use `scan-start` to initiate a single scan for nearby Wi-Fi networks. To retrieve the results, run [scan-list](#querying-wi-fi-scan-results-scan-list).

### Command Syntax

```bash
ohos-wifiManager scan-start
```

On success, the device starts scanning for nearby Wi-Fi networks.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.SET_WIFI_INFO` permission before running this command.
- **Device state**: Wi-Fi station (STA) mode must be enabled. Otherwise, the command returns an error.
- **Parameters**: This command takes no arguments.

### Parameters

This command takes no arguments.

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| WIFI_ERROR | 1. Insufficient permissions.<br>2. The scanning service is disabled.<br>3. Failed to start a Wi-Fi scan. | 1. Request the `ohos.permission.SET_WIFI_INFO` permission.<br>2. Enable Wi-Fi STA mode and try again.<br>3. Try again later. |
| INTERNAL_ERROR | Internal error. | Check whether the Wi-Fi service is running properly. |

### Examples

- Start a Wi-Fi scan:

    ```bash
    ohos-wifiManager scan-start
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"message":"WiFi scan started successfully"}}
    ```

## Querying Wi-Fi Scan Results (scan-list)

### When to Use

Use `scan-list` to list nearby Wi-Fi networks and their SSIDs, BSSIDs, security types, signal strengths, and frequencies. Run [scan-start](#starting-a-wi-fi-scan-scan-start) and wait for the scan to finish before querying the results.

### Command Syntax

```bash
ohos-wifiManager scan-list
```

On success, the command returns the list of networks found during the scan.

### Constraints

- **Device and permission requirements**: For supported devices, see [Constraints](cli-for-agent-overview.md#constraints) in **Overview of CLI Commands for Agents**. Request the `ohos.permission.GET_WIFI_INFO` permission before running this command.
- **Device state**: Run `scan-start` and wait for the scan to finish first. Otherwise, the list is empty.
- **Results**: If the SSID or BSSID is empty, the command returns `<unknown>` in its place.

### Parameters

This command takes no arguments.

### Return Values

The `data` field in the response contains the following information:

| Field | Description |
| -------- | -------- |
| networks | List of networks found. Each entry contains `ssid` (network name), `bssid` (MAC address of the access point), `securityType` (numeric enumeration indicating the security type), `rssi` (signal strength in dBm), and `frequency` (frequency in MHz). |
| count | Number of networks found. |

### Error Codes

If the command fails, the `errCode` field in the JSON output contains one of the following codes:

| Error Code | Description | Suggested Action |
| ------- | -------- | -------- |
| WIFI_ERROR | 1. Insufficient permissions.<br>2. The scanning service is disabled.<br>3. Failed to obtain the scan results. | 1. Request the `ohos.permission.GET_WIFI_INFO` permission.<br>2. Enable Wi-Fi STA mode and try again.<br>3. Run `scan-start` and wait for the scan to finish. |
| INTERNAL_ERROR | Internal error. | Check whether the Wi-Fi service is running properly. |

### Examples

- Query the Wi-Fi scan results:

    ```bash
    ohos-wifiManager scan-list
    ```

- Sample output:

    ```json
    {"type":"result","status":"success","data":{"networks":[{"ssid":"MyWiFi","bssid":"12:34:56:78:90:AB","securityType":2,"rssi":-45,"frequency":2437}],"count":1}}
    ```
