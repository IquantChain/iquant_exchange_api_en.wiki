Coin asset

* Request Description: Query asset information in all currency markets

* Request Type: POST

* Request address: https://api.5iqt.org/api/assets/iqtCurrencyUser

* Request parameters: None

  | Name | Type | Must lose | Description|
  | :--- | :--- | :--- | :--- |

* Return value description:

  | Name | Type | Description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| string | corresponding code |
  | msg| string | prompt information |
  | data| array of string types | |
  | num| string | available amount |
  | assetName| string | currency name |
  | frozenNum| string | frozen amount |
  | caculateTotalAsset| array of string types | |
  | USD| String | Total amount converted to US dollars |
  | num| string | total amount |
  | CNY| String|Total amount converted to RMB|

* Example:https://api.5iqt.org/api/assets/iqtCurrencyUser?version=01&access_token=12e6b4d9-28cd-40b7-8205-bbb20def1245

```
# request
  POST https://api.5iqt.org/api/assets/iqtCurrencyUser
## Request. params:
       version=01&access_token=12e6b4d9-28cd-40b7-8205-bbb20def1245

# response
{
  "success": true,
  "ret": "200",
  "msg": "Query succeeded",
  "data": {
    "data": [
      {
        "num": "9999997626.19375337",
        "assetName": "BTC",
        "rrozenNum": "3185.99700929"
      },
      {
        "num": "9999999521.509",
        "assetName": "ETH",
        "rrozenNum": "577.037"
      },
      {
        "num": "9999999632.8",
        "assetName": "IQT",
        "rrozenNum": "975.9"
      }
    ],
    "caculateTotalAsset": {
      "USD": "1843783146461525.77771894",
      "num": "223908729030.2574376",
      "CNY": "12512185522841001.86817530"
    }
  }
}
```