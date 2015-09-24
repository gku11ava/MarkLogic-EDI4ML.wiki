The EDI XML format produced by the epx:edi-to-xml function with parsing for the interchange, functional group and transaction set elements common to all EDI documents.

The delimiters section lists the delimiters that were used to parse the original document and these same delimiters will be reused to rebuild the X12 document.

Each segment in the X12 document is contained in the segments element by a corresponding segment element.
The segment element contains an index attribute which is the position or line number of the segment where 1 represents the first line.

Inside each segment is a segment identifier and a fields element that stores all of the fields that make up the segment.

Each segment field has a corresponding field element.  Like the segment element, each field element contains an index attribute that identifies the position of the field within the segment, not including the segment identifier, where 1 represents the first segment.  Empty fields are represented by a blank or empty field element.

A field can be divided into components or repeating elements.  These are represented by component elements under a components element in the field.  Like the segment and field elements, the component element contains an index attribute that identifies the position of the component within the field.  Empty components are represented by a blank or empty component element.

A component can be divided into sub-components.  These are represented by sub-component elements under a sub-components element in the component.  Like the segment, field and component elements, the sub-component element contains an index attribute that identifies the position of the sub-component within the component.  Empty sub-components are represented by a blank or empty sub-component element.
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