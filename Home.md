### Overview
OpenBit supports Dapps in connecting Bitcoin and EVM accounts.

### BTC Provider object
To determine if OpenBit has been loaded, check `window.OpenBitProvider`, window.OpenBitProvider helps you make requests from Dapps to OpenBit.
This object implements the `.request ` method standard from [Modern Wallet APIs proposal](https://github.com/stacksgov/sips/pull/166). 

Simply provide the method name and any necessary parameters. For example, use `getAddress` to connect with OpenBit.


`const accounts = await window.OpenBitProvider.request("getAddresses");`     

### Methods

#### getAddresses
 Your application can use the getAddresses method to request a connection to the OpenBit wallet, prompting users to share their Bitcoin addresses.
##### Name : `getAddresses`
##### Parameters: None

Example Request
  `const accounts = await window.OpenBitProvider.request("getAddresses");`     

Example Response

`[
     {
        "address": "bc1p069mzajvlptd2g5nt6r47spncdckm4l0nmng8mgxkdjwd240kj4sxywcq8",
       "publicKey": "0252ae69e5db120ddf6778d267ce1d4ef716add84e4da0d4c04452976e53a172a7",
       "isTestnet": false,
        "addressType": "p2tr"
   },
    {
         "address": "bc1qaq6keym5rzlec6lu4ylac92gy6qv3w65887pre",
        "publicKey": "02bab1b2aacc3515e1ae3bac1f099a21611fca0c53063c16da57ae6950d302d0eb",
       "isTestnet": false,
        "addressType": "p2sh"
   }
]`

