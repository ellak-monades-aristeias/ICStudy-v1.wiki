Welcome to the ICStudy-v1 Technical Documentation

Installation - Dependencies
---------------------------
1. Install Yasm (assembler /disassembler for the Intel x86 architecture) by running sudo apt-get install yasm
2. In order for the Server code to run, download and install ffmpeg protocol (Warning: Do not download it from aptitude, choose this link instead: https://www.ffmpeg.org
3. In order for the Server code to run, jre (Java Runtime Environment) 7 or higher is required.
4. In order for the Server code to run on windows, an additional UScreenCapture library is required. Get it from http://www.umediaserver.net/umediaserver/download.html
4. This project makes use of a Laravel sub-project (initialized as a Git submodule) in order for the client and the server to communicate. Read more in the README of the submodule.

Compilation
-----------
This is a Maven-based project https://maven.apache.org, so, in order for all the dependencies to load, you should first run the required Maven commands
The following steps should be followed for both sub-directories (ICStudy_Client and ICStudy_Server)
1. mvn validate (Validate that the project is correct and all necessary information is available)
2. mvn package -Dplatform.dependencies (Take the compiled code and package it in its distributable format, such as a JAR, along with the dependencies)

Deployment
----------
For the Server application:
Run java -jar ICStudy_Server/target/ICStudy_Server-1.0-SNAPSHOT-jar-with-dependencies.jar
For the Client application:
Run java -jar ICStudy_Client/target/ICStudy-1.0-SNAPSHOT-jar-with-dependencies.jar
