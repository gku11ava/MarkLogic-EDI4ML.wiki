ASC X12 is a standard EDI data format used to exchange data between systems.  It is formatted as a string of delimited text that can be tokenized with each token containing a piece of information.

Within the standard, there are many types of messages/transactions supported by X12, but the basic structure of an X12 message remains consistent.

Each X12 message can be tokenized into several segments or lines.  Segments are made up of 2 or more fields or elements of related information.  The first field is the segment identifier which is typically a short 2 or 3 alphanumeric character code that describes the information in the segment.  Fields can be further subdivided into components and components can be subdivided into sub-components.

Each X12 message will start with an Interchange header segment (ISA).  This contains information about the 2 systems communicating with each other.  An Interchange trailer segment (IEA) indicates the end of the message and contains information used to validate that the message is complete.  After the interchange, there will be 1 or more functional groups with each group starting with a header (GS) and trailer (GE).  Each group represents a batch of 1 or more transaction sets.  Each transaction set is represented by one or more segments contained within a header (ST) and trailer (SE).  The segments within a transaction set will differ based upon the message type and transaction that is being performed.  Some message types can get quite complicated with implied grouping of related segments into deeply nested loops. 

For more information see:
* http://www.x12.org/x12org/industry/index.cfm
* http://www.edibasics.com/what-is-edi/
* http://www.1edisource.com/transaction-sets-x12
