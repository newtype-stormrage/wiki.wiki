## Get Assigned Token Information

### Description
* The information of Tokens held in my account
* Users who have signed up for SIZN3 can retrieve SIZN3 tokens by default. 
* When creating a Custom Token, you can also retrieve information of the Custom Token


### Request
* auth type : bearer
* Bearer: { key: token, value: Access_Token, type: string}
* method type: GET
* Header : [ ]
* Body : [ ]
* url protocol: https
* Host: API_END_POINT
* Port: PORT
* Path: openntes/v1/gettokeninfobyowner


### Response
* Response type : JSON
* Response value :

{
    "id": 1,
    "status": true,
    "node": "Naxion",
    "type": "Erc20",
    "name": "Ublox Nitrogen",
    "symbol": "Ubn",
    "owneremail": "NetworkMaster",
    "owneraddress": "NetworkMasterAddress",
    "contractaddress": ”contract Address",
    "TxHash": "NetworkMasterTxHash",
    "AffiliateId": "Developer’s Email",
    "created_at": "2023-05-26T05:19:20Z",
    "updated_at": "2023-05-26T05:19:20Z"
}


### Response Elements
Field | Type | Description
-- | -- | --
id | Integer | Token Index Number
status | boolean | The activation status of the Token
node | string | The information of the blockchain network where the Token is created
type | string | The standard information of the Token
name | string | The name of the Token
symbol | string | Symbol of Token, e.g., abbreviation of token
owneremail | string | The email of the creator of the Token
owneraddress | string | The address of the creator of the Token
contractaddress | string | Token Contract Address
TxHash | string | Transaction identification number issued during the creation of the   Token
AffiliatedId | string | The information of the developer related to the creation of the Token
created_at | date | The creation date of the Token
updated_at | date | The modification date of the Token


### Example code

**Dotnet**

```
var client = new HttpClient();
var request = new HttpRequestMessage(HttpMethod.Get, "API_ENDPOOINT/FUNCTION_PATH");
request.Headers.Add("Authorization", "Bearer Access_Token");
var content = new StringContent("", null, "text/plain");
request.Content = content;
var response = await client.SendAsync(request);
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

**NodeJS**
```
axios({
  method:: 'get',
url:: 'API_ENDPOINT/FUNCTION_PATH',
headers: {'Authorization': 'Bearer Access Token'}
});

```