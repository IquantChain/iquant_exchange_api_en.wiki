# My current assets

* Request Description: Get real-time data of current assets

* Request address: https://api.5iqt.org/api/trade/myAssets/${path}

* Request Type: POST

* Stitching parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |${path}|String |Non-Fixed|Currency Pair Name (ETH_BTC)|

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String| prompt information|
  |AssetBalance|String|quantity|
  |AssetFrozon|String|freeze quantity|
  |name|String|currency name|

* Example:https://api.5iqt.org/api/trade/myAssets/ETH_BTC?access_token=1eee6b4d9-28dd-40b7-8205-bbb20def1549&version=01

```
# request
  POST https://api.5iqt.org/api/trade/myAssets/ETH_BTC
  #Request. params
    access_token=1eee6b4d9-28dd-40b7-8205-bbb20def1549&version=01

# response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":[{
      "AssetBalance": "8888.13115195514",
      "AssetFrozon": "0.008516992",
      "name": "BTC"
  }, {
      "AssetBalance": "9999999502.813",
      "AssetFrozon": "589.48",
      "name": "ETH"
  }
      ]
    }
```
