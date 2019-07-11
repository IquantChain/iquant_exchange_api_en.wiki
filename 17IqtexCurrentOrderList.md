# IqtexCurrentOrderList

* Request Description: Get my current commissioned real-time data

* Request address: https://api.5iqt.org/api/trade/iqtexCurrentOrderList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |start|Integer|no|page load,The default value is 0|
  |limit|Integer|no|How many data per pageThe default value is 10|
  |currencyName|String|no|pass the corresponding currencyName (currency pair name) according to user requirements,Default check all|
  |status|String|no|order status, if not entered, the default check status is executed order.Status: 0 is a pending order, 1 is a partial transaction|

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
  |closing|String|Bid rate|
  |addTime|Long|delegation time|
  |orderId|Integer|order number|
  |price|String|price|
  |num|String|quantity|
  |type|String|delegation type (buy) |
  |pairName|String|trusted currency pair name|
  |navigatePages|Integer|Navigation Page Numbers|
  |navigatepageNums|Array|All Navigation Page Numbers|

* Example:https://api.5iqt.org/api/trade/iqtexCurrentOrderList?access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&start=0&limit=10&currencyName=0&version=01

```
# request
  POST https://api.5iqt.org/api/trade/iqtexCurrentOrderList
  #Request.params
    access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&start=0&limit=10&currencyName=0&version=01

# response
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
        "closing": "0%",
        "addTime": 1532946374463,
        "orderId": 623550,
        "price": "0.8358252",
        "num": "0.3",
        "pairNames": "IQT_BTC",
        "type": "sell"
      }
      ],
    "navigatePages": 5,
    "navigatepageNums":[]
    }
  }
```
