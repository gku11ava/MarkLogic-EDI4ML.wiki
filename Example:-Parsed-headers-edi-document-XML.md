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
  <segments count="10">
    <!-- Content from EDI X12 document is broken down here -->
    <segment index="1">
      <!-- index is the position of the segment in the original EDI document -->
      <segment-identifier>ISA</segment-identifier>
      <ex:fields count="16">
        <!-- The individual fields that make up a segment go here.
             Empty fields are included as blanks. 
             Each field has an index attribute which is the position
               of the field within the segment.  -->
        <field index="1">00</field>
        <field index="2">  </field>
        <field index="3">
          <!-- Fields may be broken down into components or repeating elements.
               Like fields each component has an index that indicates its position in the field.
               Empty components are included as blanks -->
          <components count="3">
            <component index="1">abcd</component>
            <component index="2">  </component>
            <component index="3">
              <!-- Components can be broken down into sub-components.
                   These behave like components and fields. -->
              <sub-components count="1">
                <sub-component index="1">xyz</sub-component>
              </sub-components>
            </component>
          </components>
        </field>
        ....
      </fields>          
    </segment>
    ....
  </segments>
</edi-document>
```