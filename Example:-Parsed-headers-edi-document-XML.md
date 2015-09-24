The EDI XML format produced by the epx:edi-to-xml function with parsing for the interchange, functional group and transaction set elements common to all EDI documents.

The delimiters section lists the delimiters that were used to parse the original document and these same delimiters will be reused to rebuild the X12 document.

The interchanges element contains all of the ISA/IEA segment pairs (typically 1) in the EDI document.   Each pair is represented by an interchange element.  The interchange element contains start-index and end-index attributes that identify the position of the ISA (start-index) segment and the position of the IEA (end-index) segment in the EDI document.  The fields in the interchange segments are represented by context-specific element names.

Each interchange may contain one or more functional groups under the functional-groups element.  Each functional-group represents a GS/GE segment pair nested within the paired ISA/IEA segments and as represented by a functional-group element.  The functional-group element contains start-index and end-index attributes that identify the position of the GS (start-index) segment and the position of the GE (end-index) segment in the EDI document.  The fields in the functional group elements are represented by context-specific element names.

Each functional-group may contain one or more transaction sets under the transaction-sets element.  Each transaction-set represents a ST/SE segment pair nested within the paired GS/GE segments and is represented by a transaction-set element.  The transaction-set element contains start-index and end-index attributes that identify the position of the ST (start-index) and SE (end-index) segment in the EDI document.  The fields in the transaction set segments are represented by context specific element names.

Segments contained within a transaction set are stored in the segments element for each transaction set.  Each segment is represented by a segment element that follows the same structure found in the generic XML document.
```
<edi-document xmlns="http://edi4ml/edi/xml#>
  <delimiters>
    <!-- Delimiters used to parse/build the EDI X12 document -->
    <delimiter type="field">*</delimiter>
    <delimiter type="segment">~</delimiter>
    <delimiter type="component">:</delimiter>
  </delimiters>
  <interchanges count="1">
    <interchange start-index="1" end-index="10">
      <!-- There is one interchange for each ISA/IEA pair in the
           EDI document.  
           start-index is the position of the ISA segment
           end-index is the position of the IEA segment -->             
      <control-number>12345</control-number>
      <control-version>123</control-version>
      <authorization>
        <qualifier>00</qualifier>
        <information> </information>
      </authorization>
      <security>
        <qualifier>00</qualifier>
        <information> </information>
      </security>
      <sender>
        <qualifier>00</qualifier>
        <identifier> </identifier>
      </sender>
      <receiver>
        <qualifier>00</qualifier>
        <information> </information>
      </receiver>
      <interchange-date>150101</interchange-date>
      <interchange-time>1335</interchange-time>
      <standard-identifier>^</standard-identifier>
      <acknowledgement-required>0</acknowledgement-required>
      <usage-indicator>P</usage-indicator>
      <component-separator>:</component-separator>
      <functional-groups count="1">
        <!-- functional groups contained in the interchange.
             These are the GS/GE pairs -->
        <functional-group start-index="2" end-index="9">
          <control-number>1</control-number>
          <functional-code>FA</functional-code>
          <application-sender>12345</application-sender>
          <application-receiver>abcdef</application-receiver>
          <date-format>20150101</dateformat>
          <time-format>13350701</time-format>
          <responsible-agency-code>X</responsible-agency-code>
          <document-identifier>9876</document-identifier>
          <transaction-sets count="1">
            <!-- a functional group may contain 1 or more transaction sets.
                 each set corresponds to a ST/SE pair -->
            <transaction-set start-index="3" end-index="8">
              <id>123</id>
              <control-number>12345</control-number>
              <document-identifier>abcd</document-identifier>
              <segments count="4">
                <!-- Segments contained within the transaction set.
                     These follow the same pattern as the segments
                     in the generic document above -->
              </segments>
            </transaction-set>
          </transaction-sets>
        </functional-group>
      </functional-groups>
    </interchange>
  </interchanges>
</edi-document>
```