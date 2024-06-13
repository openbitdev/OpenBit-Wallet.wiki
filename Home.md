### Overview
OpenBit supports Dapps in connecting Bitcoin and EVM accounts.

### BTC Provider object
To determine if OpenBit has been loaded, check `window.OpenBitProvider`, window.OpenBitProvider helps you make requests from Dapps to OpenBit.
This object implements the `.request ` method standard from [Modern Wallet APIs proposal](https://github.com/stacksgov/sips/pull/166). 

Simply provide the method name and any necessary parameters. For example, use `getAddress` to connect with OpenBit.


`const accounts = await window.OpenBitProvider.request("getAddresses");`     

### Methods

### `getAddresses`
 Your application can use the getAddresses method to request a connection to the OpenBit wallet, prompting users to share their Bitcoin addresses.`
##### Parameters: None

##### Example Request
  `const accounts = await window.OpenBitProvider.request("getAddresses");`     

##### Example Response

```typescript
[
     {
       "address": "bc1p069mzajvlptd2g5nt6spncdck...djwd240kj4sxywcq8",
       "publicKey": "0252ae69e5db120ddf67ce...da0d4c04452976e53a172a7",
       "isTestnet": false,
       "addressType": "p2tr"
   },
   {
        "address": "bc1qaq6keym5rzlu4y...ac92gy6qv3w65887pre",
        "publicKey": "02bab1b2aacc3515e1ae3bac1....16da57ae6950d302d0eb",
        "isTestnet": false,
        "addressType": "p2sh"
   }
]
```

### `signMessage`
 You can request your user to sign a message with their OpenBit's Bitcoin addresses, by invoking the signMessage method.
##### Parameters: 
```typescript
 {
    address: string, //a string representing the address to use to sign the message
    message: string //a string representing the message to be signed by the wallet
 }
```

##### Example Request
  `const result = await window.OpenBitProvider.request("signMessage", {
            message: "Hello world",
            address
          });`     

##### Example Response

```typescript
{
    "signature": "GylRLzywQkyg0j5L/xPtWc646noWFf1xuZBobxWSJnnuM0EcljugDZNBMnvYwOkGUSmXMHUxrZ9xCmDT5uQ1fJQ=", //a string representing the signed message. 
    "address": "tb1qpm2duck3g53gj7lms30numwefgj39g6wvw6m48" // a string representing the address used for signing
}
```
### `signPsbt`
 Request the signature and broadcast of a Partially Signed Bitcoin Transaction (PSBT).
##### Parameters: 
```typescript
 {
    psbt: string, //Hex of PSBT payload for signing
    signInputs: Record<string, number[]>, //Input index(es) that should be signed (defaults to sign all inputs)
    broadcast: boolean // Whether to broadcast upon signing (default false)
 }
```

##### Example Request
  `const accounts = await window.OpenBitProvider.request("signPsbt", {
          psbt,
          signInputs,
          broadcast,
        });`     

##### Example Response

```typescript
{
    "psbt": "70736274ff010071020000000...555d7cc9000000", //The hex encoded signed PSBT 
    "txid": "0200000000010191b2c...d7cc900000000" // The transaction id as a hex-encoded string.
                                                 //  This is only returned if the transaction was broadcasted.

}
```
