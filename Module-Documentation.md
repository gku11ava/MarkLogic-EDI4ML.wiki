# edi-parser-commons.xqy
This module contains constants and shared functions used to parse EDI documents into XML and back.

## Debugging
The edi-parser-commons library produces debug output via trace events at 2 different levels:
* edi-parser-util - tracks when each edi-parser-commons function is called
* edi-parser-util-detail - tracks the parameters passed into the called function

## Dependancies
None

## Module Namespace
http://edi4ml/edi/parser/commons

## Functions
### epc:build-delimiter-map($map)
Creates a map defining the different delimiters used to parse or build an EDI document from the provided map.  Any missing delimiter types in the provided map are replaced with the default values specified in the edi-parser-commons.xqy module.

**Parameters**

map - a map containing predefined delimiter values.  May be provided as either an empty map or an empty sequence.

**Returns**

a map that contains the merged delimiter values specified in the provided map and in edi-parser-commons.xqy.

### epc:build-delimiter-map($segment, $field, $component, $sub-component)
Creates a map defining the different delimiters used to parse or build an EDI document.  Any empty delimiter types in the function call are replaced with the default values specified in the edi-parser-commons.xqy module.

**Parameters**

segment - the delimiter that will be used to separate segments in the EDI document.  Defaults to ~

field - the delimiter that will be used to separate fields in an EDI document.  Defaults to *

component - the delimiter that will be used to separate components in an EDI document.  Defaults to :

sub-component - the delimiter that will be used to separate sub-components in an EDI document.  Not used by default.

**Returns**

a map that contains the delimiter values that will be used

### epc:tokenize($string, $delimiter)
Extension of the base tokenize XQuery method with built-in handling for reserved regex characters.

**Parameters**

string - the string that will be tokenized
delimiter - the delimiter that will be used to tokenize the string

**Returns**
A sequence of 1 or more tokens extracted from the provided string

# edi-parser-xml.xqy
This module contains functions used to convert an EDI x12 document to XML format or XML into EDI x12.

## Debugging
The edi-parser-xml produces debug output via trace events at 3 different levels:
* edi-parser-xml - tracks when each edi-parser-xml function gets called
* edi-parser-xml-detail - provides the parameters that are provided when a function is called
* edi-parser-xml-document - provides any input/output documents to a function (EDI or XML)

## Dependancies
edi-parser-commons.xqy

## Module Namespace
http://edi4ml/edi/parser/xml

## Functions
### epx:edi-to-xml($document, $segment, $field, $component, $sub-component, $parse-headers)
Convert the provided EDI X12 document into an XML document using the provided delimiters.

Additional output can be added to the XML document for debugging purposes by setting the EDI-PARSER-DEBUG server field value to true.  This will:
* Include the original segment text for each segment
* Include any errors/warnings encountered during the conversion

**Parameters**

document - the EDI X12 document to parse

segment - the segment delimiter.  Defaults to ~

field - the field delimiter.  Defaults to *

component - the component delimiter.  Defaults to :

sub-component - the sub-component delimiter. Not used by default

parse-headers - If true, applies additional parsing for interchange, functional groups and transaction sets

**Returns**

An edi-document element

### epx:xml-to-edi($xml)
Converts the provided edi-document element into an EDI X12 document

**Parameters**

xml - the edi-document element to convert

**Returns**

An EDI X12 representation of the provided edi-document XML