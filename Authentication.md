You'll need to authenticate your requests to access any of the endpoints in the DHS API. In this guide, we'll look at how authentication works.

#### Prerequisites

 - Your IP has been added to the state's firewall
 - The state certificate has been installed
 - Your generated certificate has been exchanged with the state and is available

Once these prerequisites have been completed, you are ready to send an authenticated request to the API.

#### API Key

When connecting to the API you will need an API key. You can generate or retrieve an API token from the relevant [DHS dashboard]. The API key should be included in your request under the "API_KEY" header.

##### Example

```powershell
Invoke-WebRequest `
-Method POST `
-Uri https://extsvcs-atst.dhs.state.mn.us/v1/retrieveJsonPackage `
-Certificate (Get-PfxCertificate {your_keystore_path}) `
-ContentType application/json `
-Headers @{
	'API_KEY' = '{api_key}'
} `
-Body (@{bca_ori_id = "{agency_ori}"} | ConvertTo-Json)
```

#### Related

[Error codes](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Errors)

[Request body format](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Report-Package#request-body)