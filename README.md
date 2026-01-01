# TP 30 : Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

This is a professional sales service application built with Spring Boot, demonstrating a complete CI/CD pipeline.

## Features
- RESTful API for sales operations
- Data persistence with JPA and PostgreSQL
- Health check endpoint

## Author
- **Name:** Halmaoui Abdellah
- **GitHub:** [https://github.com/ABDELLAH1234512345](https://github.com/ABDELLAH1234512345)

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven
- PostgreSQL (for production use)

### Build and Run

1. Clone or download this repository.
2. Build the project:
   ```sh
   ./mvnw clean install
   ```
3. Run the application:
   ```sh
   ./mvnw spring-boot:run
   ```

### Docker
To run with Docker:
```sh
docker build -t sales-service .
docker run -p 8080:8080 sales-service
```

## Project Structure
- `src/main/java` - Application source code
- `src/main/resources` - Configuration files
- `src/test/java` - Test cases
