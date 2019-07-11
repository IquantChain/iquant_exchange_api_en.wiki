# Currency tradePair

* Request Description: Get the current currency pair query order limit real-time data

* Request address: https://api.5iqt.org/api/trade/tradePair/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | ${path}| String | yes | Currency Pair Name (ETH_BTC),Please refer to the currency pair in the market table. |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean |Request success or not|
  | ret| String | corresponding code |
  | msg| String | prompt information|
  |minTradeNum|String |minimum order quantity|
  |minPrice|String |minimum order price|
  |currencyDigitalNum|Integer|order maximum number of decimal places|

* Example: https://api.5iqt.org/api/trade/tradePair/ETH_BTC?version=01

```
# request
   POST https://api.5iqt.org/api/trade/tradePair/ETH_BTC
## Request.params:
          version=01

# response
{
   "success": true,
   "ret": "200",
   "msg":"",
   "data":{
     "minTradeNum": "0.005",
     "minPrice":"0.00001",
     "currencyDigitalNum": 6
   }
}
```
