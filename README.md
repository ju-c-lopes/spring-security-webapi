# Dio Spring Security Web API

This project is a Spring Boot web API demonstrating authentication and authorization using Spring Security. It provides a basic structure for securing REST endpoints and managing users in a database.

## Features
- User authentication with Spring Security
- Role-based access control
- Secure REST endpoints
- In-memory or database-backed user storage
- Example controller for testing security

## Technologies Used
- Java
- Spring Boot
- Spring Security
- Maven

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven

### Setup
1. Clone the repository:
   ```sh
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```sh
   cd dio-spring-security
   ```
3. Build the project:
   ```sh
   mvn clean install
   ```
4. Run the application:
   ```sh
   mvn spring-boot:run
   ```

### Configuration
Edit `src/main/resources/application.properties` to configure database, server port, and other settings.

## Usage
You can test the API endpoints using `curl` from the command line. Below are some example commands:

### Access Public Endpoint
```sh
curl http://localhost:8080
```

### Access Protected Endpoint (requires authentication)
```sh
curl -u <username>:<password> http://localhost:8080/users
```

or

```sh
curl -u <username>:<password> http://localhost:8080/managers
```

Replace `<username>` and `<password>` with your user credentials.

Some sample credentials are in this are below:
* `user` / `user123`
* `admin` / `master123`

### Example: Create a User (if endpoint exists)
```sh
curl -X POST -H "Content-Type: application/json" -d '{"username":"user1","password":"pass1"}' http://localhost:8080/users
```

Refer to your controller classes for available endpoints and required authentication.

## Project Structure
- `controller/` - REST controllers
- `model/` - Entity models
- `repository/` - Data access layer
- `init/` - Security and application initialization
- `config/` - Security configuration

---
Feel free to customize this README for your specific needs.
