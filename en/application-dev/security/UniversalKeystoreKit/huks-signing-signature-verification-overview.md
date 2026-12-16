# Signing and Signature Verification Overview and Algorithm Specifications

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=2ab3b70f60318d6299a96ffa3add01025eded264 translatedAt=2026-12-11T08:00:53.665Z pushedAt=2026-12-11T08:11:16.616Z nl=1 -->

To ensure data integrity and non-repudiation, you can use the generated or imported key to perform signing and signature verification.

The [Group Key](huks-group-key-overview.md) feature is supported since API version 23.

## Supported Algorithms

The following table lists the supported specifications for signing and signature verification.
<!--Del-->
The key management service specifications include mandatory specifications and optional specifications. Mandatory specifications are algorithm specifications that must be supported. Optional specifications can be used based on actual situation. Before using the optional specifications, refer to the documents provided by the vendor to ensure that the specifications are supported.

**You are advised to use mandatory specifications in your development for compatibility purposes.**
<!--DelEnd-->

**Specifications<!--RP3--> for standard devices<!--RP3End-->**

| Algorithm/Digest Algorithm/Padding Mode | Remarks | API Version | <!--DelCol4-->Mandatory |
| -------- | -------- | -------- | -------- |
| <!--DelRow-->RSA/MD5/PKCS1_V1_5<br/>RSA/SHA1/PKCS1_V1_5<br/>RSA/SHA224/PKCS1_V1_5<br/>RSA/SHA224/PSS | For PSS mode, the salt length can be set to the digest length or the maximum length (maximum length = key length - digest length - 2). For the corresponding enum values, see [HuksRsaPssSaltLenType](../../reference/apis-universal-keystore-kit/js-apis-huks.md#huksrsapsssaltlentype10). | 8+ | No |
| RSA/SHA256/PKCS1_V1_5<br/>RSA/SHA384/PKCS1_V1_5<br/>RSA/SHA512/PKCS1_V1_5<br/>RSA/SHA256/PSS<br/>RSA/SHA384/PSS<br/>RSA/SHA512/PSS | For PSS mode, the salt length can be set to the digest length or the maximum length (maximum length = key length - digest length - 2). For the corresponding enum values, see [HuksRsaPssSaltLenType](../../reference/apis-universal-keystore-kit/js-apis-huks.md#huksrsapsssaltlentype10). | 8+ | Yes |
| RSA/NoDigest/PKCS1_V1_5 | For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. The service hashes the plaintext and then passes the hashed data. The length of the hashed data must meet the digest algorithm specifications supported for RSA signing and signature verification. | 9+ | Yes |
| RSA/NoDigest/NoPadding | For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. The plaintext length must equal the key length. | 20+ | Yes |
| <!--DelRow-->DSA/SHA1<br/>DSA/SHA224<br/>DSA/SHA256<br/>DSA/SHA384<br/>DSA/SHA512 | - | 8+ | No |
| <!--DelRow-->DSA/NoDigest | For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. | 9+ | No |
| <!--DelRow-->ECC/SHA1<br/>ECC/SHA224 | The signature is in ASN.1 format. | 8+ | No |
| ECC/SHA256<br/>ECC/SHA384<br/>ECC/SHA512 | The signature is in ASN.1 format.<br/>The elliptic curve functions supported by the ECC algorithm include P-256, P-384, and P-521. | 8+ | Yes |
| <!--DelRow-->ECC/NoDigest | The signature is in ASN.1 format.<br/>For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. | 9+ | No |
| ED25519/NoDigest | For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. | 8+ | Yes |
| SM2/SM3 | The signature is in ASN.1 format. | 9+ | Yes |
| SM2/NoDigest | The signature is in ASN.1 format.<br/>For NoDigest, you need to specify the TAG HuksKeyDigest.HUKS_DIGEST_NONE. The service performs SM3 hashing on the plaintext and then passes the hashed data. The length of the hashed data must meet the digest algorithm specifications supported for SM2 signing and signature verification. | 22+ | Yes |
| ML-DSA | The optional parameter context can be specified through [HUKS_TAG_CONTEXT](../../reference/apis-universal-keystore-kit/js-apis-huks.md#hukstag), with a maximum length of 255 bytes.<br>Starting from API version 26.1.0, the signature mode can be specified through [HUKS_TAG_PQC_SIG_MODE](../../reference/apis-universal-keystore-kit/js-apis-huks.md#hukstag), which supports the pure mode (default, inputting the original text), the pre-hash mode (inputting the digest, with the digest algorithm specified by HUKS_TAG_DIGEST), and the external μ mode (inputting a 64-byte μ). This parameter is optional when generating/importing the key: if passed, the key is bound to that mode, and signing and signature verification must be consistent; if not passed, the key is not bound to a mode, and the mode can be specified again during signing and signature verification, defaulting to the pure mode. | 26.0.0+ | Yes |

**Specifications<!--RP4--> for mini-system devices<!--RP4End-->**

<!--Del-->
Before implementing the specifications for mini-system devices, determine whether your device supports the related specifications.
<!--DelEnd-->

| Algorithm/MD Algorithm/Padding Mode| Description| API Version|
| -------- | -------- | -------- |
| RSA/SHA256/PKCS1_V1_5 | - | 12+ |
| RSA/SHA256/PSS | - | 12+ |
| RSA/SHA1/ISO_IEC_9796_2 | Minimum data length = Key length - 21 bytes| 12+ |
| RSA/NoDigest/NoPadding | **TAG HuksKeyDigest.HUKS_DIGEST_NONE** must be specified with **NoDigest**. The plaintext length must be equal to the key length.| 20+ |

<!--RP1--><!--RP1End-->

<!--RP2--><!--RP2End-->