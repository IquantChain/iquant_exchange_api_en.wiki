# iqtexHistoryOrderList

* Request Description: Get my history commissioned real-time data

* Request address: https://api.5iqt.org/api/trade/iqtexHistoryOrderList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |start|Number|no|page load, default 0|
  |limit|Number|no|How many data per page,default 10|
  |currencyName|String|no|pass the corresponding currencyName (currency pair Name) according to user requirements,Default check all.|
  |status|String|no|order status, if not entered, the default check status is executed order.Status: -1 is revocation, 2 is full transaction|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |pageNumber|Integer|current page count|
  |pageSize|Integer|number per page|
  |startIndex|Integer|start index|
  |totalPage|Integer|Total Pages|
  |totalCount|Integer|total number of records|
  |closing|String|currency rate|
  |addTime|Long|delegation time|
  |price|String|price|
  |num|String|quantity|
  |tradeNum|String|Number of transactions |
  |pairNames|String|Delegated currency pair name|
  |type|String|delegation type (buy) |
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|

* Example:https://api.5iqt.org/api/trade/iqtexHistoryOrderList?access_token=1e26b4d9-28dd-40b7-8205-bbb20def1542&start=0&limit=10&currencyName=LTC/USDT&version=01

```
#request
  POST https://api.5iqt.org/api/trade/iqtexHistoryOrderList
  #Request. params
    access_token=1e26b4d9-28dd-40b7-8205-bbb20def1542&start=0&limit=10&currencyName=LTC/USDT&version=01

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
    "totalCount": 0,
    "data":[
        {
          "addTime": 1532595786579,
          "closing": "100%",
          "num": "1.85",
          "pairNames": "LTC_USDT",
          "price": "1.85225",
          "tradeNum": "1.85",
          "type": "buy"
          }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```
