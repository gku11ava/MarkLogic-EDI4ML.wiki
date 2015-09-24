# edi-parser-commons.xqy
This module contains constants and shared functions used to parse EDI documents into XML and back.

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

## Dependancies
edi-parser-commons.xqy

## Module Namespace
http://edi4ml/edi/parser/xml

## Functions
### epx:edi-to-xml($document, $segment, $field, $component, $sub-component, $parse-headers)
desc
**Parameters**
params
**Returns**
return
### epx:xml-to-edi($xml)
desc
**Parameters**
params
**Returns**
return