```typescript
  USER_REJECTED_REQUEST: {
    message: ['User Rejected Request']
    code: 4001
  },
  UNAUTHORIZED: {
    message: detectTranslate('Failed to sign'),
    code: 4100
  },
  UNSUPPORTED_METHOD: {
    message: detectTranslate('Unsupported Method'),
    code: 4200
  },
  DISCONNECTED: {
    message: detectTranslate('Network is disconnected'),
    code: 4900
  },
  CHAIN_DISCONNECTED: {
    message: detectTranslate('Network is disconnected'),
    code: 4901
  },
  INVALID_PARAMS: {
    message: [
                  'Undefined error. Please contact OpenBit support',  
                  'Not found address or payload to sign', 
                  'Invalid bitcoin address',
                  'You have rescinded allowance for this account in wallet' ,
                  'Unable to find account',
                  'Not found signature',
                  'Psbt to be signed must be hex-encoded',
                  'Please connect to Wallet to try this request'
            ]
    code: -32602
  },
  INTERNAL_ERROR: {
    message: detectTranslate('Undefined error. Please contact OpenBit support'),
    code: -32603
  }
```