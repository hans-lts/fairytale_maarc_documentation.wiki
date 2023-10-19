> /v1/retrieveJsonPackage

Packages are the primary container for individual MAARC reports. When you request the MAARC reports for your agency, all available reports will be provided to you in a Report Package.

## Report package response

The report package response contains several levels of nested singular objects with the final level containing the actual data we care about.

```javascript
{
    "RetrieveJsonPackageResponse": {
        "body": {
            "status_code": "200",
            "status_description": "SUCCESS",
            "bca_ori_id": "TESTMN0000000",
            "report_id": "081652216BE33F10E063DF59D80AC08F",
            "json_package_base64": "eyJWQV9SRVBPUlRTIjpudWxsfQ=="
        }
    }
}
```

> *The content of `body` is all you will actually need* here


## Report package body

Once you parse out the overhead data and get to the `body` section, you will find some data mirrored back to you about your ORI and the status of your request along with a base64 encoded object representing the actual list of available reports *(finally!)*

### Properties

##### `status_code` *string*

HTTP status code of the request you got back

##### `status_description` *string*

Plaintext representation of the `status_code`

##### `bca_ori_id` *string*

The ORI you provided in your initial request

##### `report_id` *string*

A unique identifier for this request

##### `json_package_base64` *string*

A base64 encoded JSON object representing the **Report package model**. Once decoded, you can check if there are any reports available for your agency.

## Report package model

The report package model is the actual list of  [report packets] available for your ORI.

### Properties

##### `VA_REPORTS` *[array, null]*

Array of [report packets]. If no reports are ready, this value will be null.

## POST  - `/v1/retrieveJsonPackage`

Returns a series of nested objects ultimately revealing a base64 encoded string representing an object possibly containing an array of reports ready for your agency.

#### Request body

The request body must be formatted with the following mandatory field

```javascript
{    
     "bca_ori_id": "{agency_ori}"
}
```

#### Request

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

#### Response

```javascript
{
    "RetrieveJsonPackageResponse": {
        "body": {
            "status_code": "200",
            "status_description": "SUCCESS",
            "bca_ori_id": "{agency_ori}",
            "report_id": "081652216BE33F10E063DF59D80AC08F",
            "json_package_base64": "eyJWQV9SRVBPUlRTIjpudWxsfQ=="
        }
    }
}
```

#### Related
[Authenticationl]
[Report packets]