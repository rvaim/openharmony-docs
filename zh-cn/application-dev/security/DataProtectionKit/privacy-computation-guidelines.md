# 隐私计算简介
<!--Kit: Data Protection Kit-->
<!--Subsystem: Security-->
<!--Owner: @xling_feng_qing-->
<!--Designer: @Pawn_loading-->
<!--Tester: @nacyli-->
<!--Adviser: @zengyawen-->

## 介绍

从API版本26.0.1开始，提供隐私保护的数据比对与检索能力，包括隐私目标生成、隐私搜索、搜索结果检索。在不向对方透露原始数据与数据集内容的前提下，判断目标元素是否存在于对方数据集中，或检索匹配元素的附加值。

隐私计算支持两类协议：

- **PSI协议**（隐私集合求交，Private Set Intersection）：判断目标元素是否存在于数据集中，而不显示元素或数据集内容。
- **PIR协议**（隐私信息检索，Private Information Retrieval）：用于检索与数据集中匹配的键，而不显示键或检索到的值。

一次完整的隐私计算包含三个步骤：

1. 发起端调用[genPrivacyTarget()](../../reference/apis-data-protection-kit/js-apis-privacyComputation.md#privacycomputationgenprivacytarget)生成隐私目标（目标元素的加密表示）。
2. 响应端调用[privacySearch()](../../reference/apis-data-protection-kit/js-apis-privacyComputation.md#privacycomputationprivacysearch)，根据隐私目标在数据集上执行隐私搜索，返回结果密文。
3. 发起端调用[getSearchResult()](../../reference/apis-data-protection-kit/js-apis-privacyComputation.md#privacycomputationgetsearchresult)解密结果密文，得到是否命中；使用PIR协议且命中时，还可得到匹配元素的附加值。

本功能面向即时场景，建议在同一次业务流程内完成上述三个步骤，不建议将隐私目标或结果密文长时间保存或延迟使用。具体的协议开发步骤，参见[使用PSI协议进行隐私集合求交](privacy-computation-psi.md)和[使用PIR协议进行隐私信息检索](privacy-computation-pir.md)。

## 使用限制

使用隐私计算功能时，系统优先使用发起端应用的appIdentifier作为密钥派生材料（以下简称派生材料）；仅当appIdentifier为空时，使用appId作为备用派生材料。

从调用genPrivacyTarget()生成隐私目标，到调用getSearchResult()解密搜索结果，发起端必须始终为同一设备、同一用户下的同一应用实例，且实际用于密钥派生的应用标识（appIdentifier或appId）必须保持不变。不支持以下场景：

- 生成隐私目标时appIdentifier为空，系统使用appId派生密钥；解密搜索结果时appIdentifier变为非空，派生材料切换为appIdentifier。
- 生成隐私目标时appIdentifier非空；解密搜索结果时appIdentifier变为空，派生材料切换为appId。
- 在生成隐私目标与解密搜索结果之间，实际用于密钥派生的appIdentifier发生变化；或appIdentifier持续为空时，实际用于密钥派生的appId发生变化。

出现上述任一情况，将无法恢复原密钥，不能保证搜索结果正确。发生变化后，应重新调用genPrivacyTarget()生成隐私目标，由响应端重新执行privacySearch()，再调用getSearchResult()获取结果。不应继续使用变化前生成的隐私目标及其搜索结果。如果appIdentifier持续非空且保持不变，仅appId发生变化不影响密钥派生。

## 基本概念

在开发隐私计算相关功能前，开发者需要先了解以下基本概念。

- **隐私目标**

  发起端对目标元素处理后生成的加密表示，可发送给响应端用于隐私搜索，不会泄露目标元素的原始数据。

- **隐私搜索**

  响应端在密文域上根据隐私目标对数据集执行的搜索操作，返回结果密文，搜索过程不暴露目标与数据集内容。

- **结果密文**

  隐私搜索生成的密文，需由发起端通过getSearchResult解密后才能得到最终匹配结果。

- **数据集大小**

  单个结果密文可以包含的比较次数，结果密文总数由⌈elements.size/dataSetSize⌉决定。根据隐私搜索中元素的数量与每个结果密文可接受的大小选择合适的取值。

## 环境要求
 
在使用隐私计算能力前，请确保满足以下环境要求：
 
- 设备：OpenHarmony API版本26.0.1及其以上的设备。
- 系统能力：设备需支持SystemCapability.Security.Asset，可使用[canIUse()](../../reference/common/js-apis-syscap.md#caniuse)判断该SysCap是否可调用。
