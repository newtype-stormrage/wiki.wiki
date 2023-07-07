## Get Transaction Gas Fee

### Description
* Naxion Network 내의 자산 전송을 위한 Transaction 비용체크 기능
* Transaction gas fee 는 정확한 금액이 아닌 현재 예상되는 비용이며, 약간의 오차 범위가 존재한다.

### Request
* auth type : Bearer
* Bearer: { key: token, value: Access_Token, type: string}
* method type: POST
* Header : [ ]
* Body : Reference Request Body Elements table
* url protocol: https
* Host: API_END_POINT
* Port: PORT
* Path: openntes/v1/getgasfee

### Request Body Elements table
| Field  | Required | Type  | Description |
| ------------- | ------------- | ------------- | ------------- |
| node  | T | string | Default Value : Naxion |
| curtype  | T | string | Default Value : NXN |
| toemail  | T | string | Gas fee 요청을 하는 player’s email |
| toaddress  | T | string | Gas fee 요청을 하는 players’ naxion contract address |
| Amount | T | string | 자산 전송을 하려고하는 수량 |

### response
* Response type : string
* Response value : 자산 전송을 위한 Transaction Gas Fee 예상금액 

### Example code
**Dotnet**
```
var client = new HttpClient();
var request = new HttpRequestMessage(HttpMethod.Post, "API_ENDPOOINT/FUNCTION_PATH ");
request.Headers.Add("Authorization", "Bearer Bearer Access_Token ");
var content = new StringContent("{"node” : ”Naxion”,    ”curtype” : ”NXN”, “toemail” : “player’s Email” address” : ”Player’s Address,   ”amount” : ”1”}", null, "application/json");
request.Content = content;
var response = await client.SendAsync(request);
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

**NodeJS**
```
axios({
  method:: 'post',
url:: 'API_ENDPOINT/FUCTION_PATH',
headers:: {'Authorization': 'Bearer Access_Token'},
data: { node: “Naxion”, curtype: “NXN”, toemail: player’s email, toaddress: player’s Address, amount: amount to transfer}
});
```