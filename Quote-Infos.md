# quote infos

* Request description：Obtain information on the price of all currencies on the market

* Request type：GET 

* Signature required：No 

* Request Url：https://api.5iquant.org/api/01/market/quoteInfos

* Request parameter: None

  | name| type| required| description|
  | :--- | :--- | :--- | :--- |

* Return value description：

  | name| type| description|
  | :--- | :--- | :--- |
  | success| boolean| Whether the request is successful or not |
  | ret| String| Prompt code |
  | msg| String| Hint information |
  | data| array| |
  | name| String| Market name|
  | latestPrice| String| Latest transaction price|
  | change24Hour| String| 24H increase|
  | low24Hour| String| 24H minimum transaction price|
  | buyFee| String| Buying fee|
  | minBuyFee| String|Minimum buying fee|
  | latestPriceUSD| String| The latest transaction price (US dollar)|
  | latestPriceCNY| String| The latest transaction price (RMB)|
  | currencyNames| String| The name of the currency can be used as a path parameter|
  | high24Hour| String| 24H highest transaction price|
  | currencyName| String|Currency pair name|
  | volume24Hour| String| 24H volume|
  | minSellFee| String| Minimum selling fee|
  | currencyId| String| Currency pair ID|
  | sellFee| String| Selling fee|
  | volumeCoin24Hour| String| 24H turnover|
  | mineMarketList| String| Mining area information|


* Example：

```
# Request
  GET https://api.5iquant.org/api/market/quoteInfos?version=01
##  Request.Body：

# Response
{
  "success": true,
  "ret": "200",
  "msg": "Query was successful",
  "data": {
    "marketList": [
      {
        "name": "CNT",
        "pair2List": [
          {
            "latestPrice": "0.37",
            "change24Hour": "0",
            "low24Hour": "0.37",
            "buyFee": "0.2",
            "minBuyFee": "0.0",
            "latestPriceUSD": "0.00",
            "latestPriceCNY": "0.00",
            "currencyNames": "IQT_CNT",
            "high24Hour": "0.37",
            "currencyName": "IQT/CNT",
            "volume24Hour": "0",
            "minSellFee": "0.0",
            "currencyId": 128,
            "sellFee": "0.2",
            "volumeCoin24Hour": "0"
          }
        ],
        "pairList": [
          {
            "latestPrice": "1",
            "change24Hour": "0",
            "low24Hour": "1",
            "buyFee": "0.2",
            "minBuyFee": "0.0",
            "latestPriceUSD": "0.00",
            "latestPriceCNY": "0.00",
            "currencyNames": "BTC_CNT",
            "high24Hour": "1",
            "currencyName": "BTC/CNT",
            "volume24Hour": "0",
            "minSellFee": "0.0",
            "currencyId": 126,
            "sellFee": "0.2",
            "volumeCoin24Hour": "0"
          }
        ]
      }
    ],
    "mineMarketList": [
      {
        "pairList": [
          {
            "latestPrice": "0.0000181",
            "change24Hour": "0",
            "low24Hour": "0.0000181",
            "buyFee": "0.2",
            "minBuyFee": "0.0",
            "latestPriceUSD": "0.15",
            "latestPriceCNY": "1.01",
            "currencyNames": "IQT_BTC",
            "high24Hour": "0.0000181",
            "currencyName": "IQT/BTC",
            "volume24Hour": "0",
            "minSellFee": "0.0",
            "currencyId": 34,
            "sellFee": "0.2",
            "volumeCoin24Hour": "0"
          }
        ]
      }
    ]
  }
}
```
# Get currency pair quotes

* Request description：Get quote information for a currency pair in the market

* Request type：GET 

* Signature required：No 

* Request Url：https://api.5iquant.org/api/01/market/currencyQuote

* Request parameter: 

  | name| type| required| description|
  | :--- | :--- | :--- | :--- |
  | currencyId | String | Yes | Currency pair ID, can be viewed through <Quote Information> |

* Return value description：

  | name| type| description|
  | :--- | :--- | :--- |
  | success| boolean| Whether the request is successful or not |
  | ret| String| Prompt code |
  | msg| String| Prompt message |
  | data| array| |
  | latestPrice| String| Latest transaction price|
  | change24Hour| String| 24H increase|
  | high24Hour| String| 24H highest transaction price|
  | low24Hour| String| 24H minimum transaction price|
  | volume24Hour| String| 24H volume|
  | volumeCoin24Hour| String| 24H turnover|
  | currencyIdentity| String| Currency pair name|
  | currencyId| String| Currency pair ID|
  | latestPriceUSD| String| The latest transaction price (US dollar)|
  | latestPriceCNY| String| The latest transaction price (RMB)|


* Example：

```
# Request
  GET https://api.5iquant.org/api/market/currencyQuote?currencyId=36&version=01
##  Request.Body：

# Response
{
  "success": true,
  "ret": "200",
  "msg": "Query was successful",
  "data": {
    "latestPrice": "0.510166",
    "change24Hour": "0.00",
    "high24Hour": "0.510166",
    "low24Hour": "0.510166",
    "volume24Hour": "2.618",
    "currencyIdentity": "ETH/BTC",
    "latestPriceUSD": "4200.98",
    "currencyId": 36,
    "volumeCoin24Hour": "1.335615",
    "latestPriceCNY": "28508.45"
  }
}
```
