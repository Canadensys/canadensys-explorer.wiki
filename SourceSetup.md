## Local dependencies
The Canadensys Explorer relies on some files that are shared among different Canadensys projects. You would need to clone the a repository:

canadensys-view-includes
```bash
git clone git@github.com:Canadensys/canadensys-view-includes.git
```

## Gradle
The Explorer is using [Gradle](http://www.gradle.org/) as building tool.

## The project
Checkout the code:
```bash
git clone git@github.com:Canadensys/canadensys-explorer.git
```

Create an Eclipse project:
```bash
gradle eclipse
```

Build the application web application:
```bash
gradle clean buildProduction
```

