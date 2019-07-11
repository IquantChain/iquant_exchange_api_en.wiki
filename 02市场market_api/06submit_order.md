#submitOrder

* Request Description: Order

* Request address: https://api.5iqt.org/api/trade/submitOrder

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | price|String|yes| transaction price|
  | num|String|yes| number of transactions|、
  | type|String|yes | transaction type buy (buy) sell (sell)|
  | currencyName|String|yes|currency Name|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|、
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |data| collection |data for querying order status|

* Example:https://api.5iqt.org/api/trade/submitOrder?access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&version=01&currencyName=ETH/BTC&num=2000&price=2&type=buy

```
# request
POST https://api.5iqt.org/api/trade/submitOrder
#Request.params
  access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&version=01&currencyName=ETH/BTC&num=2000&price=2&type=buy


# response
{
   "success": true,
   "ret": "200",
   "msg": "submitOrderSucceeded",
   "data": {
               1234
           }
}
```
