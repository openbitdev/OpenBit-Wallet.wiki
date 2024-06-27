### Overview
OpenBit supports Dapps in connecting Bitcoin and EVM accounts.

### BTC Provider object
To determine if OpenBit has been loaded, check `window.OpenBitProvider`, window.OpenBitProvider helps you make requests from Dapps to OpenBit.
Simply provide the method name and any necessary parameters. For example, use `getAddress` to connect with OpenBit.


```typescript
    const accounts = await window.OpenBitProvider.request("getAddresses");
```     

### Methods

### `getAddresses`
 Your application can use the getAddresses method to request a connection to the OpenBit wallet, prompting users to share their Bitcoin addresses.`
##### Parameters: None
##### Response: 
```typescript
[
     {
       address: string, // The user’s connected wallet address

       publicKey: string, // A hex string representing the bytes of the public key of the account. You can use this to construct partially signed 
                            // Bitcoin transactions (PSBT).
       isTestnet: boolean, // The network type of the connected account: mainnet or testnet

       addressType: "p2tr" | "p2sh" | "unknow" // The address’s format,
                                                 //  if the address type returned is 'unknown,' it means the address type is not yet supported by 
                                                 // OpenBit.
   },
]
```

##### Example Request
 ```typescript  
         const accounts = await window.OpenBitProvider.request("getAddresses");
 ```   

##### Example Response

```typescript
[
     {
       address: "bc1p069mzajvlptd2g5nt6spncdck...djwd240kj4sxywcq8",
       publicKey: "0252ae69e5db120ddf67ce...da0d4c04452976e53a172a7",
       isTestnet: false,
       addressType: "p2tr"
   },
   {
        address: "bc1qaq6keym5rzlu4y...ac92gy6qv3w65887pre",
        publicKey: "02bab1b2aacc3515e1ae3bac1....16da57ae6950d302d0eb",
        isTestnet: false,
        addressType: "p2sh"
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
##### Response: 
```typescript
{
    signature: string, // a string representing the signed message. 
    address: string // a string representing the address used for signing
}
```

##### Example Request
```typescript  
   const result = await window.OpenBitProvider.request("signMessage", {
            message: "Hello world",
            address: "tb1qpm2duck....efgj39g6wvw6m48"
          });
```     

##### Example Response

```typescript
{
    signature: "GylRLzywQkyg0j5L/xPtW...gDZNBMnvYwOkGUSmXMHUxrZ9xCmDT5uQ1fJQ=",
    address: "tb1qpm2duck....efgj39g6wvw6m48" 
}
```
### `signPsbt`
 Request the signature and broadcast of a Partially Signed Bitcoin Transaction (PSBT).
##### Parameters: 
```typescript
 {
    psbt: string, //Hex of PSBT payload for signing
    allowedSighash ?: SignatureHash[], //Sighash types allowed for signing and finalizing inputs (defaults to type ALL)
    signAtIndex :  number | number[], //Input index(es) that should be signed (defaults to sign all inputs)
    network: string, // Network for signing: mainnet, testnet
    account: string, // A string representing the address to use to sign the psbt
    broadcast?: boolean // Whether to broadcast upon signing (default false)
 }
```
##### Response: 
```typescript
{
    psbt : string, //The hex encoded signed PSBT 
    txid ?: string // The transaction id as a hex-encoded string.
                   //  This is only returned if the transaction was broadcasted.
}
```

##### Example Request
  ```typescript
    const result = await window.OpenBitProvider.request("signPsbt", {
                "psbt": "7073627...12a34e000000",
                "signAtIndex": [0],
                "account": "tb1qpm2duck3g53gj7lm...fgj39g6wvw6m48",
                "network": "testnet",
                "broadcast": false
});
```   

##### Example Response

```typescript
{
    psbt: "70736274ff010071020000000...555d7cc9000000", 
    txid: "0200000000010191b2c...d7cc900000000" 
}
```
