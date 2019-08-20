#  SumOfNumericChars by ngmartins
### You are not familiarized with git. You don´t want to download all the source code. You do not interested in compile the code. You just want to test it:
1. Install a java 8 or above - ([you can found it here](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)).
2. Download the jar file named 'sumCharVals-1.0-SNAPSHOT-jar-with-dependencies.jar'. You can find it [here](https://github.com/ngmartins/SumOfNumericChars/raw/master/sumCharVals-1.0-SNAPSHOT-jar-with-dependencies.jar).
3. Enter in the directory where the .jar is located and run: `java -jar sumCharVals-1.0-SNAPSHOT-jar-with-dependencies.jar stringX stringY`, where stringX and stringY are the arguments to be passed to the code. You can pass as many argument as you wish.

### If you want to do all the process because it is so cool and you are familiarized with git, please keep reading.

## To compile and run this project please make sure you have:
* JDK 8 or above - ([you can found it here](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)).
* Apache Maven 3.5.2 or above - ([you can found it here](https://maven.apache.org/download.cgi)).

## To compile and run this project please follow these steps:
1. Clone this Repository: `https://github.com/ngmartins/SumOfNumericChars.git`.
If you don't know how to do it, please follow [this instructions](https://help.github.com/en/articles/cloning-a-repository)

2. On your computer open a command prompt in the Repo directory.

3. Run the command: `mvn clean compile assembly:single`.
This command will compile the code and run the implemented unit tests. An executable jar will be generated. 
The first time you run this command it will take a while to be completed. That’s normal and happens because maven are downloading the required dependencies.

4. Once the compilation is completed, the folder `\target` is created inside the Repo directory. Enter in `\target` and run: `java -jar sumCharVals-1.0-SNAPSHOT-jar-with-dependencies.jar stringX stringY`, where stringX and stringY are the arguments to be passed to the code. You can call it with as many argument as you wish.

