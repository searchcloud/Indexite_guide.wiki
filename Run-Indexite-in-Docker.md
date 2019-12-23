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
