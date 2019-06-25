Whether you decide to use the library integrating with a generated OpenAPI Client or by calling the `field_level_encryption.encrypt_payload/field_level_encryption.decrypt_payload()` functions, you need to create a proper config object to instruct which fields to encrypt or decrypt, how to encrypt/decrypt and more.

To use field_level_encryption functions or api_encryption.add_encryption_layer() decorator, you have to create a proper config object accordingly with the Mastercard Service you intend to use.

## Object Properties
`paths`: map of object for future specific path support, with the following properties:

* `<path name>`: map of properties, always `'$'`(all paths), containing:
* `toEncrypt`: map of request paths to be encrypted where key is path to encrypt and value is encryption fields path
* `toDecrypt`: map of response paths to be decrypted where key is encryption fields path and value is path to decrypt to

`ivFieldName`: Payload field name containing IV data

`encryptedKeyFieldName`: Payload field name containing encrypted key

`encryptedValueFieldName`: Payload field name containing encrypted data

`oaepPaddingDigestAlgorithmFieldName`: Payload field name containing OAEP hashing algorithm to use

`encryptionCertificateFingerprintFieldName`: Payload field name containing certificate fingerprint

`encryptionKeyFingerprintFieldName`: Payload field name containing public key fingerprint

`oaepPaddingDigestAlgorithm`: OAEP padding digest algorithm to use (SHA1, SHA224, SHA256, SHA384, SHA512)

`dataEncoding`: encoding used to encode/decode encrypted fields, `'hex'` or `'base64'`.

`encryptionCertificate`: path to the public encryption certificate (PEM or DER)

## With Header encryption params:
`useHttpHeaders`: if true, fields `ivFieldName`, `encryptedKeyFieldName`, `encryptionCertificateFingerprintFieldName`, `encryptionKeyFingerprintFieldName`, `oaepPaddingDigestAlgorithmFieldName` will be included in the header instead of body

## Using Private key
`decryptionKey`: path to private key (.p12)

`decryptionKeyPassword`: private key password

Note: `privateKey` is optional and only needed for decrypting.