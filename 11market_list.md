# market_list

* Request Description: Get market table data in real time

* Request address: https://api.5iquant.org/api/market/list

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  | success| Boolean | Request success or failure |
  | ret| String | corresponding code |
  | msg| String | prompt information |
  | data| Array | Get the data of the currency pairs in the market table |

* Example:

```
# request
   POST https://api.5iquant.org/api/market/list
   #Request.Body
   {
     "version":"01"
   };
```
```
# response
{
     "success": true,
     "ret": "200",
     "msg": "",
     "data": [
         "BTC_CNT",
         "ETH_CNT",
         "DASH_CNT",
         "BCH_CNT",
         "QTUM_CNT",
         "SKY_CNT",
     ]
}
```
