# SpringEcom

A Spring Boot-based e-commerce application.

## Overview

SpringEcom is a Java backend project built with Spring Boot. It uses Spring Web MVC to build web/API functionality, Spring Data JPA for persistence, and PostgreSQL as its database.

## Technologies Used

- **Java 25**
- **Spring Boot 4.2.0**
- **Spring Web MVC**
- **Spring Data JPA**
- **PostgreSQL**
- **Lombok**
- **Maven**

## Prerequisites

Before running the application, make sure you have:

- Java 25 installed
- PostgreSQL installed and running
- Git installed (to clone the repository)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/vinaykumar723/SpringEcom.git
```

### 2. Open the project directory

```bash
cd SpringEcom
```

### 3. Configure the database

Create a PostgreSQL database for the application.

Update `src/main/resources/application.properties` with your local PostgreSQL connection details, including:

- Database URL
- Database username
- Database password
- Any required JPA/Hibernate settings

Do not commit real database passwords or other secrets to GitHub. Keep local credentials out of version control.

### 4. Run the application

On Windows, use the Maven Wrapper:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

Alternatively, build the project:

```powershell
.\mvnw.cmd clean package
```

Then run the generated JAR from the `target` directory:

```bash
java -jar target/SpringEcom-0.0.1-SNAPSHOT.jar
```

## Project Structure

```text
SpringEcom/
├── .mvn/
│   └── wrapper/             # Maven Wrapper files
├── src/
│   ├── main/
│   │   ├── java/            # Application source code
│   │   └── resources/       # Application configuration
│   └── test/
│       └── java/            # Test source code
├── .gitattributes
├── .gitignore
├── mvnw                     # Maven Wrapper for macOS/Linux
├── mvnw.cmd                 # Maven Wrapper for Windows
└── pom.xml                  # Maven dependencies and build configuration
```

## Configuration

Application configuration is maintained in:

```text
src/main/resources/application.properties
```

Set the PostgreSQL connection details in this file before starting the application.

## Future Documentation

As the application evolves, this README can be updated with:

- Implemented application features
- REST API endpoints and example requests
- Database schema and entity relationships
- Screenshots or API testing examples

## Author

**Vinay Kumar**

GitHub: [vinaykumar723](https://github.com/vinaykumar723)
