# myOrders

* Request Description: Get current commissioned real-time data

* Request address: https://api.5iquant.org/api/trade/myOrders/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String Type|Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |orderId|Integer|order number|
  |price|String|price|
  |num|String|quantity|
  |tradeNum|String|Number of transactions |
  |type|String|delegation type (sell/buy) |

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/myOrders/ETH_BTC
  #Request.Body
  {
    "access_token":"1ee6b4d9-28dd-40b7-8205-bbb20def1542",
    "version":"01"
  };
# response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":[
    {
		"orderId": 623437,
		"price": "0.325670",
		"num": "1.287",
		"tradeNum": "0.0",
		"type": "buy"
	}, {
		"orderId": 623436,
		"price": "1.968134",
		"num": "1.936",
		"tradeNum": "0.0",
		"type": "sell"
	}
      ]
}
```
