# My historical transaction

* Request Description: Get real-time data of my historical transactions

* Request address: https://api.5iquant.org/api/trade/iqtexHistoryTradeList

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :---| :---| :---| :---|
  | start| Number| no| page load,The default value is 0|
  | limit| Number| no| How many data per page,The default value is 10|
  | currencyId| Number| no| pass the corresponding currencyId (currency pair Id) according to user requirements,The default value is 0|
 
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
  |price|String|price|
  |num|String|quantity|
  |fee|String|handling fee|
  |type|String|type buy (buy) sell (sell)|
  |pairName|String|currency pair name|
  |turnover|String|transaction amount|
  |tradeId|Integer|OrderId|
  |nowTime|Long|transaction time|

* Example:

```
# request
  POST https://api.5iquant.org/api/trade/iqtexHistoryTradeList
  #Request.Body
  {
    "access_token":"1ee6b4d9-28dd-40b7-8205-bbb20def1542",
    "start":"0",
    "limit":"10",
    "currencyId":"0"，
    "version":"01"
  };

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
    "data":
    {
        "pageNumber": 1,
		"pageSize": 10,
		"startIndex": 0,
		"totalPage": 1950,
		"totalCount": 19497,
		"data": [{
			"price": "0.0000084",
			"num": "0.9",
			"fee": "0.00000002",
			"type": "sell",
			"pairName": "IQT/BTC",
			"turnover": "0.00000756",
			"nowTime": 1533095757621
		}],
		"navigatePages": 5,
		"navigatepageNums": [1, 2, 3, 4, 5]
  }
```
