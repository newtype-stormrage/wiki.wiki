### This is Account APIs


network | uri
-- | --
Mainnet | POST https://explorerapi.wemix.com/api/ext/v1/accounts/balance
Testnet | POST https://explorerapi.test.wemix.com/api/ext/v1/accounts/balance

```
import requests

url = "https://api.luniverse.io/mx/v2.0/wallets/address/balance"

headers = {
    "accept": "application/json",
    "Authorization": "Bearer AUTH-TOKEN"
}

response = requests.get(url, headers=headers)

print(response.text)

```

Go to [Naxion Introduction](www.naxion.net)

 