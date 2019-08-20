#  SumOfNumericChars by ngmartins
## To compile and run this project please make sure you have:
* JDK 8 or above - ([you can found it here](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html)).
* Apache Maven 3.5.2 or above - ([you can found it here](https://maven.apache.org/)).

## To run this project please follow these steps:
1. Clone this Repository: `https://github.com/ngmartins/SumOfNumericChars.git`.

2. Inside the Repo directory run the command: `mvn clean compile assembly:single`.
This command will run the implemented unit tests and compile the project generating an executable jar. 
The first time you run this command it will take a while to be completed. That’s normal and happens because maven are downloading the required dependencies.

3. Once the compilation is completed, the folder `\target` is created inside the Repo directory. Enter in `\target` and run: `sumCharVals-1.0-SNAPSHOT-jar-with-dependencies.jar string1 string2`, where string1 and string2 are the arguments to be passed to the code. You can call it with as many argument as you wish.

