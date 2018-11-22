# public parameter

* Request description: access to iquant all API interfaces need to carry public request parameters

* Request Type: POST Request

* Request parameters:

  | name | type | required | description |
  | :--- | :--- | :--- | :--- |
  | Accept-Language|String|Request Header | Initial value en (English) or zh (Chinese), set language|
  | sign|String|Request Header | sign|
  | timeStamp|String|Request Header | Time stamp for sign generation, in milliseconds|
  |version|String|Common Parameters|Current API Version Number，01|
  |access_token|String|Common Parameters|This field is required for the api to be logged in. For details, please refer to each api interface.|

* Response parameters
  
  | name| type| description|
  | :--- | :--- | :--- |
  | success| boolean| Whether the request is successful or not |
  | ret| String| Prompt code |
  | msg| String| Hint information |
  | data| array| Response data<T> |