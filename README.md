# Enterprise Talent Flow Management System - Backend

A comprehensive Spring Boot application for managing talent flow in enterprises, including user management, job postings, skill tracking, and application processing.

## Features

- **User Management**: Registration, authentication, and role-based access control
- **Job Management**: Create, update, and manage job postings
- **Skill Management**: Track and verify user skills with proof uploads
- **Application Processing**: Handle job applications and candidate management
- **File Upload**: Support for skill proof document uploads
- **JWT Authentication**: Secure API endpoints with JSON Web Tokens
- **CORS Support**: Cross-origin resource sharing for frontend integration

## Technologies Used

- **Java 17**
- **Spring Boot 3.x**
- **Spring Security** with JWT
- **Spring Data JPA** with Hibernate
- **MySQL Database**
- **Maven** for dependency management
- **Lombok** for reducing boilerplate code

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- MySQL 8.0+

## Installation and Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AndagundalaBhavana/Enterprise-Talent-Flow-Management-System-backend.git
   cd Enterprise-Talent-Flow-Management-System-backend
   ```

2. **Configure Database:**
   - Create a MySQL database named `talentflow`
   - Update `src/main/resources/application.properties` with your database credentials:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/talentflow
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. **Build the application:**
   ```bash
   mvn clean install
   ```

4. **Run the application:**
   ```bash
   mvn spring-boot:run
   ```

The application will start on `http://localhost:8080`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Users
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user

### Jobs
- `GET /api/jobs` - Get all jobs
- `GET /api/jobs/{id}` - Get job by ID
- `POST /api/jobs` - Create new job
- `PUT /api/jobs/{id}` - Update job
- `DELETE /api/jobs/{id}` - Delete job

### Skills
- `GET /api/skills` - Get all skills
- `GET /api/skills/{id}` - Get skill by ID
- `POST /api/skills` - Create new skill
- `PUT /api/skills/{id}` - Update skill
- `DELETE /api/skills/{id}` - Delete skill

### Skill Proofs
- `GET /api/skill-proofs` - Get all skill proofs
- `GET /api/skill-proofs/{id}` - Get skill proof by ID
- `POST /api/skill-proofs` - Upload skill proof
- `PUT /api/skill-proofs/{id}` - Update skill proof
- `DELETE /api/skill-proofs/{id}` - Delete skill proof

### Applications
- `GET /api/applications` - Get all applications
- `GET /api/applications/{id}` - Get application by ID
- `POST /api/applications` - Create new application
- `PUT /api/applications/{id}` - Update application
- `DELETE /api/applications/{id}` - Delete application

## Project Structure

```
src/
├── main/
│   ├── java/com/talentflow/
│   │   ├── TalentflowApplication.java
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── dto/            # Data Transfer Objects
│   │   ├── entity/         # JPA entities
│   │   ├── exception/      # Exception handlers
│   │   ├── repository/     # JPA repositories
│   │   ├── security/       # Security configuration
│   │   └── service/        # Business logic services
│   └── resources/
│       ├── application.properties
│       ├── static/         # Static resources
│       └── templates/      # Thymeleaf templates
└── test/
    └── java/com/talentflow/
        └── TalentflowApplicationTests.java
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

Bhavana Andagundala - bhavanaandagundala@gmail.com

Project Link: [https://github.com/AndagundalaBhavana/Enterprise-Talent-Flow-Management-System-backend](https://github.com/AndagundalaBhavana/Enterprise-Talent-Flow-Management-System-backend)