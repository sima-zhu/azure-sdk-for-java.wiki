The sample codes includes some basic instructions on the 

## Azure search fields from azure portal
After sending create index request to service, the portal will list fields here.

<img src="https://sizhurgdiag.blob.core.windows.net/search-doc/field_portal.jpg?sp=r&st=2020-05-04T19:03:07Z&se=2020-06-02T03:03:07Z&spr=https&sv=2019-10-10&sr=b&sig=ICQynfBxco%2FCi9DpY9je2uqO3BJ2sZRnK1uAqOVqnrc%3D" width="600" height="400" />

## Build index fields

**There are 3 different ways to build the list of fields.**

### 1 .From FieldBuilder.java
FieldBuilder is a helper class which converts Java POJO to search index fields.

- **Configurable properties include**: `isKey`, `isSearchable`, `isFilerable`, `isSortable`, `isFacetable`, `isHidden`, `analyzer`, `indexAnalyzer`, `searchAnalyzer`.

- **Available analyzers** string are listing here: [Link](https://docs.microsoft.com/en-us/azure/search/index-add-language-analyzers#language-analyzer-list)


- All available annotations to covert POJO to `Field`: 

    * `@SimpleFieldProperty`: The annotation is mainly used for non-searchable field. Accept primitive data types.
    * `@SearchableFieldProperty`: The annotation is mainly used for searchable field. Only accept string data types.
    * `@FieldIgnore`: Use the annotation when you do not want to convert the property to search field.

- For `EDM_COMPLEX_TYPE`, there is no annotation to add on the property field.

- The class [FieldBuilder](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/FieldBuilder.java).

If you have a Hotel.java model class
```
class Hotel {
    // Add searchable field.
    @SearchableFieldProperty
    String hotelName;

    // Add simple field
    @SimpleFieldProperty(isKey = true, isFilterable = true)
    String hotelId;

    // Add complex field
    Address address;
}
```

```
Index index = new Index().setFields(FieldBuilder.build(Hotel.class)).setName("testIndex");
```

### 2. From helper model class (SimpleField.java, SearchableField.java, ComplexField.java)
[SimpleField](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/models/SimpleField.java)

[SearchableField](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/models/SearchableField.java)

[ComplexField](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/models/ComplexField.java)

The helper here is to wrap some requirement underneath, like Searchable field does not need to set datatype anymore as they always EDM_STRING.
```


List<Field> fields = new ArrayList<Field>();
// Build Hotel name
Field hotelName = new SearchableField("hotelName", false).build();
// Build Hotel id
Field hotelId = new SimpleField("hotelId",DataType.EDM_STRING, false).setFilterable(true).setKey(true).build();
// Build Address
Field address = new ComplexField("address", false).setFields(helperToBuildFieldInAddresss()).build();

fields.addAll(Arrays.asList(hotelName, hotelId, address));
Index index = new Index().setFields(fields).setName("testIndex");
```

### 3. From Field.java
The class [Field](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/models/Field.java)
```
List<Field> fields = new ArrayList<Field>();
// Build Hotel name
Field hotelName = new Field().setName("hotelName").setType(DataType.EDM_STRING).setSearchable(true);
// Build Hotel id
Field hotelId = new Field().setName("hotelId").setType(DataType.EDM_STRING).setFiterable(true).setKey(true);
// Build Address
Field address = new Field().setName("address").setType(DataType.EDM_COMPLEX_TYPE).setFields(helperToBuildFieldInAddresss());

fields.addAll(Array.asList(hotelName, hotelId, address));
Index index = new Index().setFields(fields).setName("testIndex");
```
## How to do a batch operation.
Search SDK can do batch operation on upload, merge, and/or delete actions.
```
// Hotel1(id = 1), Hotel2(id = 2), Hotel3(id = 3), Hotel4(id = 4)
IndexDocumentsBatch<Hotel> batchOperations = new IndexDocumentsBatch<Hotel>()                                                    
    .addUploadActions(Hotel5(id=5));
serachIndexClient.indexDocuments(batchOperations);
```