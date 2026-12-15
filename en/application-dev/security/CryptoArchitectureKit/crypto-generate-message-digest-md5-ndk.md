# Generating an MD Using MD5 (C/C++)

<!--Kit: Crypto Architecture Kit-->
<!--Subsystem: Security-->
<!--Owner: @zxz--3-->
<!--Designer: @lanming-->
<!--Tester: @PAFT-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=b6a80765a7fcba05328084dc33c89e374071afce translatedAt=2026-12-10T02:43:34.389Z pushedAt=2026-12-10T06:35:48.574Z nl=1 -->

For details about the algorithm specifications, see [Supported Algorithms and Specifications](crypto-generate-message-digest-overview.md#supported-algorithms-and-specifications).

## Adding the Dynamic Library in the CMake Script
```txt
target_link_libraries(entry PUBLIC libohcrypto.so)
```

## How to Develop

During the MD operation, you can [pass in all the data at a time](#generating-an-md-by-passing-in-full-data) or [pass in data by segment](#generating-an-md-by-passing-in-data-by-segment). For the same piece of data, the result will be the same no matter how the data is passed. Use the appropriate method based on the data size.

The following provides examples of MD operations with different data passing methods.

### Generating an MD by Passing In Full Data

1. Call [OH_CryptoDigest_Create()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_create) with the specified digest algorithm MD5 to create a digest instance (OH_CryptoDigest).

2. Call [OH_CryptoDigest_Update()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_update) to pass in a custom message and perform digest update computation. There is no limit on the length of a single update.

3. Call [OH_CryptoDigest_Final()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_final) to obtain the digest computation result.

4. Call [OH_CryptoDigest_GetLength()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_getlength) to obtain the digest computation length, in bytes.

5. Call [OH_DigestCrypto_Destroy()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_digestcrypto_destroy) to destroy the digest instance (OH_CryptoDigest).

**Example**

<!-- @[message_digest_md5_single_time](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/CryptoArchitectureKit/MessageDigestComputation/entry/src/main/cpp/types/project/md5/singleTime.cpp) -->

``` C++

#include "CryptoArchitectureKit/crypto_common.h"
#include "CryptoArchitectureKit/crypto_digest.h"
#include <cstring>

OH_Crypto_ErrCode DoTestMd5Md()
{
    OH_Crypto_ErrCode ret;
    OH_CryptoDigest *ctx = nullptr;
    char *testData = const_cast<char *>("0123456789");
    Crypto_DataBlob in = {.data = (uint8_t *)(testData), .len = strlen(testData)};
    Crypto_DataBlob out = {.data = nullptr, .len = 0};
    int mdLen = 0;
    ret = OH_CryptoDigest_Create("MD5", &ctx);
    if (ret != CRYPTO_SUCCESS) {
        return ret;
    }
    do {
        ret = OH_CryptoDigest_Update(ctx, &in);
        if (ret != CRYPTO_SUCCESS) {
            break;
        }
        ret = OH_CryptoDigest_Final(ctx, &out);
        if (ret != CRYPTO_SUCCESS) {
            break;
        }
        mdLen = OH_CryptoDigest_GetLength(ctx);
    } while (0);
    OH_Crypto_FreeDataBlob(&out);
    OH_DigestCrypto_Destroy(ctx);
    return ret;
}
```


### Generating an MD by Passing In Data by Segment

1. Call [OH_CryptoDigest_Create()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_create) with the specified digest algorithm MD5 to create a digest instance (OH_CryptoDigest).

2. Pass in a custom message, set the amount of data passed in at a time to 20 bytes, and call [OH_CryptoDigest_Update()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_update) multiple times to perform digest update computation.

3. Call [OH_CryptoDigest_Final()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_final) to obtain the digest computation result.

4. Call [OH_CryptoDigest_GetLength()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_cryptodigest_getlength) to obtain the digest computation length, in bytes.

5. Call [OH_DigestCrypto_Destroy()](../../reference/apis-crypto-architecture-kit/capi-crypto-digest-h.md#oh_digestcrypto_destroy) to destroy the digest instance (OH_CryptoDigest).

The following uses segmented data input to obtain the digest calculation result as an example:

<!-- @[message_digest_md5_segmentation](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/CryptoArchitectureKit/MessageDigestComputation/entry/src/main/cpp/types/project/md5/segmentation.cpp) -->

``` C++

#include <cstdlib>
#include "CryptoArchitectureKit/crypto_common.h"
#include "CryptoArchitectureKit/crypto_digest.h"
#define OH_CRYPTO_DIGEST_DATA_MAX (1024 * 1024 * 100)

static constexpr int INT_640 = 640;
OH_Crypto_ErrCode DoLoopMd5Md()
{
    OH_Crypto_ErrCode ret;
    OH_CryptoDigest *ctx = nullptr;
    uint8_t *testData = (uint8_t *)malloc(OH_CRYPTO_DIGEST_DATA_MAX);
    if (testData == nullptr) {
        return CRYPTO_MEMORY_ERROR;
    }
    Crypto_DataBlob out = {.data = nullptr, .len = 0};
    int mdLen = 0;
    int blockSize = 20;
    int offset = 0;

    ret = OH_CryptoDigest_Create("MD5", &ctx);
    if (ret != CRYPTO_SUCCESS) {
        free(testData);
        return ret;
    }
    do {
        for (int i = 0; i < INT_640 / blockSize; i++) {
            Crypto_DataBlob in = {
                .data = reinterpret_cast<uint8_t *>(testData + offset),
                .len = static_cast<size_t>(blockSize)};
            ret = OH_CryptoDigest_Update(ctx, &in);
            if (ret != CRYPTO_SUCCESS) {
                break;
            }
            offset += blockSize;
        }
        ret = OH_CryptoDigest_Final(ctx, &out);
        if (ret != CRYPTO_SUCCESS) {
            break;
        }
        mdLen = OH_CryptoDigest_GetLength(ctx);
    } while (0);
    OH_Crypto_FreeDataBlob(&out);
    OH_DigestCrypto_Destroy(ctx);
    free(testData);
    return ret;
}
```

