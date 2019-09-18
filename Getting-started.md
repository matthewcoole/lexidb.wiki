# Getting started
## Prerequisites
* [Git](https://git-scm.com/)
* [Java 12](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html)
* [Gradle](https://gradle.org/)

## Build
1. Clone the lexiDB repository; 

        ~$ git clone $REPO_PATH

2. Change to the lexiDB root directory; 

        ~$ cd lexidb

3. Build & install /w gradle; 

        ~/lexidb$ gradle build

## Deploy

Deploy locally;

```
$ java -jar build/libs/lexidb-2.0.jar /path/to/app.properties
```

## Test

You can test whether the server is running by making a simple API call in your browser; [http://localhost:1189/api/test](http://localhost:1189/api/test)
