# 企业设备管理错误码
<!--Kit: MDM Kit-->
<!--Subsystem: Customization-->
<!--Owner: @huanleima; @weizai16-->
<!--Designer: @hp_guo-->
<!--Tester: @lpw_work-->
<!--Adviser: @zhang_yixin13-->

> **说明：**
>
> 以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](../errorcode-universal.md)。

## 9200001 应用没有激活成设备管理器

**错误信息**

The application is not an administrator application of the device.

**错误描述**

当应用没有激活成设备管理器时，会产生此错误码。

**可能原因**

应用没有激活设备管理器。

**处理步骤**

请检查调用者是否成功激活过设备管理应用，没有激活过的设备管理应用无法调用设备管理接口。

## 9200002 设备管理器权限不够

**错误信息**

The administrator application does not have permission to manage the device.

**错误描述**

当设备管理器调用高权限接口时，则会产生此错误码。

**可能原因**

已激活为DA管理器，但调用了SDA管理器接口。

**处理步骤**

请检查调用者是否存在越权调用，即激活的设备管理器类型和调用的API要求的管理器类型是否一致。

## 9200003 指定的设备管理器元能力组件无效

**错误信息**

The administrator ability component is invalid.

**错误描述**

当应用传入参数中指定的设备管理器元能力组件无效时，会产生此错误码。

**可能原因**

该错误码表示指定的设备管理器元能力组件无效，可能原因如下。
1. 应用激活设备管理器时指定的设备管理器元能力组件不存在。
2. 设备管理器元能力组件不是合法的企业设备管理元能力组件。

**处理步骤**

1. 请检查激活时输入的设备管理器元能力组件name是否存在应用包中。
2. 请检查企业设备管理组件是否继承企业设备管理框架定义的EnterpriseAdminExtensionAbility组件。

## 9200004 激活设备管理器失败

**错误信息**

Failed to activate the administrator application of the device.

**错误描述**

当应用重复激活不同类型的设备管理器或激活多个管理器时，会产生此错误码。

**可能原因**

该错误码表示激活设备管理器失败，可能原因如下：
1. 同时激活多个SDA设备管理器。
2. 重复激活设备管理器，且管理器类型发生变化。
3. 同一个应用多个设备管理器元能力组件激活。

**处理步骤**

1. 检查是否激活多个SDA设备管理器，SDA设备管理器只允许激活一个。
2. 检查指定的设备管理器是否已激活了，且重复激活时管理器类型发生变化，此时需要先解除激活，再重新激活。
3. 检查待激活的设备管理器应用中是否已有设备管理元能力组件激活过，同一个应用只允许激活一个设备管理器元能力组件。

## 9200005 解除激活设备管理器失败

**错误信息**

Failed to deactivate the administrator application of the device.

**错误描述**

当应用没有激活过或者解除激活的是其他设备管理器时，会产生此错误码。

**可能原因**

该错误码表示解除激活设备管理器失败，可能原因如下。
1. 解除激活的设备管理器应用没有激活过。
2. 不能解除激活其他设备管理器。

**处理步骤**

1. 检查解除激活时设备管理应用是否激活过。
2. 检查解除激活时设备管理应用中指定设备管理元能力组件是否激活过。
3. 检查调用者是否解除激活自身，设备管理器应用不能解除激活其他设备管理器应用。

## 9200006 指定的用户ID非法

**错误信息**

The specified account ID is invalid.

**错误描述**

当应用调用接口设置用户策略，指定的account ID不存在，则会产生此错误码。

**可能原因**

该错误码表示指定的用户ID非法，可能原因如下。
1. 调用接口设置用户策略，指定的account ID不存在。
2. 指定的account ID和调用者account ID不同。

**处理步骤**

1. 检查调用接口中指定的account ID是否是有效的account ID。
2. 检查调用者account ID和指定设置的account ID是否是同一account ID。

## 9200007 系统服务工作异常

**错误信息**

The system ability works abnormally.

**错误描述**

当企业设备管理服务异常时，则会产生此错误码。

**可能原因**

该错误码表示系统服务工作异常，可能原因如下。
1. 企业设备管理服务没有正常启动。
2. 企业设备管理的RPC对象无法获取。
3. 企业设备管理依赖的其他服务没有正常启动或者RPC对象无法获取。
4. 企业设备管理运行过程中系统异常。

**处理步骤**

系统服务内部工作异常，请稍后重试，或者重启设备尝试。

## 9200008 系统订阅事件无效

**错误信息**

The specified system event is invalid.

**错误描述**

当企业设备管理暂不支持订阅此事件或系统订阅的事件无效时，则会产生此错误码。

**可能原因**

企业设备管理暂不支持订阅此事件或系统订阅的事件无效。

**处理步骤**

检查所订阅事件是企业设备管理所支持的有效管理事件。

## 9200009 授予应用权限失败

**错误信息**

Failed to grant the permission to the application.

**错误描述**

当超级设备管理应用授予其他应用管理员权限失败时，则会产生此错误码。

**可能原因**

被授予权限的应用未在管理员用户下安装。

**处理步骤**

检查需要被授予权限的应用是否在管理员用户下安装。

## 9200010 策略冲突

**错误信息**

A conflict policy has been configured.

**错误描述**

当企业设备管理在存在互斥策略的情况下下发策略，则会产生此错误码。

**可能原因**

企业设备管理在存在互斥策略的情况下下发策略。

**处理步骤**

先取消与当前策略互斥的策略，然后再下发策略。

<!--Del-->
## 9200011 设备管理应用替换失败

**错误信息**

Failed to replace the administrator application of the device.

**错误描述**

设备管理应用替换失败。

**可能原因**

指定应用为被委托、被授权的设备管理应用或普通设备管理应用，无法成为超级设备管理应用。

**处理步骤**

1. 采用[disableSuperAdmin()](js-apis-enterprise-adminManager-sys.md#adminmanagerdisablesuperadmin)接口取消超级设备管理权限，即可取消指定应用的被委托、被授权的设备管理权限。
2. 采用[disableAdmin()](js-apis-enterprise-adminManager.md#adminmanagerdisableadmin)接口取消指定应用的普通设备管理权限。
<!--DelEnd-->

## 9200012 参数校验失败

**错误信息**

Parameter verification failed.

**错误描述**

参数校验失败时，会产生此错误码。

**可能原因**

参数校验失败时，可能的原因如下。
1. 传入的企业设备管理扩展组件不属于当前应用。
2. 传入的参数长度超长。
3. 传入的数组长度超出限制。
4. 参数值不在取值范围内。
5. 对尚未设置的禁用或允许名单进行了移除操作。

**处理步骤**

1. 检查传入的企业设备管理扩展组件是否属于当前应用。
2. 检查传入的参数长度是否超过接口限制。
3. 检测传入的数组长度是否超过接口限制。
4. 检查传入参数值是否在接口支持取值范围内。
5. 移除前先查询是否有设置相应的名单。

## 9200013 管控未实时生效

**错误信息**

The enterprise management policy has been successfully set, but the function has not taken effect in real time.

**错误描述**

企业管控策略设置成功，但是管控未实时生效。

**可能原因**

在外置存储管控场景，禁用外置存储时，由于外置存储有文件正在被使用，导致禁用未实时生效，此时无法立即卸载外置存储。

**处理步骤**

重启设备，重启后管控生效。在外置存储管控场景下，重启后禁用外置存储生效，不会主动加载外置存储。

## 9200014 启动组件失败

**错误信息**

Failed to start the ability.

**错误描述**

启动组件失败时，会产生此错误码。

**可能原因**

1. 当设置了禁止运行应用名单（例如调用[addDisallowedRunningBundlesSync()](js-apis-enterprise-applicationManager.md#applicationmanageradddisallowedrunningbundlessync)接口），且应用在禁止运行应用名单中时，启动组件会失败。
2. 当设置了允许运行应用名单（例如调用[addAllowedRunningBundles()](js-apis-enterprise-applicationManager.md#applicationmanageraddallowedrunningbundles21)接口），且应用不在允许运行应用名单中时，启动组件会失败。

**处理步骤**

1. 将应用从禁止运行名单中移除，例如调用[removeDisallowedRunningBundlesSync()](js-apis-enterprise-applicationManager.md#applicationmanagerremovedisallowedrunningbundlessync)接口。
2. 将应用添加到允许运行名单，例如调用[addAllowedRunningBundles()](js-apis-enterprise-applicationManager.md#applicationmanageraddallowedrunningbundles21)接口。

## 9200015 组件不存在

**错误信息**

The ability does not exist.

**错误描述**

当组件不存在，启动该组件时，会产生此错误码。

**可能原因**

1. 传入了不存在bundleName和abilityName。
2. 传入的Ability对外不可见。

**处理步骤**

1. 检查want中的bundleName和abilityName是否正确。
2. 检查传入的Ability对外是否可见。

## 9200016 服务超时

**错误信息**

Service timeout.

**错误描述**

当服务超时时，方法将返回该错误码。

**可能原因**

服务超时。

**处理步骤**

服务超时，请稍后重试。

## 9200017 企业设备管理员自激活凭证无效

**错误信息**

The self-activation credential of the enterprise device administrator is invalid.

**错误描述**

当企业设备管理员自激活凭证无效时，方法将返回该错误码。

**可能原因**

1. 企业ID不匹配。

2. 应用appIdentifier配置失败。

3. 激活凭证缺少必需字段或者证书链校验失败。

**处理步骤**

检查企业设备管理员自激活凭证是否正确。

## 9200018 该设备非企业设备

**错误信息**

This device is not an enterprise device.

**错误描述**

该设备非企业设备。

**可能原因**

<!--RP6-->
该设备非企业设备。
<!--RP6End-->

**处理步骤**

<!--RP7-->
检查该设备是否设置为企业设备。
<!--RP7End-->

## 9200019 策略列表超限

**错误信息**

The policy list has exceeded the limit.

**错误描述**

策略列表已超出限制。

**可能原因**

添加策略列表数据超过可设置的最大范围。

**处理步骤**

查看策略可设置的最大范围，根据已设置的策略值，调整输入参数，避免超限。

## 9200020 不支持跨用户配置

**错误信息**

Cross-user configuration is not supported.

**错误描述**

传入了不支持跨用户设置的策略项，会产生此错误码。

**可能原因**

通过接口设置或查询不支持跨用户设置的策略项。

**处理步骤**

检查传入的策略项是否支持跨用户设置。

## 9200027 卸载设备管理应用失败

**错误信息**

Failed to uninstall the device management application.

**错误描述**

当设备管理应用卸载失败时，会产生此错误码。

**可能原因**

内部运行程序异常。

**处理步骤**

<!--RP8-->进行重试操作。<!--RP8End-->

## 9201001 管理证书失败

**错误信息**

Failed to manage the certificate.

**错误描述**

当超级设备管理应用安装或卸载用户证书失败时，会产生此错误码。

**可能原因**

用户证书信息错误。

**处理步骤**

检查用户证书是否正确。

## 9201002 企业应用安装失败

**错误信息**

Failed to install the application.

**错误描述**

当企业设备管理安装企业应用失败时，则会产生此错误码。

**可能原因**

该错误码表示安装企业应用失败。

如果调用接口为[bundleManager.install()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstall)，可能原因如下。
1. 应用安装路径为空、不存在、无效路径。
2. 安装多个不同包名的应用。
3. 当安装参数flag为0时再次安装已存在的应用。
4. 传入无效用户id。
5. 应用安装包中未包含有效证书。

<!--RP3--><!--RP3End-->

**处理步骤**

如果调用接口为[bundleManager.install()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstall)，处理步骤如下。

1. 检查应用安装路径是有效的安装路径。
2. 检查安装参数是有效的安装参数。
3. 检查安装的是同一应用。

<!--RP4--><!--RP4End-->

## 9201003 创建账号失败

**错误信息**

Failed to add an OS account.

**错误描述**

当企业设备管理创建账号失败时，会产生此错误码。

**可能原因**

该错误码表示创建账号失败，可能原因如下。

1. 账号已存在。
2. 账号名非法。
3. 创建账号时未连接网络。
4. 系统不支持多账号。

**处理步骤**

1. 检查账号名是否已存在，如果已存在则需更换。
2. 检查账号名长度和内容，确保正确性。
3. 确保创建账号时网络畅通。

## 9201004 系统更新包不存在或解析失败

**错误信息**

The update packages do not exist or analyzing failed.

**错误描述**

当企业设备管理通知系统更新包失败时，会产生此错误码。

**可能原因**

该错误码表示通知系统更新包失败，可能原因如下。

1. 系统更新包不存在。
2. 系统更新包文件名校验失败。
3. 系统更新包打开失败。
4. 系统更新包解析失败。

**处理步骤**

1. 检查系统更新包是否存在。
2. 检查系统更新包文件名是否有效。
3. 检查系统更新包是否具有可读权限。
4. 检查系统更新包是否完整。

## 9201005 添加保活应用失败

**错误信息**

Add keep alive applications failed.

**错误描述**

当企业设备管理添加保活应用失败时，则会产生此错误码。

**可能原因**

该错误码表示添加保活应用失败，可能原因如下。

1. 应用未安装。
2. 应用没有MainAbility。
3. 应用没有托盘服务。
4. 应用未添加到托盘。
5. 当前设备不支持添加保活应用。

**处理步骤**

1. 检查应用是否安装。
2. 检查应用是否有MainAbility。
3. 检查应用是否实现托盘服务。
4. 检查应用是否已添加到托盘。

## 9201006 安装企业重签名证书超过数量上限

**错误信息**

The number of certificates has reached the limit.

**错误描述**

当企业设备管理已安装的企业重签名证书数量达到10个时，会产生此错误码。

**可能原因**

已安装的企业重签名证书数量达到上限。

**处理步骤**

检查已安装的企业重签名证书数量是否达到10个，卸载多余证书。

## 9201007 企业重签名证书无效

**错误信息**

The certificate is invalid.

**错误描述**

当企业设备管理安装企业重签名证书失败时，会产生此错误码。

**可能原因**

该错误码表示企业设备管理安装企业重签名证书失败，可能原因如下。

1. 证书无效。
2. 已安装过同名证书。

**处理步骤**

1. 检查证书是否为有效的企业重签名证书。
2. 检查是否已安装过同名证书。

## 9201008 企业重签名证书不存在

**错误信息**

The certificate does not exist.

**错误描述**

当企业设备管理卸载企业重签名证书失败时，会产生此错误码。

**可能原因**

卸载的证书不存在。

**处理步骤**

检查卸载的证书是否存在。

## 9201009 日志收集任务创建失败

**错误信息**

Collecting logs, please try again later.

**错误描述**

当企业设备管理创建日志收集任务失败时，会产生此错误码。

**可能原因**

当已有一个日志收集任务正在执行时，调用了[systemManager.startCollectLog()](./js-apis-enterprise-systemManager.md#systemmanagerstartcollectlog23)接口创建日志收集任务。

**处理步骤**

等前一个日志收集任务完成（即收到[EnterpriseAdminExtensionAbility.onLogCollected()](js-apis-EnterpriseAdminExtensionAbility.md#onlogcollected23)回调）后，再调用[systemManager.startCollectLog()](./js-apis-enterprise-systemManager.md#systemmanagerstartcollectlog23)接口创建日志收集任务。

## 9201010 以太网网络接口配置失败

**错误信息**

Ethernet configuration failed. Ethernet device not connected.

**错误描述**

以太网配置失败，或以太网设备未连接。

**可能原因**

该错误码表示以太网配置失败，可能原因如下。

1. 网卡未启用。
2. 网卡名输入错误。
3. 配置参数错误。

**处理步骤**

1. 检查网卡是否启用。
2. 检查输入的网卡名是否正确。
3. 检查配置的参数是否正确。

## 9201011 禁用凭据无效

**错误信息**

The credential of the activation lock is invalid.

**错误描述**

禁用凭据无效。

**可能原因**

1. 传入的禁用凭据格式不正确。
2. 传入的禁用凭据字段值不正确。
3. 传入的禁用凭据非当前设备对应的凭据。

**处理步骤**

1. 检查禁用凭据格式是否正确。
2. 检查禁用凭据各字段值是否正确。
3. 检查禁用凭据是否是当前设备对应的禁用凭据。

## 9201012 禁用或启用激活锁失败

**错误信息**

Failed to enable or disable the activation lock.

**错误描述**

禁用或启用激活锁失败。

**可能原因**

非PC/2in1企业设备。

**处理步骤**

请检查是否是PC/2in1企业设备。

## 9201013 快捷栏中的应用数量已到最大值

**错误信息**

The number of applications in the Dock has reached the maximum.

**错误描述**

当企业设备管理员添加应用到快捷栏失败时，会产生此错误码。

**可能原因**

快捷栏中的应用数量已经达到最大值。

**处理步骤**

删除快捷栏中多余的应用。

## 9201014 指定应用已经在快捷栏中

**错误信息**

The application is already in the Dock.

**错误描述**

当企业设备管理员添加应用到快捷栏失败时，会产生此错误码。

**可能原因**

指定应用已经在快捷栏中，重复添加时会报此错误码。

**处理步骤**

从快捷栏中移除指定应用后，再次添加该应用到快捷栏的指定位置。

## 9201015 指定应用未安装

**错误信息**

The application is not installed.

**错误描述**

当指定应用未安装时，需要下发此应用的策略时，会产生此错误码。

**可能原因**

指定应用未安装。

**处理步骤**

安装指定应用后重试。

## 9201016 指定应用不在快捷栏

**错误信息**

The application has not been added to the Dock.

**错误描述**

当企业设备管理员从快捷栏中移除应用时，会产生此错误码。

**可能原因**

需要移除的应用不在快捷栏。

**处理步骤**

请检查需要从快捷栏中移除的应用包名是否填写正确。

## 9201017 启用SIM或停用SIM卡失败

**错误信息**

SIM card activation or deactivation failed.

**错误描述**

启用SIM或停用SIM卡失败。

**可能原因**

该错误码表示启用SIM或停用SIM卡失败，可能原因如下。

1. 未关闭飞行模式。
2. 未插入SIM卡。

**处理步骤**

1. 检查飞行模式是否关闭。
2. 检查是否插入SIM卡。

## 9201018 指定应用不支持操作

**错误信息**

The application is inoperable.

**错误描述**

当企业设备管理员添加应用到快捷栏失败时，会产生此错误码。

**可能原因**

指定应用如应用中心、任务中心、文件管理、回收站和无图标的应用不支持操作。

**处理步骤**

指定应用不支持添加，请添加其他应用到栏。

## 9201019 指定位置不支持操作

**错误信息**

The location is inoperable.

**错误描述**

当企业设备管理员添加应用到快捷栏失败时，会产生此错误码。

**可能原因**

快捷栏中0或1位置的应用是应用中心或任务中心时，0或1位置的应用不可改变。

**处理步骤**

该位置不可添加应用，请将应用添加到其他位置。

## 9201020 设置默认数据流量卡失败

**错误信息**

Failed to set the default data SIM card. The airplane mode is enabled or no SIM card is inserted.

**错误描述**

设置默认数据流量卡失败。

**可能原因**

该错误码表示设置默认数据流量卡失败，可能原因如下。

1. 未关闭飞行模式。
2. 未插入SIM卡。

**处理步骤**

1. 检查飞行模式是否关闭。
2. 检查是否插入SIM卡。

## 9201021 设备存在锁屏密码

**错误信息**

A lock screen password has been set for the device.

**错误描述**

当企业设备管理员添加禁用滑动解锁能力的策略时，会产生此错误码。

**可能原因**

设备已经存在锁屏密码，存在锁屏密码时，设备需要校验密码才能进入桌面。

**处理步骤**

删除锁屏密码。

## 9201022 系统磁盘空间不足导致应用安装失败

**错误信息**

Failed to install the HAP because of insufficient system disk space.

**错误描述**

当系统磁盘空间不足导致应用安装失败时，会产生此错误码。

**可能原因**

系统磁盘空间不足。

**处理步骤**

清理系统磁盘空间后重试。

## 9201023 企业设备管理禁止安装导致应用安装失败

**错误信息**

Failed to install the HAP because enterprise device management disallows the installation.

**错误描述**

当企业设备管理禁止安装应用导致安装失败时，会产生此错误码。

**可能原因**

1. 应用不在允许安装名单中。
2. 应用在禁止安装名单中。

**处理步骤**

1. 检查应用是否在允许安装名单中，不在名单中的应用不允许安装。
2. 检查应用是否在禁止安装名单中，在名单中的应用不允许安装。

## 9201024 HAP解析失败导致应用安装失败

**错误信息**

Failed to install the HAP because the HAP fails to be parsed.

**错误描述**

当HAP包解析失败导致应用安装失败时，会产生此错误码。

**可能原因**

该错误码表示HAP包解析失败，可能原因如下。
1. HAP包文件损坏或不完整。
2. HAP包格式不正确。
3. HAP包配置文件错误。

**处理步骤**

1. 检查HAP包文件是否完整无损。
2. 检查HAP包格式是否正确。
3. 检查HAP包配置文件是否符合规范。

## 9201025 HAP签名验证失败导致应用安装失败

**错误信息**

Failed to install the HAP because the HAP signature fails to be verified.

**错误描述**

当HAP包签名验证失败导致应用安装失败时，会产生此错误码。

**可能原因**

该错误码表示HAP签名验证失败，可能原因如下。
1. HAP包签名无效。
2. HAP包签名证书过期。
3. HAP包签名证书不被信任。

**处理步骤**

1. 检查HAP包签名是否有效。
2. 检查HAP包签名证书是否过期。
3. 检查HAP包签名证书是否为可信证书。

## 9201026 HAP路径无效或文件过大导致应用安装失败

**错误信息**

Failed to install the HAP because the HAP path is invalid or the HAP is too large.

**错误描述**

当HAP包路径无效或文件过大导致应用安装失败时，会产生此错误码。

**可能原因**

该错误码表示HAP路径无效或文件过大，可能原因如下。
1. HAP包路径不存在或无效。
2. HAP包文件超过系统限制大小。

**处理步骤**

1. 检查HAP包路径是否存在且有效。
2. 检查HAP包文件大小是否在系统允许范围内。

## 9201027 HAP配置信息不一致导致安装失败

**错误信息**

Failed to install the HAPs because they have different configuration information.

**错误描述**

当多个HAP包配置信息不一致导致安装失败时，会产生此错误码。

**可能原因**

同时安装多个HAP包时，HAP包的配置信息不一致。

**处理步骤**

检查待安装的多个HAP包配置信息是否一致。

## 9201028 isolationMode配置不支持导致应用安装失败

**错误信息**

Failed to install the HAP because the isolationMode configured is not supported.

**错误描述**

当HAP包配置的isolationMode不被支持导致应用安装失败时，会产生此错误码。

**可能原因**

HAP包配置的isolationMode不被当前系统支持。

**处理步骤**

检查HAP包配置的isolationMode是否为系统支持的值。

## 9201029 HAP版本过低导致应用安装失败

**错误信息**

Failed to install the HAP since the version of the HAP to install is too early.

**错误描述**

当HAP包版本过低导致应用安装失败时，会产生此错误码。

**可能原因**

待安装的HAP包版本低于已安装的应用版本。

**处理步骤**

使用更高版本的HAP包进行安装。

## 9201030 VersionCode不大于当前版本导致应用安装失败

**错误信息**

Failed to install the HAP because the VersionCode to be updated is not greater than the current VersionCode.

**错误描述**

当更新安装的HAP包VersionCode不大于当前已安装版本导致安装失败时，会产生此错误码。

**可能原因**

待更新安装的HAP包VersionCode不大于当前已安装应用的VersionCode。

**处理步骤**

确保待安装的HAP包VersionCode大于当前已安装应用的VersionCode。

## 9201031 依赖模块不存在导致应用安装失败

**错误信息**

Installation failed because the dependent module does not exist.

**错误描述**

当应用依赖的模块不存在导致安装失败时，会产生此错误码。

**可能原因**

应用依赖的模块未安装或不存在。

**处理步骤**

先安装应用依赖的模块，然后再安装该应用。

## 9201032 指定用户ID不存在

**错误信息**

The specified user ID is not found.

**错误描述**

当指定的用户ID不存在时，会产生此错误码。

**可能原因**

指定的用户ID在系统中不存在。

**处理步骤**

检查指定的用户ID是否为有效的用户ID。

可参考[包管理子系统通用错误码](../apis-ability-kit/errorcode-bundle.md)中的错误码17700004。

## 9201033 overlay检查失败导致应用安装失败

**错误信息**

Failed to install the HAP because the overlay check failed.

**错误描述**

当安装overlay特征的应用时，指定的应用和待安装的overlay特征应用不为预置应用，或者目标应用/目标module是overlay特征的应用/module。

**可能原因**

1. 使用应用间的overlay特性时，overlay特征应用必须为预置应用。
2. 使用应用间的overlay特性时，目标应用必须为预置应用。
3. 使用应用间的overlay特性时，目标应用不能是具有overlay特征的应用。
4. 目标module不能是具有overlay特征的module。

**处理步骤**

1. 检查overlay特征应用是否为预置应用。
2. 检查目标应用是否为预置应用。
3. 检查目标应用是否不为overlay特征的应用。
4. 检查目标module是否不为overlay特征的module。

## 9201034 HSP缺少必需权限导致应用安装失败

**错误信息**

Failed to install the HSP due to missing required permissions.

**错误描述**

当HSP包缺少必需权限导致安装失败时，会产生此错误码。

**可能原因**

HSP包缺少必需的权限配置。

**处理步骤**

检查HSP包是否包含所有必需的权限配置。

## 9201035 跨应用共享库安装不被允许导致应用安装失败

**错误信息**

Installation failed because the installation of cross-app shared libraries is not allowed.

**错误描述**

当跨应用共享库安装不被允许导致应用安装失败时，会产生此错误码。

**可能原因**

系统不允许安装跨应用共享库。

**处理步骤**

确认当前场景是否允许安装跨应用共享库。

## 9201036 数据代理URI错误导致应用安装失败

**错误信息**

Failed to install the HAP due to incorrect URI in the data proxy.

**错误描述**

当数据代理URI配置错误导致应用安装失败时，会产生此错误码。

**可能原因**

HAP包中数据代理的URI配置不正确。

**处理步骤**

检查HAP包中数据代理的URI配置是否正确。

## 9201037 数据代理权限配置错误导致应用安装失败

**错误信息**

Failed to install the HAP due to incorrect permission configuration in the data proxy.

**错误描述**

当数据代理权限配置错误导致应用安装失败时，会产生此错误码。

**可能原因**

HAP包中数据代理的权限配置不正确。

**处理步骤**

检查HAP包中数据代理的权限配置是否正确。

## 9201038 代码签名验证失败导致应用安装失败

**错误信息**

Failed to install the HAP due to code signature verification failure.

**错误描述**

当代码签名验证失败导致应用安装失败时，会产生此错误码。

**可能原因**

该错误码表示代码签名验证失败，可能原因如下。
1. HAP包代码签名无效。
2. HAP包代码签名证书不被信任。

**处理步骤**

1. 检查HAP包代码签名是否有效。
2. 检查HAP包代码签名证书是否为可信证书。

## 9201039 企业设备验证失败导致应用安装失败

**错误信息**

Failed to install the HAP due to enterprise device verification failure.

**错误描述**

当企业设备验证失败导致应用安装失败时，会产生此错误码。

**可能原因**

该错误码表示企业设备验证失败，可能原因如下。
1. 设备不在企业设备管理范围内。
2. 设备未通过企业设备管理验证。

**处理步骤**

确认设备是否在企业设备管理范围内，并通过企业设备管理验证。

## 9201040 系统账号数量已达到最大限制

**错误信息**

The number of accounts reaches the upper limit.

**错误描述**

已创建的系统账号数量达到最大限制。

**可能原因**

当已创建系统账号的数量达到最大值，再创建新系统账号时，会产生此错误码。

**处理步骤**

确认已创建系统账号数量是否达到上限，及时移除不需要保留的系统账号。

## 9201041 系统账号类型受限

**错误信息**

Restricted account.

**错误描述**

当前类型的系统账号不支持此类操作。

**可能原因**

1. 移除系统账号时，移除的是默认系统账号。
2. 切换系统账号时，不支持切换为此类型系统账号。

**处理步骤**

确认系统账号的类型是否支持此类操作。

## 9201042 切换开关状态失败

**错误信息**

Failed to toggle the switch state.

**错误描述**

当切换开关状态失败时，会产生此错误码。

**可能原因**

当前设备蓝牙、Wi-Fi、NFC或星闪等相关服务处于异常状态。

**处理步骤**

确认设备相关服务是否正常运行。

## 9201043 API调用的前置条件未满足

**错误信息**

Prerequisites for the API call have not been satisfied. For example, distributed outgoing transmission is not disallowed before adding the distributed bidirectional collaboration trustlist.

**错误描述**

在未禁用设备间单向传输能力的情况下添加允许分布式双向协同应用名单时，会产生此错误码。

**可能原因**

在添加允许分布式双向协同应用名单之前，设备间单向传输能力未被禁止。

**处理步骤**

先通过[setDisallowedPolicyForAccount()](./js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicyforaccountdeprecated)接口禁用设备间单向传输数据的能力，再添加允许分布式双向协同应用名单。

## 9201044 指定权限未被禁用

**错误信息**

This permission is not disallowed. Applications cannot be added to or removed from the trustlist.

**错误描述**

指定权限未被禁用时，给该权限添加权限使用例外名单，会产生此错误码。

**可能原因**

在添加允许使用已禁用指定权限的应用到权限使用例外名单之前，指定权限未被禁止。

**处理步骤**

先通过[setDisallowedPermission()](./js-apis-enterprise-securityManager.md#securitymanagersetdisallowedpermission)接口禁用指定权限，再给指定权限添加权限使用例外名单。

## 9201045 指定权限不可被禁用

**错误信息**

This permission cannot be disallowed.

**错误描述**

禁用APL等级不为normal或system_basic的权限时，会产生此错误码。

**可能原因**

需要禁用的权限的APL等级不是normal或system_basic。

**处理步骤**

检查需要禁用的权限的APL等级是否为normal或system_basic。

## 9201046 已登录系统账号数量达到上限

**错误信息**

The number of signed-in accounts reaches the upper limit.

**错误描述**

当前设备上已登录的系统账号数量达到上限。

**可能原因**

当前创建并登录的系统账号已达到最大限制。

**处理步骤**

尝试注销多余的系统账号，并及时移除不再需要保留的系统账号。

## 9201047 卡片数量达到上限或桌面空间不足

**错误信息**

Form count limit reached or insufficient home screen space to add forms.

**错误描述**

添加卡片到桌面时，卡片数量达到上限或桌面没有可用空位，会产生此错误码。

**可能原因**

1. 单个用户的桌面卡片数量已达到上限，或设备上所有用户的卡片数量总和已达到上限。
2. 桌面没有可放置卡片的空位，且无法创建新页面。

**处理步骤**

1. 卡片数量达到上限时，移除当前用户桌面或设备上其他用户不需要的卡片，释放卡片数量后重试。
2. 桌面没有可放置卡片的空位时，整理桌面，腾出空位后重试。

## 9201048 设备操作失败

**错误信息**

Failed to operate the device.

**错误描述**

当前设备操作失败。

**可能原因**

磁盘擦除失败。

**处理步骤**

擦除失败，请重试。

## 9201049 卡片不存在

**错误信息**

The form does not exist.

**错误描述**

添加卡片到桌面时，传入的卡片信息对应的卡片不存在，会产生此错误码。

**可能原因**

传入的卡片信息有误，无法匹配到对应的卡片。

**处理步骤**

检查传入的卡片信息是否与目标卡片信息一致。

## 9201050 卡片类型不支持

**错误信息**

The form type is not supported.

**错误描述**

添加卡片到桌面时，传入的卡片尺寸不受支持，会产生此错误码。

**可能原因**

传入的卡片尺寸为1\*1尺寸，当前不支持添加1\*1尺寸卡片到桌面。

**处理步骤**

检查传入的卡片尺寸，改为支持的卡片尺寸（非1\*1尺寸）后重试。

## 9201051 添加卡片到桌面失败

**错误信息**

Failed to add the form to the desktop.

**错误描述**

添加卡片到桌面失败时，会产生此错误码。

**可能原因**

系统内部处理异常，导致卡片无法添加到桌面。

**处理步骤**

请稍后重试，若仍失败请重启设备后重试。

## 9201052 会话超期

**错误信息**

USB key session time out.

**错误描述**

三方自定义身份认证操作过程中会话超期或authToken过期时，会产生此错误码。

**可能原因**

1. 调用openSession后长时间未操作，会话已过期（超过10分钟）。
2. 通过userAuth获取的authToken已超过有效时长（10分钟）。

**处理步骤**

1. 重新调用openSession获取新的会话和挑战值。
2. 重新发起用户身份认证，获取新的authToken。
3. 使用新的会话和authToken重新执行操作。

## 9201053 定时器数量已达上限

**错误信息**

The number of timers has reached the upper limit.

**错误描述**

当设备管理应用同时生效的精确定时器数量超过上限（5个）时，会产生此错误码。

**可能原因**

单个设备管理应用同时生效的精确定时器数量已超过5个上限。

**处理步骤**

销毁不再使用的定时器后重试。可通过[systemManager.destroyExactTimer()](./js-apis-enterprise-systemManager.md#systemmanagerdestroyexacttimer)接口销毁定时器，释放定时器资源后再创建新的定时器。

## 9201054 指定的定时器不存在或不属于当前设备管理应用

**错误信息**

The specified timer does not exist or does not belong to the current administrator.

**错误描述**

当操作不存在的定时器或操作非当前设备管理应用创建的定时器时，会产生此错误码。

**可能原因**

该错误码表示指定的定时器不存在或不属于当前设备管理应用，可能原因如下。
1. 传入的定时器ID对应的定时器不存在。
2. 传入的定时器ID对应的定时器不属于当前设备管理应用。

**处理步骤**

1. 检查传入的定时器ID是否正确，定时器ID由[systemManager.createExactTimer()](./js-apis-enterprise-systemManager.md#systemmanagercreateexacttimer)接口创建时返回。
2. 检查传入的定时器ID是否属于当前设备管理应用，设备管理应用只能操作自身创建的定时器。

## 9201055 获取USB设备序列号失败

**错误信息**

Failed to obtain the USB serial number.

**错误描述**

获取指定USB设备序列号失败。

**可能原因**

USB设备未连接或不支持序列号获取。

**处理步骤**

重新拔插USB设备，再尝试获取序列号。

## 9201056 外置存储设备挂载策略不合法

**错误信息**

Invalid external storage mount policy.

**错误描述**

当进行外置存储设备挂载，传入的挂载策略不合法时，会产生此错误码。

**可能原因**

1. 在不同的挂载策略之间切换。
2. 传入的挂载策略和该外置存储设备已挂载的策略相同。

**处理步骤**

先将该外置存储设备卸载，再传入相应的挂载策略进行挂载。

## 9201057 认证令牌无效

**错误信息**

Invalid authentication token.

**错误描述**

当传入的认证令牌无效时，会产生此错误码。

**可能原因**

1. 认证令牌已过期。
2. 认证令牌被篡改或不满足有效格式。

**处理步骤**

1. 认证令牌已过期：请重新调用用户认证模块完成用户认证，获取新的认证令牌后再调用接口。
2. 认证令牌被篡改或不满足有效格式：请检查传入的认证令牌是否为用户认证模块认证成功后返回的原始令牌。

## 9201058 认证令牌解析时长超出允许范围

**错误信息**

The authentication token parsing duration is out of the allowed range.

**错误描述**

当认证令牌解析时长（即[allowableDuration](js-apis-enterprise-securityManager.md#securitymanagergetcredentialid)）超出允许范围时，会产生此错误码。

**可能原因**

allowableDuration取值超出允许范围。

**处理步骤**

请检查allowableDuration取值，需大于0且小于等于86400000毫秒。

## 9201059 动态USB管控能力未启用

**错误信息**

Failed to set the state because dynamic USB control is not enabled.

**错误描述**

设备管理应用在未启用动态USB管控的情况下调用依赖该能力的接口时，会产生此错误码。

**可能原因**

动态USB管控能力未启用。

**处理步骤**

先通过[setUsbInterceptEnable()](js-apis-enterprise-usbManager.md#usbmanagersetusbinterceptenable)接口启用USB拦截（开启动态USB管控），再调用依赖该能力的接口。

## 9201060 字体文件不存在

**错误信息**

Font file does not exist.

**错误描述**

传入的字体文件路径不存在。

**可能原因**

字体文件路径输入错误。

**处理步骤**

检查并确保传入的字体文件路径准确，确认文件实际存在。

## 9201061 字体文件不支持安装

**错误信息**

Font not supported.

**错误描述**

传入的文件不是字体文件，导致安装失败。

**可能原因**

1. 传入的文件，不是.ttf、.ttc、.otf字体文件类型。
2. 文件内容不符合字体文件格式规范。
3. 字体文件大小超过1G。

**处理步骤**

1. 检查并确保传入的文件格式为.ttf、.ttc、.otf。
2. 确认文件内容符合字体文件格式规范，可尝试用其他字体查看工具打开验证。
3. 确认字体文件大小不超过1G。

## 9201062 字体已安装

**错误信息**

Font already installed.

**错误描述**

传入的字体文件已经安装。

**可能原因**

传入的字体已经安装过，字体名称重复。

**处理步骤**

可使用[getSystemFontFullNamesByType()](../apis-arkgraphics2d/js-apis-graphics-text.md#textgetsystemfontfullnamesbytype14)接口查询用户安装的字体列表，卸载已有同名字体，重新安装。

## 9201063 安装字体数量超上限

**错误信息**

Number of installed fonts exceeds the limit.

**错误描述**

已安装的字体文件数量超过最大数量。

**可能原因**

安装的字体文件个数超过最大数量限制。

**处理步骤**

可使用[getSystemFontFullNamesByType()](../apis-arkgraphics2d/js-apis-graphics-text.md#textgetsystemfontfullnamesbytype14)接口查询用户安装的字体列表，卸载不需要的字体文件，再重试。

## 9201064 卸载的字体不存在

**错误信息**

Font to uninstall does not exist.

**错误描述**

要卸载的字体不存在。

**可能原因**

要卸载的字体并未安装或者传入的字体名称不正确。

**处理步骤**

可使用[getSystemFontFullNamesByType()](../apis-arkgraphics2d/js-apis-graphics-text.md#textgetsystemfontfullnamesbytype14)接口查询用户安装的字体列表，检查传入的字体名称是否正确，更正后重试。

## 9201065 DNS缓存不存在

**错误信息**

DNS cache does not exist.

**错误描述**

当清空指定网络的DNS缓存，而该网络当前没有可清除的DNS缓存时，会产生此错误码。

**可能原因**

1. 该网络尚未发生过域名解析，DNS缓存为空。
2. 该网络的DNS缓存已被清除，重复调用清除接口时无缓存可清。

**处理步骤**

1. 该错误不影响网络正常访问，调用方可忽略。
2. 检查传入的netId是否为当前有效网络的ID，netId可以通过获取[NetHandle](../apis-network-kit/js-apis-net-connection.md#nethandle)对象中的netId字段来获得。

## 9201066 系统实况窗通知不允许移除

**错误信息**

The system Live View cannot be deleted.

**错误描述**

调用[applicationManager.removeNotification()](./js-apis-enterprise-applicationManager.md#applicationmanagerremovenotification)删除通知时，目标通知为系统实况窗类型，受管控删除通道保护，不允许移除。

**可能原因**

传入的hashcode指向系统实况窗类型的通知。

**处理步骤**

系统实况窗类型的通知由系统管理，不支持通过本接口移除。

## 9201067 仅用户可删的通知不允许移除

**错误信息**

Only the user can delete this notification.

**错误描述**

调用[applicationManager.removeNotification()](./js-apis-enterprise-applicationManager.md#applicationmanagerremovenotification)删除通知时，目标通知被标记为仅用户可删，受管控删除通道保护，不允许移除。

**可能原因**

通知的发布方将该通知标记为仅允许用户删除。

**处理步骤**

该通知只能由用户手动清除，不支持通过本接口移除。

## 9201068 通知不存在或已失效

**错误信息**

The notification does not exist.

**错误描述**

调用[applicationManager.removeNotification()](./js-apis-enterprise-applicationManager.md#applicationmanagerremovenotification)删除通知时，指定hashcode对应的通知不存在或已失效。

**可能原因**

1. 该通知已被用户或其他应用清除。
2. 传入的hashcode不是通过[EnterpriseAdminExtensionAbility.onNotificationReceived()](./js-apis-EnterpriseAdminExtensionAbility.md#onnotificationreceived)回调获取的有效标识符。

**处理步骤**

确认hashcode取自最近的[EnterpriseAdminExtensionAbility.onNotificationReceived()](./js-apis-EnterpriseAdminExtensionAbility.md#onnotificationreceived)回调。该通知可能已被清除，无需重复删除。

## 9201069 连接AppServiceExtensionAbility失败

**错误信息**

Failed to connect the AppServiceExtensionAbility.

**错误描述**

当跨系统账号连接AppServiceExtensionAbility失败时，会产生此错误码。

**可能原因**

系统内部连接流程执行异常。

**处理步骤**

稍后重试，若仍失败请重启设备后重试。

## 9201070 ability类型不正确

**错误信息**

Incorrect ability type.

**错误描述**

当连接的目标ability类型不是AppServiceExtensionAbility时，会产生此错误码。

**可能原因**

Want中指定的abilityName对应的ability类型不是AppServiceExtensionAbility。

**处理步骤**

检查Want中的abilityName，确保目标ability类型为AppServiceExtensionAbility。

## 9201071 目标ability不可见

**错误信息**

The target ability is invisible.

**错误描述**

当连接的目标ability处于不可见状态时，会产生此错误码。

**可能原因**

目标AppServiceExtensionAbility在module.json5中配置为不可见（visible为false）。

**处理步骤**

检查目标AppServiceExtensionAbility的配置，确保其在module.json5中visible属性设置为true。

## 9201072 无效路径

**错误信息**

Invalid path.

**错误描述**

传入的路径无效。

**可能原因**

传入的路径不符合规范。

**处理步骤**

请检查传入的路径是否符合规范，更正后重试。

## 9201073 无权限访问目标ability

**错误信息**

Permission denied to access the target ability.

**错误描述**

当没有权限访问目标ability时，会产生此错误码。

**可能原因**

目标AppServiceExtensionAbility设置了访问权限限制，调用方不具备所需权限。

**处理步骤**

检查目标AppServiceExtensionAbility的权限配置，确保调用方已获得访问所需的权限。

## 9201074 目标ability未启动时不允许连接

**错误信息**

The target ability has not been started yet.

**错误描述**

当调用方不在目标组件声明的appIdentifierAllowList列表中，且目标ability尚未启动时，不允许连接，会产生此错误码。

**可能原因**

调用方不在目标AppServiceExtensionAbility声明的appIdentifierAllowList列表中，且目标ability未启动。

**处理步骤**

将调用方的appIdentifier添加到目标AppServiceExtensionAbility的appIdentifierAllowList列表中，或确保目标ability已启动后再连接。

## 9201075 目标应用无AppService权限

**错误信息**

The target application does not have the AppService permission.

**错误描述**

当目标应用未申请AppService相关权限时，会产生此错误码。

**可能原因**

目标应用的module.json5中未声明AppService所需的权限。

**处理步骤**

检查目标应用的权限配置，确保已在module.json5中声明AppService所需权限。

## 9201076 隐私空间下不允许跨用户连接AppServiceExtensionAbility

**错误信息**

Cross-user connection to AppServiceExtensionAbility is not allowed in private space.

**错误描述**

在隐私空间场景下跨用户连接AppServiceExtensionAbility时，会产生此错误码。

**可能原因**

当前设备处于隐私空间，系统不允许在隐私空间中进行跨用户连接。

**处理步骤**

避免在隐私空间场景下调用跨系统账号连接接口。

## 9201077 连接不存在

**错误信息**

The connection does not exist.

**错误描述**

当断开连接时传入的connectionId对应的连接不存在时，会产生此错误码。

**可能原因**

1. connectionId无效或已被重复断开。
2. 连接已被系统自动断开。

**处理步骤**

1. 检查connectionId是否为connectAppServiceExtensionAbilityByOsAccount接口返回的有效值。
2. 确保未对同一连接重复调用断开接口。

## 9201078 断开AppServiceExtensionAbility连接失败

**错误信息**

Failed to disconnect the AppServiceExtensionAbility.

**错误描述**

当断开与AppServiceExtensionAbility的连接失败时，会产生此错误码。

**可能原因**

1. 目标AppServiceExtensionAbility已异常退出。
2. 系统内部断开连接流程执行异常。

**处理步骤**

1. 检查目标AppServiceExtensionAbility的运行状态。
2. 稍后重试，若仍失败请重启设备后重试。

## 9201080 网卡不存在

**错误信息**

The network interface does not exist.

**错误描述**

调用网络管理相关接口时，传入的网络接口名称不存在。

**可能原因**

1. 传入的网络接口名称有误。
2. 设备上不存在对应的网络接口。

**处理步骤**

1. 确认传入的网络接口名称正确，可通过[networkManager.getAllNetworkInterfacesSync()](./js-apis-enterprise-networkManager.md#networkmanagergetallnetworkinterfacessync)接口查询当前设备所有激活的有线网络接口名称。
2. 确认设备存在对应的网络接口，可通过[networkManager.getAllNetworkInterfacesSync()](./js-apis-enterprise-networkManager.md#networkmanagergetallnetworkinterfacessync)接口查询，若返回的网络接口名称列表中不包含传入的接口名称，则说明该网口不存在。

## 9201081 应用清单校验失败

**错误信息**

Manifest verification failed.

**错误描述**

调用[bundleManager.installInhouseApp()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstallinhouseapp)安装In-house应用时，传入的安装清单校验失败，会产生此错误码。

**可能原因**

该错误码表示传入的安装清单未通过校验，可能原因如下。

1. 安装清单内容不符合In-house应用描述文件的格式要求，例如不是合法的JSON5对象、缺少安装所需的应用信息。
2. 安装清单中的应用信息与待安装的包体不一致，例如清单中记录的应用包名、版本号与安装包的实际信息不匹配。
3. 安装清单中记录的模块信息与待安装的模块包体不对应，例如模块名称与清单中约定的模块名不一致、清单记录的模块与实际提交的模块不一致。
4. moduleInfos中传入的模块名称与应用包名全部不对应，安装任务按未传入模块包体处理，改从安装清单中的下载链接获取包体；若该下载同时失败，上报的将是下载链接的问题，而非模块名称不匹配。
5. 安装清单与安装包不是同一次发布的产物，例如清单生成后包体被重新构建或重新签名。

**处理步骤**

1. 先根据错误描述信息定位具体校验失败项，再针对性排查。
2. 确认安装清单为按In-house应用描述文件格式组装的合法内容，且安装所需的应用信息完整。
3. 确认清单中记录的应用包名、版本号与待安装安装包内的应用信息一致；待安装应用的包名以清单内部的app.bundleName字段为准。
4. 传入moduleInfos时，确认其中每个模块的名称与清单中约定的模块名一一对应，且各模块包体与清单记录匹配。
5. 已通过moduleInfos传入包体，而错误描述指向安装清单中的下载链接不可用时，优先回查其中的模块名称是否全部不对应，而非排查下载地址。
6. 确认安装清单与安装包来自同一次发布；包体重新构建或重新签名后，需重新组装安装清单再发起安装。

## 9201082 安装包校验失败

**错误信息**

Installation package verification failed.

**错误描述**

调用[bundleManager.installInhouseApp()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstallinhouseapp)安装In-house应用时，安装包校验失败，会产生此错误码。

**可能原因**

该错误码表示待安装包的完整性校验未通过，可能原因如下。

1. 安装包文件损坏或内容不完整，例如从企业分发源下载或拷贝过程中被截断。
2. 安装包与安装清单中记录的校验信息不一致，例如清单生成后包体被替换、重新构建或重新签名。
3. 通过moduleInfos传入的模块包体与安装包不属于同一应用，或模块包体本身不完整。

**处理步骤**

1. 先根据错误描述信息定位校验失败的具体对象，再针对性排查。
2. 从企业分发源重新获取安装包及各模块包体，确认文件完整、未被截断或改写。
3. 核对本地包体的摘要值与安装清单中记录的校验信息是否一致，不一致时以清单所对应版本的包体为准。
4. 确认安装包与各模块包体来自同一次构建发布，避免混用不同版本或不同渠道的产物。
5. 包体发生变更后，重新组装安装清单并同步更新其中的校验信息，再发起安装。

## 9201083 安装包分发类型校验失败

**错误信息**

Failed to verify the installation package distribution type.

**错误描述**

调用[bundleManager.installInhouseApp()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstallinhouseapp)安装In-house应用时，安装包的分发类型校验失败，会产生此错误码。

**可能原因**

该错误码表示安装包的分发类型与In-house应用的分发方式不匹配，可能原因如下。

1. 安装包Profile签名文件中的分发类型不是In-house应用对应的分发类型，例如使用了其他分发渠道签名的安装包。
2. 安装包未按In-house方式完成签名，与安装清单中约定的分发形态不一致。
3. 传入的包体与安装清单中记录的应用不是同一个应用，混用了其他分发渠道的安装包。

**处理步骤**

1. 确认待安装的包体是企业按In-house方式分发、且Profile签名文件中的分发类型与该分发方式匹配的安装包。
2. 确认传入的包体与安装清单中记录的是同一应用，未混用来自其他分发渠道的包体。
3. 若包体来自其他分发渠道，请改用In-house分发渠道产出的安装包后重新发起安装。

## 9201084 安装任务创建失败

**错误信息**

Failed to create the installation task.

**错误描述**

调用[bundleManager.installInhouseApp()](./js-apis-enterprise-bundleManager.md#bundlemanagerinstallinhouseapp)安装In-house应用时，已存在相同的安装任务，或设备上已存在相同或更高版本的应用，会产生此错误码。

**可能原因**

该错误码表示安装任务创建失败，可能原因如下。

1. 同一应用的安装任务正在执行中，前一个任务尚未结束，新的安装请求被拒绝。
2. 设备上已安装相同版本的应用。
3. 设备上已安装更高版本的应用，待安装版本低于设备上的现有版本。
4. 短时间内对同一应用重复发起安装调用，多个请求相互冲突。

**处理步骤**

1. 先根据错误描述信息区分是安装任务重复还是版本不满足，再针对性处理。
2. 安装任务重复时，等待已存在的安装任务执行完成，收到[EnterpriseAdminExtensionAbility.onInhouseAppInstallResult()](./js-apis-EnterpriseAdminExtensionAbility.md#oninhouseappinstallresult)回调后再重新发起安装。
3. 版本不满足时，确认待安装应用的版本号高于设备上已安装的版本；确需安装低版本时，先卸载设备上已安装的应用再发起安装。
4. 避免对同一应用并发发起多次安装调用，应待上一次安装结果回调返回后再提交下一次安装。

## 9201085 目标账号约束导致安装应用失败

**错误信息**

Failed to install the HAP due to target account constraints.

**错误描述**

调用安装接口时，若传入的目标账号（accountId）存在应用安装限制，导致无法在该账号下安装应用，则产生此错误码。

**可能原因**

目标账号可能处于维修模式，该模式下禁止安装应用。

**处理步骤**

<!--RP5-->检查目标账号是否处于维修模式。<!--RP5End-->

## 9201086 主屏幕无法设置扩展策略

**错误信息**

Cannot set the extension policy on the main screen.

**错误描述**

设置扩展屏显示模式时，如果screenId为主屏ID或设备未连接扩展屏，会产生此错误码。

**可能原因**

1. 传入的screenId为主屏ID。
2. 设备未连接扩展屏。

**处理步骤**

1. 检查screenId是否为有效的扩展屏ID，主屏ID不支持设置扩展策略。
2. 确认设备已连接扩展屏后重试。

## 9201087 屏幕不存在

**错误信息**

Screen does not exist.

**错误描述**

设置扩展屏显示模式时，如果传入的screenId对应的屏幕不存在，会产生此错误码。

**可能原因**

screenId对应的屏幕不存在或已断开连接。

**处理步骤**

1. 通过[getAllDisplays()](../apis-arkui/js-apis-display.md#displaygetalldisplays9)获取当前有效的屏幕ID。
2. 使用有效的扩展屏ID重试。

## 9201088 虚拟服务未启动

**错误信息**

The virtual machine has not been started.

**错误描述**

设备上的虚拟服务未启动，会产生此错误码。

**可能原因**

虚拟服务尚未启动，无法执行应用安装任务。

**处理步骤**

先启动虚拟服务，再重新调用接口发起应用安装。

## 9201089 安装包数量超过上限

**错误信息**

The number of installation packages exceeds the upper limit.

**错误描述**

安装应用时，单次传入的应用安装包文件路径数量超过上限，会产生此错误码。

**可能原因**

应用安装包文件路径数组长度超过上限。

**处理步骤**

减少单次调用传入的安装包文件数量，确保应用安装包文件路径数组长度不超过上限。

## 9201090 指定的USB设备不存在

**错误信息**

The specified USB device does not exist.

**错误描述**

设置USB设备状态时，传入的busNum和devAddress所标识的USB设备当前不存在，会产生此错误码。

**可能原因**

1. 传入的busNum或devAddress有误。
2. 目标USB设备已拔出或未连接。

**处理步骤**

1. 通过[usbManager.getUsbDeviceInfos](./js-apis-enterprise-usbManager.md#usbmanagergetusbdeviceinfos)查询当前已连接的USB设备，或在[EnterpriseAdminExtensionAbility.onUsbDeviceAdded](./js-apis-EnterpriseAdminExtensionAbility.md#onusbdeviceadded)回调中获取新插入设备的信息，确认busNum和devAddress。
2. 确认目标USB设备已连接后，使用正确的busNum和devAddress重试。
