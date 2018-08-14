# My delegate record

* Request Description: Get the user's delegate record

* Request address: https://api.5iquant.org/api/trade/myDelegations

* Request Type: POST

* Request parameters:

  | Name | Type | Must lose | Description|
  | :--- | :--- | :--- | :--- |
  |start|Number|Non-transfer|Page load, default is 0|
  |limit|Number|Non-transfer|How many data per page, the default is 10|
  |currencyName|String|Non-required|The corresponding currencyName (currency pair name) can be passed according to user requirements.
  |type|String|Non-transfer|You can pass the corresponding order type according to user requirements, and do not enter the default check all. eg. ​​sell, buy|
  |status|String|Non-transfer|You can pass the corresponding order status according to user requirements, and do not enter the default check all. Withdraw -1, the pending order was not filled 0, part of the transaction was 1, and the transaction was completed 2|

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|string|corresponding code|
  |msg| string | prompt information|
  |pageNumber|integer|current page count|
  |pageSize|integer|number per page|
  |startIndex|integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|integer|total number of records|
  |orderId|string|order id|
  |pairName|string|trusted currency pair name|
  |pairNames|String|Delegated currency pair name|
  |type|string|delegation type (buy) |
  |price|string|price|
  |num|string|quantity|
  |tradeNum|String|Number of transactions|
  |closing|string|currency rate|
  |addTime|13 bit timestamp|delegation time|
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|

* Example:

```
#request
  POST https://api.5iquant.org/api/trade/myDelegations

  #Request.Body
    Access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&version=01&start=0&limit=10&currencyName=LTC_USDT&status=2&type=buy

#response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":{
    "pageNumber": 1,
    "pageSize": 10,
    "startIndex": 0,
    "totalPage": 0,
    "totalCount": 1,
    "data":[
        {
          "orderId": 11001,
          "pairName": "LTC/USDT",
          "pairNames": "LTC_USDT",
          "type": "buy",
          "price": "1.85225",
          "num": "1.85",
          "tradeNum": "1.85",
          "closing": "100%",
          "addTime": 1532595786579,
          }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```