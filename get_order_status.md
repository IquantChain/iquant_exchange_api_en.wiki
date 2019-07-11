#Query order status

* Request description: According to the information (order id) returned when the order is placed, the user corresponding order information is obtained.

* Request address: https://api.5iqt.org/api/trade/getOrderStatus

* Request Type: POST

* Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|id|string|yes|order id, can be returned through the order interface|

* Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information, prompt order status |
|data| |Data|
|orderId| Integer|Order id|
|pairNames|String|Delegated currency pair name|
|type|string|delegation type (buy) |
|price|string|price|
|num|string|quantity|
|tradeNum|String|Number of transactions|
|closing|string|currency rate|
|addTime|13 bit timestamp|delegation time|

* Example:https://api.5iqt.org/api/trade/getOrderStatus?access_token=1ee6b4d9-28dd-40b7-8205-bbb20defsa542&version=01&id=1234

```
#request
  POST https://api.5iqt.org/api/trade/getOrderStatus
  #Request.params
    Access_token=1ee6b4d9-28dd-40b7-8205-bbb20defsa542&version=01&id=1234
#response
{
  "success": true,
  "ret": "200",
  "msg": "not sold",
  "data": {
           "closing": "0%",
           "addTime": 1534336668585,
           "orderId": 1197750,
           "price": "0.0001",
           "num": "1",
           "tradeNum": "0",
           "pairNames": "BCH_BTC",
           "type": "buy",
         }
}
```