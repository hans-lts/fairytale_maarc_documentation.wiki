The report packet is a top-level object which can contain a MAARC report and an accompanying PDF file.

### JSON model

```js
"VA_REPORTS": [
     {
	"REPORT_DATA": 
        {
	     "VA_REPORT": {...}
	},
	"REPORT_PDF": "pdf_bytes"
    }
]            
```

### Properties

##### `REPORT_DATA` *object*

The `REPORT_DATA` property contains a singular child object, `VA_REPORT`, which represents the raw data of a MAARC report. See 
[MAARC report model](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/MAARC-Report) for more information.

##### `REPORT_PDF` *[string, null]*

If present, the contents are a PDF of the MAARC report stored in a stringified byte array.

#### Related

[Extracting the PDF](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Report-PDF)

[MAARC report model](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/MAARC-Report)