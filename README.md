# demo-maven

Simple Maven project (Java 17) scaffold.

Build and run (macOS, zsh):

```bash
# show maven version
mvn -v

# build the project (runs tests)
cd "./demo-maven"
mvn package

# run the app
java -cp target/demo-maven-1.0-SNAPSHOT.jar com.example.app.App
```

If you don't have Maven installed, install via Homebrew:

```bash
brew install maven
```

Ensure a JDK 17+ is installed and JAVA_HOME is set.
