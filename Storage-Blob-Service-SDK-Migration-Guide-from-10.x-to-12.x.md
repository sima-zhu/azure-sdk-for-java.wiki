In this section, we list main changes you need to be aware of when converting your Storage Blob SDK library from Version 10 to Version 12.
## Prerequisites
Java Development Kit (JDK) with version 8 or above

## Added Maven dependency
```
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-storage-blob</artifactId>
  <version>12.0.0-preview.2</version>
</dependency>
```
## Credential
There are 3 ways of authenticating the client.
### Connection string 
In V12, we allow to build connection string through the builder.
```
BlockBlobClient client = new BlobClientBuilder()
              .connectionstring("${connectionstring}").buildBlockBlobClient();
```
### SAS token
You can also build the SAS token through the client builder `endpoint`.

The other way to do that is to use the `generateSASToken` API
```
        String identifier = "identifier";
        FileSASPermission permissions = new FileSASPermission()
            .read(true)
            .create(true)
            .delete(true)
            .write(true);
        OffsetDateTime startTime = OffsetDateTime.now().minusDays(1);
        OffsetDateTime expiryTime = OffsetDateTime.now().plusDays(1);
        IPRange ipRange = new IPRange()
            .ipMin("0.0.0.0")
            .ipMax("255.255.255.255");
        SASProtocol sasProtocol = SASProtocol.HTTPS_HTTP;
        String cacheControl = "cache";
        String contentDisposition = "disposition";
        String contentEncoding = "encoding";
        String contentLanguage = "language";
        String contentType = "type";
        String version = Constants.HeaderConstants.TARGET_STORAGE_VERSION;
        String sas = fileClient.generateSAS(identifier, permissions, expiryTime, startTime, version, sasProtocol,
            ipRange, cacheControl, contentDisposition, contentEncoding, contentLanguage, contentType);
```
## Build Client

## Sync APIs

## Async APIs