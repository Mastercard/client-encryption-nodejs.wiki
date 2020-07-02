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
Predefined service configurations for the [NodeJS client encryption](https://github.com/Mastercard/client-encryption-nodejs) library.

## Configurations <a name="configurations"></a>

### [MDES Token Connect](https://developer.mastercard.com/documentation/mdes-token-connect) <a name="mdes-token-connect"></a>

```js
{
  paths: [
    {
      path: "/pushAccount",
      toEncrypt: [
        {
          element: "pushFundingAccount.encryptedPayload.encryptedData",
          obj: "pushFundingAccount.encryptedPayload"
        }],
      toDecrypt: []
    }
  ],    
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedData',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "certificate",    
  dataEncoding: 'hex',    
  encryptionCertificate: "./path/to/your/encryption.crt"
}
```

### [MDES Digital Enablement API](https://developer.mastercard.com/documentation/mdes-digital-enablement-api) <a name="mdes-digital-enablement-api"></a>

```js
{
  paths: [
    {
      path: "/tokenize",
      toEncrypt: [
        {
          element: "cardInfo.encryptedData",
          obj: "cardInfo"
        },
        {
          element: "fundingAccountInfo.encryptedPayload.encryptedData",
          obj: "fundingAccountInfo.encryptedPayload"
        }],
      toDecrypt: [
        {
          element: "tokenDetail",
          obj: "tokenDetail.encryptedData"
        }
      ]
    },
    {
      path: "/searchTokens",
      toEncrypt: [
        {
          element: "cardInfo.encryptedData",
          obj: "cardInfo"
        },
        {
          element: "fundingAccountInfo.encryptedPayload.encryptedData",
          obj: "fundingAccountInfo.encryptedPayload"
        }],
      toDecrypt: []
    },
    {
      path: "/getToken",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "tokenDetail",
          obj: "tokenDetail.encryptedData"
        }]
    },
    {
      path: "/transact",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "encryptedPayload",
          obj: "encryptedPayload.encryptedData"
        }]
    },
    {
      path: "/notifyTokenUpdated",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }],
      toDecrypt: []
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedData',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "certificate",
  dataEncoding: 'hex',
  encryptionCertificate: "./path/to/your/encryption.crt",
  privateKey: "./path/to/your/private.key"
}
```

### Installment APIs for [Financial](https://developer.mastercard.com/documentation/installments-api-fi) and [Non-Financial](https://developer.mastercard.com/documentation/installments-api-non-fi) Institutions <a name="installment-apis-for-financial-and-non-financial-institutions"></a>

```js
{
  paths: [
    {
      path: "/installmentConfigData",
      toEncrypt: [
        {
          element: "configReqData.primaryAccountNumber",
          obj: "configReqData"
        }],
      toDecrypt: []
    },
    {
      path: "/receiveApproval",
      toEncrypt: [
        {
          element: "receiveIssuerApprReqData.primaryAccountNumber",
          obj: "receiveIssuerApprReqData"
        }],
      toDecrypt: []
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-256',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'wrappedKey',
  encryptedValueFieldName: 'primaryAccountNumber',
  dataEncoding: 'base64',
  encryptionCertificate: "./path/to/your/encryption.crt"
}
```

### [Payment Account Management](https://developer.mastercard.com/payment-account-management/documentation/) <a name="payment-account-management"></a>

```js
{
  paths: [
    {
      path: "/addAccount",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }
      ],
      toDecrypt: []
    },
    {
      path: "/closeAccount",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }
      ],
      toDecrypt: []
    },
    {
      path: "/getPaymentAccountReference",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }
      ],
      toDecrypt: [
        {
          element: "encryptedPayload",
          obj: "encryptedPayload.encryptedData"
        }
      ]
    },
    {
      path: "/updateAccount",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }
      ],
      toDecrypt: []
    },
    {
      path: "/overrideForDeleteAccount",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }
      ],
      toDecrypt: []
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedData',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "publicKey",
  dataEncoding: 'hex',
  encryptionCertificate: "./path/to/your/encryption.crt",
  privateKey: "./path/to/private.key"
}
```

### [Payment Account Reference Inquiry](https://developer.mastercard.com/product/payment-account-reference-inquiry/) <a name="payment-account-reference-inquiry"></a>

```js
{
  paths: [
    {
      path: "/getPaymentAccountReference",
      toEncrypt: [
        {
          element: "encryptedPayload.encryptedData",
          obj: "encryptedPayload"
        }],
      toDecrypt: [
        {
          element: "encryptedPayload",
          obj: "encryptedPayload.encryptedData"
        }
      ]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedData',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "certificate",
  dataEncoding: 'hex',
  encryptionCertificate: "./path/to/your/encryption.crt",
  privateKey: "./path/to/private.key"
}
```

### [Mastercard Pay on Demand](https://developer.mastercard.com/product/mastercard-pay-on-demand) <a name="mastercard-pay-on-demand"></a>

```js
{
  paths: [
    {
      path: "/transactions",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "",
          obj: "items"
        }
      ]
    },
    {
      path: "/serviceProvider",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "",
          obj: "items"
        }
      ]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'items',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "certificate",
  dataEncoding: 'base64',
  encryptionCertificate: "./path/to/your/encryption.crt",
  privateKey: "./path/to/private.key"
}
```

### [Mastercard QR for Merchant Aggregators](https://developer.mastercard.com/documentation/mpqr-transaction-notification-service) <a name="mastercard-qr-for-merchant-aggregators"></a>

```js
{
  paths: [
    {
      path: "/transactions",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "",
          obj: "items"
        }
      ]
    },
    {
      path: "/serviceProvider",
      toEncrypt: [],
      toDecrypt: [
        {
          element: "",
          obj: "items"
        }
      ]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-512',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'items',
  oaepHashingAlgorithmFieldName: 'oaepHashingAlgorithm',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: "certificate",
  dataEncoding: 'base64',
  encryptionCertificate: "./path/to/your/encryption.crt",
  privateKey: "./path/to/private.key"
}
```

### [Mastercard Directory Services](https://developer.mastercard.com/documentation/mastercard-directory-services) <a name="mastercard-directory-services"></a>

```js
{
  paths: [
    {
      path: "/mappings/*",
      toEncrypt: [
        {
          element: "",
          obj: "encrypted_payload"
        }],
      toDecrypt: [
        {
          element: "encrypted_payload",
          obj: ""
        }
      ]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-256',
  ivHeaderName: 'x-iv',
  encryptedKeyHeaderName: 'x-encrypted-key',
  oaepHashingAlgorithmHeaderName: 'x-oaep-hashing-algorithm',
  publicKeyFingerprintHeaderName: 'x-public-key-fingerprint',
  encryptedValueFieldName: 'data',
  dataEncoding: 'base64',
  publicKeyFingerprintType: "publicKey",
  encryptionCertificate: "./path/to/your/encryption.crt.pem",
  keyStore: "./path/to/your/keystore.p12",
  keyStoreAlias: "<yourkeyalias>",
  keyStorePassword: "<yourkeypassword>"
}
```

### [Buyer Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="buyer-payment-agent"></a>

```js
{
  paths: [
    {
      path: '/buyer-agents/*',
      toEncrypt: [{
        element: "card",
        obj: "encryptedCard"
      }],
      toDecrypt: [{
        element: "encryptedCard",
        obj: "card"
      }]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-256',
  oaepHashingAlgorithmFieldName: 'oaepPaddingDigestAlgorithm',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedValue',
  dataEncoding: 'base64',
  encryptionCertificate: './path/to/your/encryption.crt',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: 'publicKey',
  privateKey: './path/to/private.key'
}
```

### [Supplier Payment Agent](https://developer.mastercard.com/product/b2b-payments-service) <a name="supplier-payment-agent"></a>

```js
{
  paths: [
    {
      path: '/supplier-agents/*',
      toEncrypt: [],
      toDecrypt: [{
        element: "encryptedCard",
        obj: "card"
      }]
    }
  ],
  oaepPaddingDigestAlgorithm: 'SHA-256',
  oaepHashingAlgorithmFieldName: 'oaepPaddingDigestAlgorithm',
  ivFieldName: 'iv',
  encryptedKeyFieldName: 'encryptedKey',
  encryptedValueFieldName: 'encryptedValue',
  dataEncoding: 'base64',
  publicKeyFingerprintFieldName: 'publicKeyFingerprint',
  publicKeyFingerprintType: 'publicKey',
  privateKey: './path/to/private.key'
}
```