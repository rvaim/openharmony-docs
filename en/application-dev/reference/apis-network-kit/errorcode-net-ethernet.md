# Ethernet Connection Error Codes

<!-- md-trans-meta sourceCommit=b2eb70cf91d797120a5fd0400d4bed34d73cbf59 translatedAt=2026-12-15T11:50:33.460Z pushedAt=2026-12-16T07:52:36.364Z nl=1 -->

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 2200001 Invalid Parameter Value

**Error Message**

Invalid parameter value.

**Description**

This error code is reported if the parameter value is invalid.

**Cause**

The input parameter value is not within the valid value range.

**Procedure**

Check whether the input parameter value is within the valid value range.

## 2200002 Service Connection Failure

**Error Message**

Failed to connect to the service.

**Description**

This error code is reported if a service connection failure occurs.

**Cause**

The service is abnormal.

**Procedure**

Check whether system services are running properly.

## 2200003 System Internal Error

**Error Message**

System internal error.

**Description**

This error code is reported if a system internal error occurs.

**Cause**

1. The memory is abnormal.

2. A null pointer is present.

**Procedure**

1. Check whether the memory space is sufficient. If not, clear the memory and try again.

2. Check whether the system is normal. If not, try again later or restart the device.

<!--Del-->

## 2201004 Invalid Ethernet configuration information

**Error Message**

Invalid Ethernet profile.

**Description**

When the **setIfaceConfig** API is called, the passed-in Ethernet interface configuration information is invalid.

**Possible Causes**

1. The passed-in **InterfaceConfiguration** is invalid. For example, when mode is set to **IPSetMode.STATIC** (value 0), a static network configuration is used, and the IP address (**ipAddr**), subnet mask (**netMask**), gateway (**gateway**), route (**route**), and DNS server address (**dnsServers**) must be specified manually instead of being obtained automatically through DHCP. If the manually configured parameters are empty or in an incorrect format, the Ethernet configuration information may be invalid.

2. The **mode** value does not match the passed-in configuration items. For example, a static IP configuration is passed in DHCP mode.

**Solution**

Check whether the value of each field in the passed-in **InterfaceConfiguration** meets the requirements in the **setIfaceConfig** API description.

<!--DelEnd-->

## 2201005 Device Information Not Exist

**Error Message**

Device information does not exist.

**Description**

This error code is reported if the device information does not exist.

**Cause**

The device to set or obtain does not exist.

**Procedure**

``` shell
hdc shell ifconfig
```
Check whether the device, for example, **eth0** or **eth1**, exists.

## 2201006 Device Not Connected

**Error Message**

Ethernet device not connected.

**Description**

This error code is reported if the device is not connected.

**Cause**

The network interface card (NIC) is faulty.

**Procedure**

View the Ethernet service and netsys logs to check for the connection status information reported by the kernel.

## 2201007 Failed to Write the User Configuration

**Error Message**

Ethernet failed to write user configuration information.

**Description**

This error code is reported if an error occurs while writing data to the user configuration file.

**Cause**

The system reports an error.

**Procedure**

A system internal error occurs. You are advised to locate the fault based on logs.
