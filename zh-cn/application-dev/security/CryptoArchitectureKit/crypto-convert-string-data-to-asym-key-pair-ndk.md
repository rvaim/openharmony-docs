# 指定PEM格式字符串数据转换非对称密钥对(C/C++)

<!--Kit: Crypto Architecture Kit-->
<!--Subsystem: Security-->
<!--Owner: @zxz--3-->
<!--Designer: @lanming-->
<!--Tester: @PAFT-->
<!--Adviser: @zengyawen-->

以RSA为例，根据指定的非对称密钥字符串数据，生成非对称密钥对（OH_CryptoKeyPair）。

> **说明：**
>
> 针对非对称密钥的OH_CryptoAsymKeyGenerator_Convert操作：
>
> - 公钥需满足ASN.1语法、X.509规范、PEM编码格式。
>
> - 私钥需满足ASN.1语法、PKCS\#8规范、PEM编码格式。

## 在CMake脚本中链接相关动态库
```txt
target_link_libraries(entry PUBLIC libohcrypto.so)
```

## 指定PEM格式字符串数据转换RSA密钥对

对应的算法规格请查看[非对称密钥生成和转换规格：RSA](crypto-key-generation-conversion.md#rsa)。

1. 调用[OH_CryptoAsymKeyGenerator_Create()](../../reference/apis-crypto-architecture-kit/capi-crypto-asym-key-h.md#oh_cryptoasymkeygenerator_create)，指定字符串参数'RSA1024'，创建RSA密钥类型为RSA1024、素数个数为2的非对称密钥生成器（OH_CryptoAsymKeyGenerator）。

   生成RSA非对称密钥时，默认素数为2，此处省略了参数PRIMES_2。

2. 调用[OH_CryptoAsymKeyGenerator_Convert()](../../reference/apis-crypto-architecture-kit/capi-crypto-asym-key-h.md#oh_cryptoasymkeygenerator_convert)，传入二进制密钥数据，生成非对称密钥对对象（OH_CryptoKeyPair）。
3. 调用[OH_CryptoPubKey_Encode()](../../reference/apis-crypto-architecture-kit/capi-crypto-asym-key-h.md#oh_cryptopubkey_encode)，将非对称密钥对象中的公钥转换成PKCS #1或X.509格式。

- 以下以生成RSA密钥对为例：
  <!-- @[specify_pem_string_convert_rsa_keypair](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Security/CryptoArchitectureKit/KeyGenerationConversion/ConvertSpecifiedPEMAsymmetricKeyPair/entry/src/main/cpp/types/project/rsa.cpp) -->
  
  ``` C++
  #include "CryptoArchitectureKit/crypto_common.h"
  #include "CryptoArchitectureKit/crypto_asym_key.h"
  #include <string>
  #include "file.h"
  
  OH_Crypto_ErrCode DoTestPemDataConvertAsymKey()
  {
      OH_CryptoAsymKeyGenerator *ctx = nullptr;
      OH_Crypto_ErrCode ret;
  
      ret = OH_CryptoAsymKeyGenerator_Create("RSA1024", &ctx);
      if (ret != CRYPTO_SUCCESS) {
          return ret;
      }
  
      std::string rsaPubKeyPemStr =
          "-----BEGIN PUBLIC KEY-----\n"
          "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDruJf3gtiMu0B824mMuDWJ2Gmc\n"
          "jYmlHlDoN2AuF+3Fe3kb8L4Ob+2sQyovpOL4053VwoNttSmt2X/8eX4agjcEhmhJ\n"
          "BYRb1pLoQGNXId6bnwk71JAut1NZ3L2UDbAFi5zmjxCYTyQIcCiuI1NSOYlXe9dj\n"
          "x0KDlh+POPwCSSlGnwIDAQAB\n"
          "-----END PUBLIC KEY-----\n";
  
      OH_CryptoKeyPair *dupKeyPair = nullptr;
      Crypto_DataBlob pubBlob = {.data = reinterpret_cast<uint8_t *>(const_cast<char *>(rsaPubKeyPemStr.c_str())),
          .len = rsaPubKeyPemStr.size()};
      ret = OH_CryptoAsymKeyGenerator_Convert(ctx, CRYPTO_PEM, &pubBlob, nullptr, &dupKeyPair);
      if (ret != CRYPTO_SUCCESS) {
          OH_CryptoAsymKeyGenerator_Destroy(ctx);
          return ret;
      }
  
      OH_CryptoPubKey *pubKey1 = OH_CryptoKeyPair_GetPubKey(dupKeyPair);
      Crypto_DataBlob retBlob = {.data = nullptr, .len = 0};
      ret = OH_CryptoPubKey_Encode(pubKey1, CRYPTO_PEM, "PKCS1", &retBlob);
      if (ret != CRYPTO_SUCCESS) {
          OH_CryptoAsymKeyGenerator_Destroy(ctx);
          OH_CryptoKeyPair_Destroy(dupKeyPair);
          return ret;
      }
      OH_Crypto_FreeDataBlob(&retBlob);
      OH_CryptoAsymKeyGenerator_Destroy(ctx);
      OH_CryptoKeyPair_Destroy(dupKeyPair);
      return ret;
  }
  ```



