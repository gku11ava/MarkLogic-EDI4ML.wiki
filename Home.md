# EDI4ML
EDI4ML is a set of custom XQuery libraries that can be used to parse an EDI ASC X12 document into a generic XML structure for storage and manipulation in MarkLogic and then convert the XML back into an EDI ASC X12 document.

The converted XML is quite generic and with nested elements that correspond to the EDI segment, field, component and sub-component constructs.  Once an EDI document has been converted to this generic XML structure, an XSL transform can be applied to build a context sensitive XML structure that adds meaning to the individual segments, fields, components and sub-components specific to a particular EDI format.

EDI4ML consists of 2 parts:
* a standalone set of library modules in src/modules/edi-parser 
* a local Roxy framework for testing the XQuery modules.

# Usage Examples
## Convert EDI X12 to a generic XML document
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

let $doc := fn:document-get("/tmp/myEDIdoc.edi")
return epx:edi-to-xml($doc, (), (), (), (), fn:false())
```
## Convert EDI X12 to generic XML with handling for Interchange, Functional Groups and Transaction Sets
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

let $doc := fn:document-get("/tmp/myEDIdoc.edi")
return epx:edi-to-xml($doc, (), (), (), (), fn:true())
```
## Convert EDI formatted XML to EDI X12
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

epx:xml-to-edi(fn:doc("/data/myEDI-XMLdoc.xml"))
```

# Installation
## EDI Libraries
The EDI4ML libraries are located in the /src/modules/edi-parser folder.
These libraries can be added to your code and made accessible to your XQuery modules via the following import statement:
import module namespace epx = "http://edi4ml/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";
## Roxy Test Framework
Functionality of the EDI4ML libraries can be verified through a test suite in the Roxy framework.
* Edit the deploy/build.properties file with the username, password and ports specific to your environment.
* Then configure your test instance by running ml local bootstrap
* Then deploy your modules and content by running `ml local deploy modules` and `ml local deploy content`
* Open a browser to your test instance `http://localhost:9120/test/`
* Deselect all except for edi-parser-commons and edi-parser-xml
* Press `Run Tests`