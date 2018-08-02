# API call instruction

1. All requests based on the Https protocol should set the request header Content-Type to: 'application/json'.

2. All input and output data are in JSON format.

3. Access the root URL: https://api.5iquant.org

4. Personal information API, transaction API, and asset API related interfaces require login information. The login information data is placed in the public parameter of the HTTP request, and the authorization is the signature result string. 

5. Must declare the request header information: Accept-Language: en (English) or zh (Chinese)

6. Access to the market API requires a public request to carry a public request parameter. See the public parameter API and the corresponding API for details.

7. Request submission frequency: 20 times per IP per IP (for transaction and account API); no restrictions on market API**

## /oauth/token

To get a token, you need to log in to [iquant] (https://api.5iquant.org/ or https://ex.5iquant.org) and get access\_token in "My - Security Settings - Get Token".

>access\_token: Mark the login information of the API caller


**Note: access\_token is equivalent to your login information. For your user information and asset security. After access\_token expires, you need to re-acquire your login information.
