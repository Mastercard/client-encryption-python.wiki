## Overview
Collection of Mastercard Services configuration object for the Python client encryption library.

## Configurations
### MDES Digital Enablement API
```json
{
  "paths": {
    "$": {
      "toEncrypt": {
        "cardInfo.encryptedData": "cardInfo",
        "encryptedPayload.encryptedData": "encryptedPayload"
      },
      "toDecrypt": {
        "tokenDetail": "tokenDetail.encryptedData",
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
  "oaepPaddingDigestAlgorithm": "SHA-256",
  "encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",
  "oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"
}
```

Mastercard Directory Services
```json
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

### Mastercard Pay-As-You-Go
```json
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

### Installment APIs for Financial and Non-Financial Institutions
```json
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
  "encryptionCertificate": "services/installments_fi/installments_public.crt",
  "oaepPaddingDigestAlgorithm": "SHA-256"
}
```