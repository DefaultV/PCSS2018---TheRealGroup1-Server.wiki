## Compiling and running the Server
### Source-code Command-line / Terminal
* `git clone` The repository to a folder
* `javac` Compile the files in the src/Server folder
* `java` Launch the Server.Server with `ip` and `port` as first and second argument
An example could be; `java Server.Server 127.0.0.1 8080`
* Wait for clients to connect
### Eclipse
* `git clone` The repository to a folder
* Open the project in eclipse by adding the entire project, and choose the Server.java main as the primary main-class
* In the run configuration, remember to set the `ip` and `port` as the first and second argument, An example could be; `127.0.0.1 8080` inside the configuration
* `Run` the Server

## Downloading the binary/jar and running the server
### Command-line / Terminal
* `Download` the `Server.jar` binary from the release [here](https://github.com/DefaultV/PCSS2018---TheRealGroup1-Server/releases)<br>
* `java -jar` the `Server.jar` to launch it, remember to apply the `ip` and `port` arguments as the first and second<br>
An example could be; `java -jar Server.jar 127.0.0.1 8080`
### Eclipse
* `Download` the `Server.jar` binary from the release [here](https://github.com/DefaultV/PCSS2018---TheRealGroup1-Server/releases)<br>
* Setup the configuration, remember to add the `ip` and `port` arguments as the first and second<br>
An example for the arguments could be; `127.0.0.1 8080`
* Run the jar

## Installing the Client
See [Client installation & run](https://github.com/Pihl17/PCSS2018---TheRealGroup1-Client/wiki/Install-instructions) for the client instructions