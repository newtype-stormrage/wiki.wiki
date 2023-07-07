## Welcome Function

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
**Dotnet**

```
var client = new HttpClient();
var request = new HttpRequestMessage(HttpMethod.Get, "API_ENDPOINT");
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
  url:: 'API_ENDPOINT',
});
```

