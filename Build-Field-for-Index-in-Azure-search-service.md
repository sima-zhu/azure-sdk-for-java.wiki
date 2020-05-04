# Include the package:

```xml
<dependency>
    <groupId>com.azure</groupId>
    <artifactId>azure-search-documents</artifactId>
    <version>1.0.0-beta.2</version>
</dependency>
```

# Azure search fields from azure portal:
After sending create index request to service, the portal will list fields here.
![Fields in Search portal](https://sizhurgdiag.blob.core.windows.net/search-doc/field_portal.jpg?sp=r&st=2020-05-04T19:03:07Z&se=2020-06-02T03:03:07Z&spr=https&sv=2019-10-10&sr=b&sig=ICQynfBxco%2FCi9DpY9je2uqO3BJ2sZRnK1uAqOVqnrc%3D)

# Azure Java SDK build fields

## From Field.java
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

## From FieldBuilder.java
The class [FieldBuilder](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/FieldBuilder.java).

Annotations are under [indexes pkg](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/main/java/com/azure/search/documents/indexes).

The hotel class can reference [link](https://github.com/Azure/azure-sdk-for-java/blob/master/sdk/search/azure-search-documents/src/test/java/com/azure/search/documents/test/environment/models/Hotel.java).

Once the hotel class is built up, use the following code to build Index.

```
Index index = new Index().setFields(FieldBuilder.build(Hotel)).setName("testIndex");
```

## From helper model class (SimpleField.java, SearchableField.java, ComplexField.java)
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

fields.addAll(Array.asList(hotelName, hotelId, address));
Index index = new Index().setFields(fields).setName("testIndex");
```