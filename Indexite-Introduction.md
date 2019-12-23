**Indexite is a search engine written in C# and .NET Core.** It's top feature is simplicity. Indexite uses Sqlite as its underline datastore and tries to achieve the same level of simplicity as Sqlite, hence its name "index-ite".

Unlike Elasticsearch and Solr, Indexite is written from ground up and not based on Lucene. Motivation of writing entirely different search software are

* Simpler and intuitive API
* Faster and cheaper for majority of use cases
* Easier to customize
* Why not

The following sections explain how you can use Indexite in your projects

* How to use it from .NET Core and .NET Framework projects
* How to use it as a search server (in Windows, Linux and MacOS)
* How to customize its internal using JavaScript and C# Script