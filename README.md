# Transitive Tracker

This is a tool that helps you identify transitive dependency uses in  your code. 

## Environment
Make sure you have Java (v17+) and maven installed

The project to analyze must have a valid pom.xml file at its root, and it must have a src/main/java directory with java code.

## How to run
Open terminal in project root (where pom.xml is).

Build jar with dependencies:

mvn clean package


→ Output: target/depanalyzer-1.0-SNAPSHOT-jar-with-dependencies.jar

Run the jar, supplying the project to analyze:

java -jar target/depanalyzer-1.0-SNAPSHOT-jar-with-dependencies.jar --project="path/to/project"


Result:

Console shows analysis progress.

A file report.md is created in the working directory.