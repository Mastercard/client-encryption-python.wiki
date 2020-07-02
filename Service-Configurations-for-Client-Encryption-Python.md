## Table of Contents
- [Overview](#overview)
- [Configurations](#configurations)
    - [MDES Token Connect](#mdes-token-connect)
    - [MDES Digital Enablement API](#mdes-digital-enablement-api)
    - [Installment APIs for Financial and Non-Financial Institutions](#installment-apis-for-financial-and-non-financial-institutions)
    - [Payment Account Management](#payment-account-management)
    - [Payment Account Reference Inquiry](#payment-account-reference-inquiry)
    - [Mastercard Pay on Demand](#mastercard-pay-on-demand)
    - [Mastercard QR for Merchant Aggregators](#mastercard-qr-for-merchant-aggregators)
    - [Mastercard Directory Services](#mastercard-directory-services)
    - [Buyer Payment Agent](#buyer-payment-agent)
    - [Supplier Payment Agent](#supplier-payment-agent)

## Overview <a name="overview"></a>
Predefined service configurations for the [Python client encryption](https://github.com/Mastercard/client-encryption-python) library.

## Configurations <a name="configurations"></a>

### [MDES Token Connect](https://developer.mastercard.com/documentation/mdes-token-connect) <a name="mdes-token-connect"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "pushFundingAccount.encryptedPayload.encryptedData": "pushFundingAccount.encryptedPayload"
      },
      "toDecrypt": {}
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedData",
  "dataEncoding": "hex",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "oaepPaddingDigestAlgorithm": "SHA-512",
  "encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### [MDES Digital Enablement API](https://developer.mastercard.com/documentation/mdes-digital-enablement-api) <a name="mdes-digital-enablement-api"></a>
```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "cardInfo.encryptedData": "cardInfo",
        "fundingAccountInfo.encryptedPayload.encryptedData": "fundingAccountInfo.encryptedPayload"
      },
      "toDecrypt": {
        "tokenDetail": "tokenDetail.encryptedData"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedData",
  "dataEncoding": "hex",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-256",
  "encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### Installment APIs for [Financial](https://developer.mastercard.com/documentation/installments-api-fi) and [Non-Financial](https://developer.mastercard.com/documentation/installments-api-non-fi) Institutions <a name="installment-apis-for-financial-and-non-financial-institutions"></a>
```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "configReqData.primaryAccountNumber": "configReqData",
        "receiveIssuerApprReqData.primaryAccountNumber": "receiveIssuerApprReqData"
      },
      "toDecrypt": {}
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "wrappedKey",
  "encryptedValueFieldName": "primaryAccountNumber",
  "dataEncoding": "base64",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "oaepPaddingDigestAlgorithm": "SHA-256"
}
```

### [Payment Account Management](https://developer.mastercard.com/payment-account-management/documentation/) <a name="payment-account-management"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "encryptedPayload.encryptedData": "encryptedPayload"
      },
      "toDecrypt": {
        "encryptedPayload": "encryptedPayload.encryptedData"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedData",
  "dataEncoding": "hex",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-512",
  "encryptionKeyFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### [Payment Account Reference Inquiry](https://developer.mastercard.com/product/payment-account-reference-inquiry/) <a name="payment-account-reference-inquiry"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "encryptedPayload.encryptedData": "encryptedPayload"
      },
      "toDecrypt": {
        "encryptedPayload": "encryptedPayload.encryptedData"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedData",
  "dataEncoding": "hex",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-512",
  "encryptionKeyFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### [Mastercard Pay on Demand](https://developer.mastercard.com/product/mastercard-pay-on-demand) <a name="mastercard-pay-on-demand"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {},
      "toDecrypt": {
        "$": "items"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "items",
  "dataEncoding": "base64",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-512",
  "encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### [Mastercard QR for Merchant Aggregators](https://developer.mastercard.com/documentation/mpqr-transaction-notification-service) <a name="mastercard-qr-for-merchant-aggregators"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {},
      "toDecrypt": {
        "$": "items"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "items",
  "dataEncoding": "base64",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-512",
  "encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

### [Mastercard Directory Services](https://developer.mastercard.com/documentation/mastercard-directory-services) <a name="mastercard-directory-services"></a>
```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "$": "encrypted_payload"
      },
      "toDecrypt": {
        "encrypted_payload": "$"
      }
    }
  },
  "useHttpHeaders": true,
  "ivFieldName": "x-iv",
  "encryptedKeyFieldName": "x-encrypted-key",
  "encryptedValueFieldName": "data",
  "dataEncoding": "base64",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "decryptionKeyPassword": "<yourkeypassword>",
  "oaepPaddingDigestAlgorithm": "SHA-256",
  "encryptionKeyFingerprintFieldName": "x-public-key-fingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "x-oaep-hashing-algorithm"
}
```

### [Buyer Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="buyer-payment-agent"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {
        "card": "encryptedCard"
      },
      "toDecrypt": {
        "encryptedCard": "card"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedValue",
  "dataEncoding": "base64",
  "encryptionCertificate": "./path/to/your/encryption.crt",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-256",
  "encryptionKeyFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepPaddingDigestAlgorithm"
}
```

### [Supplier Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="supplier-payment-agent"></a>

```js
{
  "paths": {
    "$": {
      "toEncrypt": {},
      "toDecrypt": {
        "encryptedCard": "card"
      }
    }
  },
  "ivFieldName": "iv",
  "encryptedKeyFieldName": "encryptedKey",
  "encryptedValueFieldName": "encryptedValue",
  "dataEncoding": "base64",
  "decryptionKey": "./path/to/private.key",
  "oaepPaddingDigestAlgorithm": "SHA-256",
  "encryptionKeyFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepPaddingDigestAlgorithm"
}
```