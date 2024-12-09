[Home](Home) \| [Record Types](record-types) \| Category

\
Represents a category used for organizing other record types. Category for example could be “Personal” or “Work”. User can create unlimited number of Categories.

### Functionality
Category contains the following fields:

|**Field**|**Type**|**Validations**|
|-|-|-|
|Category Name|Text|Must Exist, Alphanumeric, 1-50 characters In length|
|Comments|Text|Null or Alphanumeric, Database limit on characters|

Category can be linked with the following record types:

[Note](note)\
Contact\
Organization\
Item

### Technical Details
RecordTypeId = 4