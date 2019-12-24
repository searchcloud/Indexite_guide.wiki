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
Create server.json and index.json on "/indexdata" folder  