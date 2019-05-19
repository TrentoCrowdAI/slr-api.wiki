# Services deployment and configuration

Here you can find instructions regarding the external services used by our API

## configuration
You can modify all relevant services URL calls(e.g. the pdf-parsing endpoint) in [this config file](https://github.com/TrentoCrowdAI/slr-api/blob/develop/src/config/index.js).

Once you change the endpoints you will probably have to edit some parts of the code in order to make the calls work.

### pdf parse

The endpoint we call for the pdf parsing(_http://scienceparse.allenai.org/v1_) is rather unstable, it may take quite some time to get a result(we set a timeout of 10 seconds but you can change it - sometimes the API will return the result after 1 or 2 minutes). So we suggest to find another service or to deploy this one locally with the instructions shown [below](https://github.com/TrentoCrowdAI/slr-api/wiki/External-Services#pdf-parse-1)

### similar-paper search

As of right now, the similarity search doesn't work properly, it just returns the Scopus results for a search on query "Trento". In fact, the delegate of the POST call `/search/similar` is simply calling the _scopusSearch_ delegate function, with `keyword="Trento"` in order to return some results to the client. The _similarSearch_ code(which you can find in `src/delegates/papers.delegate.js`) contains a comment with an example of how the call should be once you'll find a service for finding similar papers(`response = await conn.get(config.search_similar_server, queryData);`).

## localhost deployment

### pdf parse

1. clone the realtive project from [https://github.com/allenai/science-parse](https://github.com/allenai/science-parse).
2. install JDK and SBT on your machine.
3. run `sbt server/assembly` from the root path of project to compile the server into a super-jar file
4. find the generated jar file 
5. excute the command `java -Xmx6g -jar jarfile.jar` to start the service on [http://localhost:8080](http://localhost:8080)

On first startup, the service will download ~2GB of model files.

The recommend free RAM is >= 8GB, where the heap memory is 6GB + off-heap memory 2GB.

If you want change the number of port, you should change 'server/src/main/scala/org/allenai/scienceparse/SPServer.java' line 97.

### similar-paper search
[https://github.com/allenai/citeomatic/blob/master/README.md](https://github.com/allenai/citeomatic/blob/master/README.md)