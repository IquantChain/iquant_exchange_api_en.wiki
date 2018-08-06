# myTrades

* Request Description: Get current transaction real-time data

* Request address: https://api.5iquant.org/api/trade/myTrades/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String|yes|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |addTime|String|transaction time|
  |money|String|amount|
  |price|String|price|
  |num|String|quantity|
  |type|String|delegation type (buy) |
  |pairName|String|currency pair|

  *Example:

```
# request
  POST https://api.5iquant.org/api/trade/myTrades/ETH_BTC
  #Request.Body
  {
    "access_token":"1ee6b4d9-28dd-40b7-8205-bbb20def1542",
    "version":"01"
  };

# response
{
  "success": true,
  "ret": "200",
  "msg": "Query was successful",
  "data":[{
		"addTime": "2018-07-31 18:08:35",
		"money": "0.536317",
		"price": "1.536725",
		"num": "0.349",
		"type": "sell",
		"pairName": "ETH/BTC"
	}, {
		"addTime": "2018-07-31 18:08:27",
		"money": "0.572529",
		"price": "0.521904",
		"num": "1.097",
		"type": "buy",
		"pairName": "ETH/BTC"
	}]
 }
```
