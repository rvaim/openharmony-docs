---
kits: ["Media Library Kit / 媒体文件管理服务"]
description: "介绍合一动态照片能力，包括判断、加载、拆分、合并、保存合一动态照片及获取视频偏移量，便于动态照片的传输、备份、播放和编辑合成。"
keywords: [合一动态照片, Single File Moving Photo, 动态照片合并, 动态照片拆分, 合一动态照片保存, isSingleFileMovingPhoto, loadSingleFileMovingPhoto, getVideoOffset, 视频偏移量, 动态照片传输]
doctype: guide
status: active
---

# 使用合一动态照片
<!--Kit: Media Library Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @yixiaoff-->
<!--Designer: @liweilu1-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->

从API版本26.1.0开始，支持合一动态照片能力，包括合一动态照片的判断、加载、拆分、合并、保存以及视频偏移量获取。

动态照片是一种结合了图片和视频的照片形式，可以显示一小段时间的动态画面和声音。媒体库中的动态照片以图片和视频两个文件的形式保存，通过资产URI关联二者，称为双文件动态照片。

合一动态照片（Single File Moving Photo）是将图片和视频封装在同一个文件中形成的动态照片文件。文件由图片数据和视频数据依次拼接而成，视频数据位于图片数据之后，因此只要知道图片数据的长度（即视频数据的起始偏移量），就可以从文件中分别解析出图片和视频。

与双文件动态照片相比，合一动态照片有以下特点：

- **单文件存储**：一次读写即可完成图片和视频的搬运，不会出现图片和视频分离或错配的情况。
- **便于传输与分享**：可直接通过文件通道、网络请求等通用文件能力上传、下载和转发，无需额外维护图片与视频的对应关系。
- **可拆分与合并**：既能拆分为图片和视频分别处理，也能将图片和视频重新封装为合一动态照片。
- **可播放**：可加载为[MovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MovingPhoto.md)对象，用于播放和读取图片、视频内容。

合一动态照片支持的图片格式为JPEG（jpg/jpeg）或HEIF（heic/heif），视频格式为MP4。

## 场景介绍

- **动态照片分享与传输**：社交、即时通信类应用需要将动态照片上传到服务端或转发给其他用户时，使用合一动态照片可以按普通文件上传，避免分别传输图片和视频带来的同步问题。
- **动态照片备份与迁移**：将动态照片导出为单个文件保存到应用沙箱或外部存储，便于用户备份、迁移和恢复。
- **动态照片播放**：将本地合一动态照片加载为MovingPhoto对象，配合[MovingPhotoView](movingphotoview-guidelines.md)播放动态效果。
- **动态照片编辑与合成**：拆分合一动态照片，对图片或视频单独进行处理（如裁剪、转码、添加水印）后，再合并为新的合一动态照片。
- **动态照片保存**：将应用沙箱中的合一动态照片文件通过安全控件保存到媒体库，生成可在相册中查看和管理的动态照片资产。
- **自定义文件解析**：需要读取合一动态照片文件中视频数据时，通过视频偏移量定位视频数据的起始位置。

## 接口说明

| 接口 | 说明 |
| ---- | ---- |
| [isSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#issinglefilemovingphoto) | 判断指定URI对应的资产是否为合一动态照片。 |
| [loadSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetManager.md#loadsinglefilemovingphoto) | 加载合一动态照片，将其转换为MovingPhoto对象。 |
| [unpackingSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#unpackingsinglefilemovingphoto) | 将合一动态照片拆分为一个图片和一个视频。 |
| [packingSingleFileMovingPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#packingsinglefilemovingphoto) | 将一个图片和一个视频合并为合一动态照片。 |
| [getVideoOffset](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-SingleFileMovingPhotoUtil.md#getvideooffset) | 获取视频在合一动态照片中的偏移量。 |
| [MediaAssetChangeRequest.addResource](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetChangeRequest.md#addresource11) | 指定资产变更请求的资源内容，传入`PRIVATE_MOVING_PHOTO_RESOURCE`类型可保存合一动态照片。 |

## 开发步骤

对于来源不确定的文件（如从网络下载或从其他应用接收的文件），加载、拆分合一动态照片以及获取视频偏移量前，必须先调用isSingleFileMovingPhoto()判断其是否为合一动态照片；返回false时按普通图片处理，不应调用上述三个接口，否则会触发23800109（Incorrect file format）等错误码。

各步骤的前置关系如下：

| 步骤 | 前置步骤 |
| ---- | -------- |
| 判断是否为合一动态照片 | 无。 |
| 加载合一动态照片 | 判断是否为合一动态照片。 |
| 拆分合一动态照片 | 判断是否为合一动态照片。 |
| 合并生成合一动态照片 | 无，输入为独立的图片与视频。 |
| 获取视频偏移量 | 判断是否为合一动态照片。 |
| 保存合一动态照片 | 无，输入为应用沙箱中的合一动态照片文件，需通过安全控件获取临时写权限。 |

下文的加载、拆分与获取视频偏移量示例，均在函数入口处调用isSingleFileMovingPhoto()完成该前置校验。

### 判断是否为合一动态照片

对于来源不确定的文件（如从网络下载或从其他应用接收的文件），可先调用isSingleFileMovingPhoto()判断指定URI对应的资产是否为合一动态照片，再决定后续处理方式。加载、拆分合一动态照片以及获取视频偏移量前，均需先执行本步骤。

<!-- @[Is_Single_File_Moving_Photo_Sample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/MediaLibraryKit/SingleFileMovingPhotoSample/entry/src/main/ets/pages/Scene1.ets) -->

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { SingleFileTestPaths, SingleFileTestUtil } from '../common/SingleFileTestUtil';

// ...

function example(context: common.UIAbilityContext, singleFileUri: string): string {
  let result: string = '';
  try {
    let paths: SingleFileTestPaths = SingleFileTestUtil.getTestPaths(context);

    let isSingleFile: boolean =
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(singleFileUri);
    console.info(`isSingleFileMovingPhoto: ${isSingleFile}`);
    result += `[case 1] uri: ${singleFileUri}\n`;
    result += ` isSingleFileMovingPhoto = ${isSingleFile}, expect true\n`;

    let isCommonImage: boolean =
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(paths.imageUri);
    result += `[case 2] uri: ${paths.imageUri}\n`;
    result += ` isSingleFileMovingPhoto = ${isCommonImage}, expect false\n`;

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto('');
      result += '[case 3] invalid uri: no error returned\n';
    } catch (error) {
      result += `[case 3] invalid uri: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800151\n';
    }

    result += `\n${isSingleFile && !isCommonImage ? 'PASS' : 'FAIL'}: isSingleFileMovingPhoto`;
  } catch (error) {
    result = `isSingleFileMovingPhoto failed, ${SingleFileTestUtil.formatError(error as Error)}`;
    console.error(result);
  }
  return result;
}
```

### 加载合一动态照片

前置步骤：调用isSingleFileMovingPhoto()确认URI对应的资产为合一动态照片（返回true），再调用loadSingleFileMovingPhoto()加载，将其转换为MovingPhoto对象。

获取到MovingPhoto对象后，可用于播放，或通过MovingPhoto.requestContent()读取图片和视频内容，具体请参考[读取动态照片资源](photoAccessHelper-movingphoto.md#读取动态照片资源)；播放方式请参考[使用MovingPhotoView播放动态照片](movingphotoview-guidelines.md)。

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';

function loadSingleFileMovingPhoto(uri: string): photoAccessHelper.MovingPhoto | undefined {
  try {
    // 前置步骤：加载前判断uri对应的资产是否为合一动态照片。
    if (!photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(uri)) {
      console.error('The uri is not a single file moving photo, skip loading.');
      return undefined;
    }
    let movingPhoto: photoAccessHelper.MovingPhoto =
      photoAccessHelper.MediaAssetManager.loadSingleFileMovingPhoto(uri);
    console.info(`Succeeded in loading single file moving photo, uri: ${movingPhoto.getUri()}`);
    return movingPhoto;
  } catch (err) {
    console.error(`Failed to load single file moving photo. Code: ${err.code}, message: ${err.message}`);
    return undefined;
  }
}
```

### 拆分合一动态照片

前置步骤：调用isSingleFileMovingPhoto()确认URI对应的资产为合一动态照片（返回true），再调用unpackingSingleFileMovingPhoto()将其拆分为一个图片和一个视频，返回包含拆分后生成的图片路径和视频路径的数组，适用于需要对图片或视频单独处理的场景。

<!-- @[Unpacking_Single_File_Moving_Photo_Sample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/MediaLibraryKit/SingleFileMovingPhotoSample/entry/src/main/ets/pages/Scene2.ets) -->

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { SingleFileTestPaths, SingleFileTestUtil } from '../common/SingleFileTestUtil';

// ...

function example(context: common.UIAbilityContext, singleFileUri: string): string {
  let result: string = '';
  try {
    let paths: SingleFileTestPaths = SingleFileTestUtil.getTestPaths(context);

    let isSingleFile: boolean =
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(singleFileUri);
    console.info(`isSingleFileMovingPhoto: ${isSingleFile}`);
    result += `isSingleFileMovingPhoto = ${isSingleFile}\n`;
    if (!isSingleFile) {
      result += 'Skip unpacking: the uri is not a single file moving photo.\n';
      result += '\nFAIL: unpackingSingleFileMovingPhoto';
      return result;
    }

    let output: string[] = photoAccessHelper.SingleFileMovingPhotoUtil.unpackingSingleFileMovingPhoto(
      singleFileUri, paths.imageFolderUri, paths.videoFolderUri);
    console.info(`unpackingSingleFileMovingPhoto result: ${JSON.stringify(output)}`);
    result += `[case 1] result: ${JSON.stringify(output)}\n`;
    result += ` result length = ${output.length}, expect 2\n`;
    if (output.length >= 2) {
      result += ` image: ${SingleFileTestUtil.describeFile(output[0])}\n`;
      result += ` video: ${SingleFileTestUtil.describeFile(output[1])}\n`;
    }

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.unpackingSingleFileMovingPhoto(
        paths.imageUri, paths.imageFolderUri, paths.videoFolderUri);
      result += '[case 2] common jpeg: no error returned\n';
    } catch (error) {
      result += `[case 2] common jpeg: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800109\n';
    }

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.unpackingSingleFileMovingPhoto(
        '', paths.imageFolderUri, paths.videoFolderUri);
      result += '[case 3] empty uri: no error returned\n';
    } catch (error) {
      result += `[case 3] empty uri: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800151\n';
    }

    result += `\n${output.length === 2 ? 'PASS' : 'FAIL'}: unpackingSingleFileMovingPhoto`;
  } catch (error) {
    result = `unpackingSingleFileMovingPhoto failed, ${SingleFileTestUtil.formatError(error as Error)}`;
    console.error(result);
  }
  return result;
}
```

### 合并生成合一动态照片

调用packingSingleFileMovingPhoto()将一个图片和一个视频合并为合一动态照片，返回生成的合一动态照片路径，可用于将编辑后的内容重新封装，或生成用于分享的单文件动态照片。该步骤的输入为独立的图片与视频，不需要执行isSingleFileMovingPhoto()前置判断。

<!-- @[Packing_Single_File_Moving_Photo_Sample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/MediaLibraryKit/SingleFileMovingPhotoSample/entry/src/main/ets/pages/Scene3.ets) -->

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { SingleFileTestPaths, SingleFileTestUtil } from '../common/SingleFileTestUtil';

// ...

function example(context: common.UIAbilityContext): string {
  let result: string = '';
  try {
    let paths: SingleFileTestPaths = SingleFileTestUtil.getTestPaths(context);

    let output: string = photoAccessHelper.SingleFileMovingPhotoUtil.packingSingleFileMovingPhoto(
      paths.imageUri, paths.videoUri, paths.outputFolderUri);
    console.info(`packingSingleFileMovingPhoto result: ${output}`);
    result += `[case 1] result: ${output}\n`;
    result += ` generated file: ${SingleFileTestUtil.describeFile(output)}\n`;
    result += ` source image: ${SingleFileTestUtil.describeFile(paths.imagePath)}\n`;
    result += ` source video: ${SingleFileTestUtil.describeFile(paths.videoPath)}\n`;

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.packingSingleFileMovingPhoto(
        paths.imageUri, paths.imageUri, paths.outputFolderUri);
      result += '[case 2] unsupported video format: no error returned\n';
    } catch (error) {
      result += `[case 2] unsupported video format: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800151\n';
    }

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.packingSingleFileMovingPhoto(
        paths.imageUri, paths.videoUri, '');
      result += '[case 3] empty output folder: no error returned\n';
    } catch (error) {
      result += `[case 3] empty output folder: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800151\n';
    }

    result += `\n${output.length > 0 ? 'PASS' : 'FAIL'}: packingSingleFileMovingPhoto`;
  } catch (error) {
    result = `packingSingleFileMovingPhoto failed, ${SingleFileTestUtil.formatError(error as Error)}`;
    console.error(result);
  }
  return result;
}
```

### 获取视频偏移量

前置步骤：调用isSingleFileMovingPhoto()确认URI对应的资产为合一动态照片（返回true），再调用getVideoOffset()获取视频在合一动态照片中的偏移量，单位为字节（Byte）。当应用需要自行解析文件、直接读取视频数据时，可从该偏移量开始读取。

<!-- @[Get_Video_Offset_Sample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/MediaLibraryKit/SingleFileMovingPhotoSample/entry/src/main/ets/pages/Scene4.ets) -->

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { SingleFileTestPaths, SingleFileTestUtil } from '../common/SingleFileTestUtil';

// ...

function example(context: common.UIAbilityContext, singleFileUri: string): string {
  let result: string = '';
  try {
    let paths: SingleFileTestPaths = SingleFileTestUtil.getTestPaths(context);

    let isSingleFile: boolean =
      photoAccessHelper.SingleFileMovingPhotoUtil.isSingleFileMovingPhoto(singleFileUri);
    console.info(`isSingleFileMovingPhoto: ${isSingleFile}`);
    result += `isSingleFileMovingPhoto = ${isSingleFile}\n`;
    if (!isSingleFile) {
      result += 'Skip reading video offset: the uri is not a single file moving photo.\n';
      result += '\nFAIL: getVideoOffset';
      return result;
    }

    let offset: number = photoAccessHelper.SingleFileMovingPhotoUtil.getVideoOffset(singleFileUri);
    console.info(`getVideoOffset: ${offset}`);
    result += `[case 1] getVideoOffset = ${offset} bytes\n`;
    result += ` single file: ${SingleFileTestUtil.describeFile(singleFileUri)}\n`;
    result += ` source image: ${SingleFileTestUtil.describeFile(paths.imagePath)}\n`;

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.getVideoOffset(paths.imageUri);
      result += '[case 2] common jpeg: no error returned\n';
    } catch (error) {
      result += `[case 2] common jpeg: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800109\n';
    }

    try {
      photoAccessHelper.SingleFileMovingPhotoUtil.getVideoOffset('');
      result += '[case 3] empty uri: no error returned\n';
    } catch (error) {
      result += `[case 3] empty uri: ${SingleFileTestUtil.formatError(error as Error)}, ` +
        'expect code 23800151\n';
    }

    result += `\n${offset > 0 ? 'PASS' : 'FAIL'}: getVideoOffset`;
  } catch (error) {
    result = `getVideoOffset failed, ${SingleFileTestUtil.formatError(error as Error)}`;
    console.error(result);
  }
  return result;
}
```

### 保存合一动态照片

应用沙箱中的合一动态照片文件可通过[SaveButton](../../reference/apis-arkui/arkui-ts/ts-security-components-savebutton.md)安全控件获取临时写权限后保存到媒体库。使用[MediaAssetChangeRequest.createAssetRequest()](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetChangeRequest.md#createassetrequest11)创建资产变更请求，通过[MediaAssetChangeRequest.addResource()](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetChangeRequest.md#addresource11)传入`PRIVATE_MOVING_PHOTO_RESOURCE`资源类型并指定合一动态照片文件的fileUri，最后调用[PhotoAccessHelper.applyChanges()](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-PhotoAccessHelper.md#applychanges11)提交变更，即可在媒体库中创建合一动态照片资产。该步骤无需申请`ohos.permission.WRITE_IMAGEVIDEO`权限。

<!-- @[Save_Single_File_Moving_Photo_Sample](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/MediaLibraryKit/SingleFileMovingPhotoSample/entry/src/main/ets/pages/Scene5.ets) -->

```TypeScript
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';
import { SingleFileTestPaths, SingleFileTestUtil } from '../common/SingleFileTestUtil';

// ...

async function example(context: common.UIAbilityContext, singleFileUri: string): Promise<string> {
  try {
    let phAccessHelper: photoAccessHelper.PhotoAccessHelper =
      photoAccessHelper.getPhotoAccessHelper(context);
    let assetChangeRequest: photoAccessHelper.MediaAssetChangeRequest =
      photoAccessHelper.MediaAssetChangeRequest.createAssetRequest(context,
        photoAccessHelper.PhotoType.IMAGE, 'jpg', {
          title: 'single_file_moving_photo'
        });

    assetChangeRequest.addResource(photoAccessHelper.ResourceType.PRIVATE_MOVING_PHOTO_RESOURCE,
      singleFileUri);

    await phAccessHelper.applyChanges(assetChangeRequest);

    let assetUri: string = assetChangeRequest.getAsset().uri;
    console.info(`create single file moving photo asset successfully, uri: ${assetUri}`);
    return `addResource(PRIVATE_MOVING_PHOTO_RESOURCE) succeeded.\n` +
      `  fileUri: ${singleFileUri}\n  asset uri: ${assetUri}\n\n` +
      'PASS: applyChanges with PRIVATE_MOVING_PHOTO_RESOURCE';
  } catch (error) {
    let message =
      `create single file moving photo asset failed, ${SingleFileTestUtil.formatError(error as Error)}`;
    console.error(message);
    return message;
  }
}
```
