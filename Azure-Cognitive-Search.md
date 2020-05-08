[Azure Cognitive Search](https://docs.microsoft.com/en-us/azure/search/search-what-is-azure-search) is a search-as-a-service cloud solution that gives developers APIs and tools for adding a rich search experience over private, heterogeneous content in web, mobile, and enterprise applications. Your code or a tool invokes data ingestion (indexing) to create and load an index.

On the other side of your service, your application code issues query requests and handles responses. The search experience is defined in your client using functionality from Azure Cognitive Search, with query execution over a persisted index that you create, own, and store in your service.

## Feature descriptions
- **Create Index**

     Before you can upload searchable content, you must first define an Azure Cognitive Search index. An index is like a database table that holds your data and can accept search queries. You define the index schema to map to reflect the structure of the documents you wish to search, similar to fields in a database.
A schema can be created in the Azure portal, or programmatically using the SDK or REST API.
 
   - **Fields collection and field attributes**

       The fields collection is typically the largest part of an index, where each field is named, typed, and attributed with allowable behaviors that determine how it is used. The field type classifies the data that is stored in that field. Attributes are set on individual fields to specify how the field is used. 

   - **Index attributes**

       Exactly one field in your index must be the designated as a key field that uniquely identifies each document.

       Other attributes determine how a field is used in an application. For example, the searchable attribute is assigned to every field that should be included in a full text search.

       The APIs you use to build an index have varying default behaviors. For the REST APIs, most attributes are enabled by default (for example, searchable and retrievable are true for string fields) and you often only need to set them if you want to turn them off. For the SDK, the opposite is true. On any property you do not explicitly set, the default is to disable the corresponding search behavior unless you specifically enable it.

   - **Analyzers for text processing in Azure Cognitive Search**

       An analyzer is a component of the full text search engine responsible for processing text in query strings and indexed documents. Different analyzers manipulate text in different ways depending on the scenario. Language analyzers process text using linguistic rules in order to improve search quality, while other analyzers perform more basic tasks like converting characters to lower case, for example.

- **Load Data**

     After you define an index, you're ready to upload content. You can use either a push or pull model.

     The pull model retrieves data from external data sources. It's supported through indexers that streamline and automate aspects of data ingestion, such as connecting to, reading, and serializing data. Indexers are available for Azure Cosmos DB, Azure SQL Database, Azure Blob Storage, and SQL Server hosted in an Azure VM. You can configure an indexer for on demand or scheduled data refresh.

     The push model is provided through the SDK or REST APIs, used for sending updated documents to an index. You can push data from virtually any dataset using the JSON format. 

     - upload: An upload action is similar to an "upsert" where the document will be inserted if it is new and updated/replaced if it exists. All fields are replaced in the update case.

     - merge: Merge updates an existing document with the specified fields. If the document doesn't exist, the merge will fail. Any field you specify in a merge will replace the existing field in the document. This also applies to collections of primitive and complex types.

        - Primitive collection example: If the document contains a field "Tags" of type `Collection(Edm.String)` with value `["budget"]`, and you execute a merge with value `["economy", "pool"]` for "Tags", the final value of the "Tags" field will be `["economy", "pool"]`. It will not be `["budget", "economy", "pool"]`.
        - Complex collection example: If the document contains a complex collection field named "Rooms" with value `[{ "Type": "Budget Room", "BaseRate": 75.0 }]`, and you execute a merge with value `[{ "Type": "Standard Room" }, { "Type": "Budget Room", "BaseRate": 60.5 }]`, the final value of the "Rooms" field will be `[{ "Type": "Standard Room" }, { "Type": "Budget Room", "BaseRate": 60.5 }]`. It will not be either of the following, for example:
            - [{ "Type": "Budget Room", "BaseRate": 75.0 }, { "Type": "Standard Room" }, { "Type": "Budget Room", "BaseRate": 60.5 }] (append elements)
            - [{ "Type": "Standard Room", "BaseRate": 75.0 }, { "Type": "Budget Room", "BaseRate": 60.5 }] (merge elements in order, then append any extras)
     - mergeOrUpload: This action behaves like merge if a document with the given key already exists in the index. If the document does not exist, it behaves like upload with a new document.

     - delete: Delete removes the specified document from the index. Any field you specify in a delete operation, other than the key field, will be ignored. If you want to remove an individual field from a document, use merge instead and set the field explicitly to null.

- **Document Batch Actions**

     You can combine actions, such as an upload and a delete, in the same batch.



