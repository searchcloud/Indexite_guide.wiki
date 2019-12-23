You can run indexite as a standalone search server.

```csharp
docker run -it -v /indexdata:/indexdata -p 8001:8001 indexite
```
This is the simpliest command to start a indexite server.  There are a few prerequisites you need to configure to get it ready: Map a persistent folder and copy configuration files

## Map a persistent folder.
Search index should be saved in a persistent store. You can use -v to mount a folder on host to a folder in docker which indexite will store its data files. 

v /indexdata:/indexdata means that when indexite docker saves any data files, the files are eventually saved on the indexdata folder on the host.  Please refer to Volumn section of [Docker's Run Command](https://docs.docker.com/engine/reference/run/)

## Copy configuration files
Each Indexite node relies on two configuration files: server.json and index.json
### server.json
It controls infrastructure aspect of the server, such as which port to open, which indexes are available. For example:
```json
{
  "dbpath": "/indexdata",
  "nodetype": "slave",
  "port": 8001,
  "indexes": [
    { "name": "tweets" },
    { "name": "facebook"}
  ]
} 
```

### index.json
It specifies how you want to index the content, such as which data fields should be indexed and which fields should be filtered (or faceted).  Each index folder should have its own index.json file.  You can add index.json in /indexdata folder as the default configuration for all the indexes in /indexdata.  For example

```json
{
  "fields": [
    {
      "name": "title",
      "value": "title",
      "role": "title"
    },
    {
      "name": "description",
      "value": "description",
      "role": "body"	
    },
    {
      "name": "pubdate",
      "value": "pubdate",
      "role": "pubdate",
      "filtered": true
    },
	{
      "name": "creator",
      "value": "creator",
      "filtered": true
    }
  ]
}
```

Here is an example of the folder structure of indexdata. Each index has its own folder.
```bash
.
├── ...
├── indexdata
│   ├── server.json
│   ├── index.json
│   ├── tweets
│   │   ├── tweets.db
│   │   ├── index.json
│   ├── facebook
│   │   ├── facebook.db
│   │   ├── index.json
│   └── ...
└── ...
