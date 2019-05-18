## the config
you can modify all relevant service path(e.g. the pdf-parsing endpoint) in [this config file](https://github.com/TrentoCrowdAI/slr-api/blob/develop/src/config/index.js)

## the steps to deploy the pdf-parsing service in localhost
1. first, clone the realtive project from [https://github.com/allenai/science-parse](https://github.com/allenai/science-parse).
2. you need to install JDK and SBT on your machine.
3. excute the comand `sbt server/assembly` from the root path of project to compile the server into a super-jar file
4. find the generated jar file 
5. excute the comand `java -Xmx6g -jar jarfile.jar` to start the service on [http://localhost:8080](http://localhost:8080)

On first startup, the service will download ~2GB of model files.

The recommend free RAM is >= 8GB, where the heap memory 6GB + off-heap memory 2GB.

If you want change the number of port, you can find it in 'server/src/main/scala/org/allenai/scienceparse/SPServer.java' line 97.

## the steps to deply the similar-paper search service
[https://github.com/allenai/citeomatic/blob/master/README.md](https://github.com/allenai/citeomatic/blob/master/README.md)