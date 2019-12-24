# A simple search index, nothing fancy
Use case: I need a bare minimum way to provide search to my application.
## Implementation through code
```csharp
IndexConfig config = new IndexConfig("c:\dataindex","tweets");
config.Fields.Add("name",new FieldConfig{title="title",creator="creator"}); 
IndexRW rw = IndexRW.CreateInstance(config);

rw.UpsertDoc("key","{\"key\":"123",\"title\":\"my first tweet\","\creator\":\"john doe\"}");
Index.Search("select * from tweets where keyword ='first'", rw);
```

## Implementation through Docker
Create server.json on "/indexdata" folder and index.json on "/indexdata/tweets" folder.

Below is the server.json for this example
```json
{
  "dbpath": "/indexdata",
  "nodetype": "standalone",
  "port": 8001,
  "indexes": [
    { "name": "tweets" }
  ]
} 
```

Below is the index.json for this example
```json
{
  "fields": [
    {
      "name": "title",
      "value": "title",
      "role": "title"
    },
    {
      "name": "creator",
      "value": "creator",
      "filtered": true
    }
  ]
}
```

