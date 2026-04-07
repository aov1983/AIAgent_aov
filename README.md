# Java Project

Standard Java project structure with Maven and Gradle build support.

## Project Structure

```
/workspace
├── pom.xml                      # Maven build configuration
├── build.gradle                 # Gradle build configuration
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/project/
│   │   │       └── Main.java    # Main application class
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       ├── java/
│       │   └── com/example/project/
│       │       └── MainTest.java # Test classes
│       └── resources/
│           └── application.properties
└── RedMe
```

## Build Tools

### Maven
```bash
# Compile the project
mvn compile

# Run tests
mvn test

# Package the project
mvn package

# Run the application
mvn exec:java -Dexec.mainClass="com.example.project.Main"
```

### Gradle
```bash
# Compile the project
gradle build

# Run tests
gradle test

# Package the project
gradle jar
```

## Requirements

- Java 17 or higher
- Maven 3.6+ or Gradle 7.0+

## Getting Started

1. Clone the repository
2. Build the project using Maven or Gradle
3. Run the main class
