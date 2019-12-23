## Add Indexite to your .NET projects
Add the Indexite nuget package to your project.

`Install-Package indexite -Version 1.0.0`

## Use Case: Use ReadWrite index
A ReadWrite index given you the abilities to create new index, add documents to it and search against it.  This is the simplest way to use Indexite. (We will discuss Read and Write index in later sections).

```csharp
IndexConfig config = new IndexConfig("c:\\indexdata","tweets");
IndexRW rw = IndexRW.CreateInstance(config);
```