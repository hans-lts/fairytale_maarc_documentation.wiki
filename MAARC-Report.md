This is the raw data of the submitted MAARC report. When a [report packet](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Report-Packet) is parsed, the MAARC report can be found nested below the `REPORT_DATA.VA_REPORT` object.

**Important note regarding data types:**
All values are shipped as string even though there are underlying data types. You will need to check the [data dictionary](#) to find out what the intended data type is.

**Important note null values:**
All empty strings represent a `null` value
### Properties

##### `CC_AP_RPT_ID` *string*

The unique report number

##### `CC_RECEIVED_TYPE_CD` *string*

The source of this report 

Possible values:

|Value | Description   | 
|---|---|
|  01 | PHONE  | 
|  02 | WEB  |
|  03 | OHFC Incident Report  |

##### `CC_RECEIVED_TYPE_DESC` *string*

The description of the source code

##### `RECEIVED_DT` *string*

The date/time when the report was received by DHS

##### `LIA_CONTACT` *object*

Civil Lead investigative agency contact information. See [LIA contact model](#) for more.

##### `REPORTER` *object*

The reporting party for this report. See [Reporter model](#) for more.


So forth and so-on...