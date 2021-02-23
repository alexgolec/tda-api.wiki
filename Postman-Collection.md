
# Download postman here : https://www.postman.com/downloads/

### Postman Collection : https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/tdameritrade-api.postman_collection.json

### Postman Env : https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/tdameritrade-public-example.postman_environment.json

## Import Postman Collection

Import `tdameritrade-api.postman_collection.json` to your postman using the import feature.

Example SS:
<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/import-collection.png" width="400" height="400">

Now you should see the collection in your left navigation, expand the collection for further details.

Example :
<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/api-description.png" width="400" height="400">

## Import Environment

Import `tdameritrade-public-example.postman_environment.json` to postman.

1. Navigate to top right for `Manage Environment`
<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/manage-env.png" width="400" height="400">

2. Bottom right should have an import button <img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/import-env.png" width="400" height="400">

3. Select tdameritrade-public and make a copy for your personal settings and set the envs. More information on the envs can be found in the collection description.
   
## Retrieve Access Token and Set refresh_token to TD_REFRESH_TOKEN env
1. Navigate to `Get Access Token` requests and use the OAuth2 `Get New Access Token`. This will take you through the OAuth2 flow and upon successful login should retrieve the access token and refresh token.

<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/get-access-token.png" width="400" height="400">

2. Navigate to `Manage Token` to see your refresh_token

<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/manage-env.png" width="400" height="400">

3. Set TD_REFRESH_TOKEN env by right clicking on the refresh_token selection from your Manage Token drop-down

<img src="https://huyzey-public-junk-bucket.s3.us-east-2.amazonaws.com/set-refresh-token.png" width="400" height="400">

## Sample Request

Navigate to stock orders and `Open Long Stock Limit` and hit send. Request will send an order of single share at .01 limit price for TEST_SYMBOL