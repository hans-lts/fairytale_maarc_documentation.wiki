You may want to access the PDF or make it available to your agency, you'll need write the string to your filesystem.

Although there are many ways to accomplish this based on the framework/language you're using, here is an example of how this could be done in C#:

```csharp
using System.IO;

// Defines a path we know exists and we have permission to write to
string someValidPath = "C:\\temp\\maarc_report.pdf";

// The report_pdf property pulled from the response
string pdfStringFromResponse = "..."

// Transform into a byte array
byte[] bytes = Encoding.ASCII.GetBytes(pdfStringFromResponse);


// Write the contents of the array to disk
using (var writer = new BinaryWriter(File.OpenWrite(someValidPath)))  
{  
    try  
    {  
        writer.Write(bytes);  
        writer.Flush();  
        writer.Close();  
    }  
    catch (Exception ex)  
    {  
        _logger.LogError("Could not save PDF {name}");  
    }  
}

// ...any other operations
```

#### Related

[Report packet](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/Report-Packet)

[MAARC report model](https://github.com/hans-lts/fairytale_maarc_documentation/wiki/MAARC-Report)