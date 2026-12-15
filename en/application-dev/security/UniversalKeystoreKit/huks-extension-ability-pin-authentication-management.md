# PIN Access Control

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=02ff7918f78125b53d07b099c17b1e93ea0e417c translatedAt=2026-12-11T07:53:20.323Z pushedAt=2026-12-11T08:10:00.346Z nl=1 -->

A PIN (Personal Identification Number) is a security access credential in the Key Management Extension. The service implementer can adopt a two-factor authentication mode of "credential + PIN": the user must possess both a valid credential (such as a physical device or a virtual service session) and the correct PIN to access the key material within the service.

The PIN provides the following functions:

1. Brute-force protection: After a certain number of consecutive incorrect entries (depending on the Key Management Extension implementation), the PIN is automatically locked. The remaining retry count can be queried through the retryCount field in the return value of [onAuthUkeyPin()](../../reference/apis-universal-keystore-kit/js-apis-CryptoExtensionAbility.md#onauthukeypin).

2. Hardware-level security: PIN verification is completed within the Key Management Extension, and sensitive information does not leave the service.

The Key Management Extension uses resourceId to identify resources. After an ecosystem application opens a resource, if the application needs to perform a signing operation on the private key corresponding to the resourceId, it must verify the PIN first.

## PIN Authentication Status Management

HUKS provides the following PIN authentication status management capabilities:

- **Querying the authentication status**: Starting from API version 22, you can call [getUkeyPinAuthState()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptogetukeypinauthstate) to query the current PIN authentication status.

- **Clearing the authentication status**: Since API version 26.0.0, you can use [clearUkeyPinAuthState()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptoclearukeypinauthstate) to clear the PIN authentication status of a specified resource.
<!--Del-->
      
- **PIN authentication**: Starting from API version 22, you can call [authUkeyPin()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto-sys.md#huksexternalcryptoauthukeypin) to initiate a PIN verification request.
<!--DelEnd-->

> **NOTE**
>
> HUKS provides the PIN authentication and authentication status query capabilities. Before PIN authentication, you can query the authentication status. If PIN authentication is required, the [certificate management capability](../DeviceCertificateKit/certManager-overview.md) needs to be started to complete the PIN authentication.

## Query Authentication Status

Starting from API version 22, an application can query whether the PIN authentication has passed through the corresponding API.

### How to Develop

**ArkTS API**

1. Obtain the resourceId through the [Get Resource ID](huks-extension-ability-general-operation.md#obtaining-resource-id) operation, and pass the resourceId to open the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

2. Call the query authentication status API [getUkeyPinAuthState()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptogetukeypinauthstate) to query the PIN authentication status.

3. After the operation is executed, close the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

**C++ API**

1. Link the dynamic libraries in the CMake script:
   ```txt
   target_link_libraries(entry PUBLIC libhuks_ndk.z.so libhuks_external_crypto.z.so)
   ```

2. Obtain the resourceId through the certificate management approach in [Get Resource ID](huks-extension-ability-general-operation.md#obtaining-resource-id), and pass the resourceId to open the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

3. Initialize the parameter set: Construct the parameter set **paramSet** by using [OH_Huks_InitExternalCryptoParamSet()](../../reference/apis-universal-keystore-kit/capi-native-huks-external-crypto-api-h.md#oh_huks_initexternalcryptoparamset), [OH_Huks_AddExternalCryptoParams()](../../reference/apis-universal-keystore-kit/capi-native-huks-external-crypto-api-h.md#oh_huks_addexternalcryptoparams), and [OH_Huks_BuildExternalCryptoParamSet()](../../reference/apis-universal-keystore-kit/capi-native-huks-external-crypto-api-h.md#oh_huks_buildexternalcryptoparamset).

4. Call [OH_Huks_GetUkeyPinAuthState()](../../reference/apis-universal-keystore-kit/capi-native-huks-external-crypto-api-h.md#oh_huks_getukeypinauthstate) to obtain the PIN authentication status.

5. Call [OH_Huks_FreeExternalCryptoParamSet()](../../reference/apis-universal-keystore-kit/capi-native-huks-external-crypto-api-h.md#oh_huks_freeexternalcryptoparamset) to release the parameter set resource.

6. After the operation is complete, close the resource. For details, see [open and close resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

### Development Cases

**ArkTS API**

<!-- @[query_auth_state_arkts](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/UniversalKeystoreKit/UkeyExtension/entry/src/main/ets/pages/QueryAuthState.ets) -->

``` TypeScript
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function getUkeyPinAuthState(): Promise<huksExternalCrypto.HuksExternalPinAuthState> {
  let ret: huksExternalCrypto.HuksExternalPinAuthState =
    huksExternalCrypto.HuksExternalPinAuthState.HUKS_EXT_CRYPTO_PIN_NO_AUTH;
  try {
    /* 1. Construct parameters for querying the PIN status. */
    const testResourceId = JSON.stringify({
      providerName: 'testProviderName',
      bundleName: 'com.example.cryptoapplication',
      abilityName: 'CryptoExtension',
      index: {
        key: 'testKey'
      } as ESObject
    });
    const extProperties: huksExternalCrypto.HuksExternalCryptoParam[] = [];

    /* 2. Call getUkeyPinAuthState. */
    await huksExternalCrypto.getUkeyPinAuthState(testResourceId, extProperties)
      .then((data) => {
        ret = data;
        console.info(`promise: getUkeyPinAuthState success , data : ${data}`);
      }).catch((error: BusinessError) => {
        console.error(`promise: getUkeyPinAuthState failed, errCode : ${error.code}, errMsg : ${error.message}`);
      });
  } catch (error) {
    console.error('promise: getUkeyPinAuthState input arg invalid.');
  }
  return ret;
}

async function testGetUkeyPinAuthState() {
  let ret: huksExternalCrypto.HuksExternalPinAuthState = await getUkeyPinAuthState();
  if (ret != huksExternalCrypto.HuksExternalPinAuthState.HUKS_EXT_CRYPTO_PIN_AUTH_SUCCEEDED) {
    console.error('getUkeyPinAuthState failed.');
    return;
  }

  console.info('getUkeyPinAuthState success.');
}
```

**C++ API**

<!-- @[query_auth_state_cpp](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/UniversalKeystoreKit/UkeyExtension/entry/src/main/cpp/napi_init.cpp) -->

``` C++
static const char *QUERY_RESOURCE_ID =
    "{\"providerName\":\"testProviderName\","
    "\"abilityName\":\"CryptoExtension\","
    "\"bundleName\":\"com.example.cryptoapplication\","
    "\"index\":{\"key\":\"testKey\"}}";

static struct OH_Huks_ExternalCryptoParam g_getPinStateParamsTest[] = {};

static napi_value GetUkeyPinAuthState(napi_env env, napi_callback_info info)
{
    struct OH_Huks_Blob g_resourceId = {
        (uint32_t)strlen(QUERY_RESOURCE_ID),
        (uint8_t *)QUERY_RESOURCE_ID
    };
    struct OH_Huks_ExternalCryptoParamSet *pinStateParamSet = nullptr;
    OH_Huks_ExternalPinAuthState authState = OH_HUKS_EXT_CRYPTO_PIN_NO_AUTH;
    OH_Huks_Result ohResult;
    do {
        ohResult = OH_Huks_InitExternalCryptoParamSet(&pinStateParamSet);
        if (ohResult.errorCode != OH_HUKS_SUCCESS) {
            break;
        }
        ohResult = OH_Huks_AddExternalCryptoParams(pinStateParamSet, g_getPinStateParamsTest,
            sizeof(g_getPinStateParamsTest) / sizeof(OH_Huks_ExternalCryptoParam));
        if (ohResult.errorCode != OH_HUKS_SUCCESS) {
            break;
        }
        ohResult = OH_Huks_BuildExternalCryptoParamSet(&pinStateParamSet);
        if (ohResult.errorCode != OH_HUKS_SUCCESS) {
            break;
        }
        ohResult = OH_Huks_GetUkeyPinAuthState(&g_resourceId, pinStateParamSet, &authState);
        if (ohResult.errorCode != OH_HUKS_SUCCESS) {
            break;
        }
    } while (0);
    OH_Huks_FreeExternalCryptoParamSet(&pinStateParamSet);

    napi_value ret;
    napi_create_int32(env, ohResult.errorCode, &ret);
    return ret;
}
```

## Clear Authentication Status

Starting from API version 26.0.0, after a key operation is completed or when the authentication status needs to be reset, an application can call the corresponding API to clear the specified resource's PIN authentication status.

### When to Use

The PIN authentication status may need to be cleared in the following scenarios:

- After a key operation is complete, the authentication status is proactively cleared to avoid residual authentication status.
- Clear the authentication status when the application exits or the user is switched.
- Reset the authentication status when it is abnormal.

### How to Develop

1. Obtain the resourceId through the [Get Resource ID](huks-extension-ability-general-operation.md#obtaining-resource-id) operation, and pass this resourceId to open the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

2. Call [clearUkeyPinAuthState()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptoclearukeypinauthstate) to clear the PIN authentication status.

3. After the operation is complete, close the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

### Development Cases

<!-- @[clear_pin_auth_state_arkts](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/UniversalKeystoreKit/UkeyExtension/entry/src/main/ets/pages/ClearPinAuthState.ets) -->

``` TypeScript
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

// Clear the PIN authentication status.
async function clearUkeyPinAuthState(resourceId: string): Promise<void> {
  try {
    await huksExternalCrypto.clearUkeyPinAuthState(resourceId)
      .then(() => {
        console.info('promise: clearUkeyPinAuthState success.');
      }).catch((error: BusinessError) => {
        console.error(`promise: clearUkeyPinAuthState failed, errCode : ${error.code}, errMsg : ${error.message}`);
      });
  } catch (error) {
    console.error('promise: clearUkeyPinAuthState input arg invalid.');
  }
}
```
<!--Del-->
## PIN Authentication

Starting from API version 22, after the user enters the PIN, the application can call the corresponding API to complete PIN authentication. Before initiating the PIN authentication process, the caller needs to first obtain the public key in the Key Management Extension to encrypt the PIN entered by the user. Call the [getProperty()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptogetproperty) API and pass in SKF_ExportPublicKey as the propertyId.

### How to Develop

1. Obtain the resourceId through the [Get Resource ID](huks-extension-ability-general-operation.md#obtaining-resource-id) operation, and pass in this resourceId to open the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

2. Call [getProperty()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptogetproperty) and pass in SKF_ExportPublicKey as the propertyId to export the public key used for encrypted transmission of the PIN.

3. Construct parameters, among which [HUKS_EXT_CRYPTO_TAG_UID](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptotag) and [HUKS_EXT_CRYPTO_TAG_UKEY_PIN](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto.md#huksexternalcryptotag) are mandatory.

4. Call [authUkeyPin()](../../reference/apis-universal-keystore-kit/js-apis-huksExternalCrypto-sys.md#huksexternalcryptoauthukeypin) to verify the PIN.

5. After the operation is complete, close the resource. For details, see [Open/Close Resource](huks-extension-ability-general-operation.md#opening-and-closing-resources).

### Development Cases

``` TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';

function stringToUint8Array(str: string) {
  let arr: number[] = [];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

// The uid is obtained by the caller.
let uid: number = 3511;

async function authUkeyPin(): Promise<void> {
  try {
    /* 1. Assume the resource has been opened as follows. */
    const testResourceId = JSON.stringify({
      providerName: 'testProviderName',
      bundleName: 'com.example.cryptoapplication',
      abilityName: 'CryptoExtension',
      index: {
        key: 'testKey'
      } as ESObject
    });

    /* 2. Call getProperty to obtain the public key for PIN encryption. */
    let pubKey: Uint8Array = new Uint8Array(0);
    await huksExternalCrypto.getProperty(testResourceId, 'SKF_ExportPublicKey', [])
      .then((data) => {
        pubKey = data;
        console.info('promise: getProperty success.');
      }).catch((error: BusinessError) => {
        console.error(`promise: getProperty failed, errCode: ${error.code}, errMsg: ${error.message}`);
      });

    /* 3. Use the public key to encrypt the PIN and construct parameters. */
    const pin = '123456';
    const encryptedPin = stringToUint8Array(pin);
    const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = [
      {
        tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS_EXT_CRYPTO_TAG_UID,
        value: uid
      }, {
        tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS_EXT_CRYPTO_TAG_UKEY_PIN,
        value: encryptedPin
      }
    ];

    /* 4. Verify the PIN. */
    await huksExternalCrypto.authUkeyPin(testResourceId, extProperties)
      .then(() => {
        console.info('promise: authUkeyPin success.');
      }).catch((error: BusinessError) => {
        console.error(`promise: authUkeyPin failed, errCode: ${error.code}, errMsg: ${error.message}`);
      });
  } catch (error) {
    console.error('promise: authUkeyPin input arg invalid.');
  }
}

async function testAuthUkeyPin() {
  await authUkeyPin();
}
```
<!--DelEnd-->