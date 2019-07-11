# market_history

* Request Description: Get K line graph data

* Request address: /api/market/history

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |symbol|String|yes|currency pair name|
  |resolution|Integer|yes|parameters in minutes (for example: 5-5 minutes, 15-15 minutes, 30-30 minutes, 60-1 hours, 1 day - 1440)|
  |from |String|yes|start time|
  |to |Stirng|yes|end time|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |s|String|expected value ok,error,no_data|
  |errmsg|String|Error Message Appears only when s=‘error’ |
  |seg|Array|Index 0 start time, index 1 is the end time, query is the K-line graph data of this time period|
  |t|Array|10-bit timestamp|
  |o|Array|Opening price|
  |c|Array|Closed price|
  |h|array|highest price|
  |l|Array|Low price|
  |v|array|volume|
  |nextTime|String|Time of the next K-line column If there is no data during the request, the status code is no_data|

* Example:https://api.5iqt.org/api/market/history?symbol=ETH_BTC&resolution=1440&from=1531238400&to=1532102400&version=01

```
# request
POST https://api.5iqt.org/api/market/history
#Request. params
    symbol=ETH_BTC&resolution=1440&from=1531238400&to=1532102400&version=01
# response
{
  "s": "ok",
  "seg":["2018-07-11 00:00:00","2018-07-21 00:00:00"],
  "t": [1531324800, 1531411200],
  "o": [0.0692500000, 0.0697720000],
  "c": [0.0687730000, 0.0709660000],
  "h": [0.0699440000,0.0856000000],
  "l": [0.0680340000, 0.0683060000],
  "v": [158.6020000000, 181.6840000000],
  "nextTime": null
}
```
