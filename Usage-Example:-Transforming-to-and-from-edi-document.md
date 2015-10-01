The /src/transforms folder includes several sample transformations.

# Transform Implementation Acknowledgement XML from EDI 999 in generic edi-document format
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/edi/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

xdmp:xslt-invoke("/transforms/raw999-to-xml.xslt",
  document{epx:edi-to-xml(fn:doc("/sample999.txt"), (), (), (), (), fn:false())})
```
# Transform Implementation Acknowledgement XML from EDI 999 in parsed edi-document format
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/edi/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

xdmp:xslt-invoke("/transforms/edi999-to-xml.xslt",
  document{epx:edi-to-xml(fn:doc("/sample999.txt"), (), (), (), (), fn:true())})
```
# Transform Implementation Acknowledgement XML to EDI 999 in generic edi-document format
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/edi/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

let $transformed-doc := xdmp:xslt-invoke("/transforms/raw999-to-xml.xslt",
  document{epx:edi-to-xml(fn:doc("/sample999.txt"), (), (), (), (), fn:false())})
return xdmp:xslt-invoke("/transforms/999xml-to-raw-edi.xslt", $transformed-doc)
```
# Transform Implementation Acknowledgement XML to EDI 999 in parsed edi-document format
```
xquery version "1.0-ml";
import module namespace epx = "http://edi4ml/edi/parser/xml" at "/modules/edi-parser/edi-parser-xml.xqy";

let $transformed-doc := xdmp:xslt-invoke("/transforms/edi999-to-xml.xslt",
  document{epx:edi-to-xml(fn:doc("/sample999.txt"), (), (), (), (), fn:true())})
return xdmp:xslt-invoke("/transforms/999xml-to-edi.xslt", $transformed-doc)
```