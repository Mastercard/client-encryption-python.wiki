## Overview
Collection of Mastercard Services configuration object for the Python client encryption library.

## Configurations
### MDES Digital Enablement API
`{`
  `"paths": {`
    `"$": {`
      `"toEncrypt": {`
        `"cardInfo.encryptedData": "cardInfo",`
        `"encryptedPayload.encryptedData": "encryptedPayload"`
      `},`
      `"toDecrypt": {`
        `"tokenDetail": "tokenDetail.encryptedData",`
        `"encryptedPayload": "encryptedPayload.encryptedData"`
      `}`
    `}`
  `},`
  `"ivFieldName": "iv",`
  `"encryptedKeyFieldName": "encryptedKey",`
  `"encryptedValueFieldName": "encryptedData",`
  `"dataEncoding": "hex",`
  `"encryptionCertificate": "services/digital_enablement/public_key.cer",`
  `"decryptionKey": "services/digital_enablement/sbxprivkey.key",`
  `"oaepPaddingDigestAlgorithm": "SHA-256",`
  `"encryptionCertificateFingerprintFieldName": "publicKeyFingerprint",`
  `"oaepPaddingDigestAlgorithmFieldName": "oaepHashingAlgorithm"`
`}`