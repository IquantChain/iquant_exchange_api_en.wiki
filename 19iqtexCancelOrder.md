# iqtexCancelOrder

* Request Description: Withdrawal

* Request address: https://api.5iqt.org/api/trade/iqtexCancelOrder

* Request Type: POST

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  |orderId|String|yes|order number of order to be revoked|

* Return value description:

  | name | type | description |
  | :--- | :--- | :--- |
  |success|Boolean|Request success or not|
  |ret|String|corresponding code|
  |msg| String | prompt information|

* Example:https://api.5iqt.org/api/trade/iqtexCancelOrder?access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&orderId=1&version=01

```
# request
POST https://api.5iqt.org/api/trade/iqtexCancelOrder
#Request. params
   access_token=1ee6b4d9-28dd-40b7-8205-bbb20def1542&orderId=1&version=01


# response
{
   "success": true,
   "ret": "200",
   "msg": "Undo successfully",
   "data": {}
}
```
