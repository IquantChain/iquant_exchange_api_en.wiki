# Latest Deal

* Request Description: Get my latest transaction real-time data

* Request address: https://api.5iqt.org/api/trade/theLastDeal/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | ${path}| String | yes | Currency Pair Name (ETH_BTC) |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success | Boolean | Request success or failure |
  | ret | String | response code |
  | msg | String | Tips |
  |addTime|String |transaction time|
  |money|String |amount|
  |price|String |price|
  |num|String |quantity|
  |type|String |type buy (buy) sell (sell)|

  * Example:https://api.5iqt.org/api/trade/theLastDeal/ETH_BTC?version=01

```
# request
  POST https://api.5iqt.org/api/trade/theLastDeal/ETH_BTC
## request params:
     version=01
# response
{
  "success": true,
  "ret": "200",
  "msg":"",
  "data":[
    {
       "addTime": "18:08:35",
	"money": "0.536317",
	"price": "1.536725",
	"num": "0.349",
	"type": "buy"
    }
  ]
```
