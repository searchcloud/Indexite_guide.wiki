## Add Indexite to your .NET projects
Add the Indexite nuget package to your project.

`Install-Package indexite -Version 1.0.0`

## Use Case: Use ReadWrite index
A ReadWrite index given you the abilities to create new index, add documents to it and search against it.  This is the simplest way to use Indexite. (We will discuss Read and Write index in later sections).

```csharp
IndexConfig config = new IndexConfig("c:\\indexdata","tweets");
IndexRW rw = IndexRW.CreateInstance(config);
```
## Add a document or Batch add

```csharp
//keyfield is field that contain unique identifier. 
//doc is JToken object (a Newtonsoft JSON object).

rw.UpsertDoc(string keyfield, JToken doc);

//or batch add a list of documents

rw.UpsertBatch(string keyfield, JToken[] docs);

```

## Do search!
Indexite use SQL as its query language. I have found that search queries map very well to SQL based on my personal experience. Although underlying architecture of relational database is very different from that of search engine, high level search expression are remarkable similar.  

```csharp
//'keyword' is how you specify a search keyword.
Indexite.Search("select * from tweets where keyword = 'software'");

//if you define fields as "filtered", you can use them in the where clause
Indexite.Search("select * from tweets where keyword = 'software'" where date > '2019/12/20' and author = 'John Doe');
```