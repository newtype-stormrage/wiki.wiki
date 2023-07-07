# Welcome Function

### Description
* API 서버 체크
* End-Point 적합화 체크

### Request
* auth type : No Auth,
* method type : GET,
* header : [ ],
* body : [ ] ,
* url protocol: https,
* host : API_END_POINT,
* port : PORT,
* path : 

### response
* Response type : string
* Response value : Welcome Message

### Example code
Dotnet
`POST https://explorerapi.wemix.com/api/ext/v1/accounts/balance
api-key: 1ba5e446edf1997f67b51bf9e60b3fbba6fa1bf84301115292805d7e24f43539
Content-Type: application/json

{
    "addresses" : [
                "0xD2Aa473e162fb6B4CecD84BebbAD8Eb0814da2d5",
                "0xF14a18eBdD6755e2831049c54dEcc868d600bA86"
    ]
}`

