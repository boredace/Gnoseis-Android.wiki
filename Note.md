[Home](Home) \| [Record Types](record-types) \| Note

Represents a note used for keeping track of important information related to other records in the application. 

### Functionality

|**Field**|**Type**|**Validations**|
|-|-|-|
|Title|Text|Must Exist, Alphanumeric, 1-50 characters In length|
|Note Contents|Text|Null or Alphanumeric, Database limit on characters|

Note can be linked with the following record types:

[Category](category)\
Contact\
Organization\
Item


### Technical Details
RecordTypeId = 1