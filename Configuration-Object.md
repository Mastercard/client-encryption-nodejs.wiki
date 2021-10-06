Whether you decide to use the library integrating with a generated OpenAPI Client or by calling the `FieldLevelEncryption.encrypt()/FieldLevelEncryption.decrypt()` functions, you need to create a proper `config` object to instruct which fields to encrypt or decrypt, how to encrypt/decrypt and more.



To create a new `FieldLevelEncryption` or `Service`decorator object, you have to create a proper `config` object  accordingly with the Mastercard Service you intend to use.



## Object Properties

`paths`: Array of objects, with the following properties:

- `path`: All the endpoints matching this RegExp will be evaluated for encryption/decryption
- `toEncrypt`: Array of object
  - `element`: Path to the element to be encrypted in the request object
  - `obj`: Path to the element where to store encryption fields in the request object 
- `toDecrypt`: Array of object
  - `element`: Path to the element in the encrypted response
  - `obj`: Path to the element where to store decrypted fields

`oaepPaddingDigestAlgorithm`: OAEP padding digest algorithm to use (SHA-256 or SHA-512)

`dataEncoding`: encoding used to encode/decode encrypted fields, `'hex'` or `'base64'`.

`publicKeyFingerprint`: *(optional)* public key fingerprint with hex encoding. When not provided, it is [computed](https://github.com/Mastercard/client-encryption-nodejs/blob/master/lib/mcapi/crypto/crypto.js#L233) from the library. It is required for some of the Mastercard APIs.

`publicKeyFingerprintType`: type of public fingerprint to generate, `certificate` or `publicKey`.

`encryptionCertificate`:path to the public encryption certificate (PEM)

`encryptedValueFieldName`:field name with encrypted data



### With Header encryption params:

`ivHeaderName`: HTTP header name containing IV data

`encryptedKeyHeaderName`: HTTP header name containing encrypted key

`oaepHashingAlgorithmHeaderName`: HTTP header name containing OAEP hashing algorithm to use

`publicKeyFingerprintHeaderName`: HTTP header name containing public key fingerprint



### With Payload encryption params:

`ivFieldName`: Payload field name containing IV data

`encryptedKeyFieldName`: Payload field name containing encrypted key

`oaepHashingAlgorithmFieldName`: Payload field name containing OAEP hashing algorithm to use

`publicKeyFingerprintFieldName`: Payload field name containing public key fingerprint



### Using Private key

`privateKey`: path to private key

### Using Private key store

`keyStore`: path to private key store (.p12, .pem, .der)

`keyStoreAlias`: key store alias

`keyStorePassword`: key store password



*Note: `privateKey` or `keyStore` are optional and only needed for decrypting.*