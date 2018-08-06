# entrustedRecord

* Request Description: Get real-time data of my delegate record

* Request address: ttps://api.5iquant.org/api/trade/entrustedRecord/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String|yes|Currency Pair Name (ETH_BTC)|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure|
  | ret| String | corresponding code|
  | msg| String | prompt information|
  |addTime|String |transaction time|
  |buyOrderList|Array|Buy|
  |sellOrderList|Array|Sell Order|
  |price|String |price|
  |num|String |quantity|
  |type|String |type buy (buy) sell (sell)|

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/entrustedRecord/ETH_BTC
## request body:
  {
    "version":"01"
  };
# response
{
  "success": true,
  "ret": "200",
  "msg":"",
  "data":[
  "buyOrderList": [
      {
	"price": "0.521743",
	"num": "1.946",
	"type": "buy"
      }
    ],
    "sellOrderList": [
      {
        "price": "1.539656",
	"num": "1.397",
        "type": "sell"
      }
    ]
  ]
```
