## 401

If you receive a 401 error code there are two likely reasons:
#### Your key is invalid/expired for the provided ORI

Check with your [dashboard](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Environments) and ensure the API key matches the ORI you sent and that it is not expired. You can renew your key at the dashboard if needed.
#### The request body was not formatted properly

If your request body is malformed, the authentication process does not complete and you are greeted with a 401 error.

## 404

The resource you're requesting could not be found. Often times an incorrectly typed URL or endpoint.