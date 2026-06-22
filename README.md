# Spring Boot User Management Application

A complete Spring Boot REST API application with Docker containerization and GitHub Actions CI/CD pipeline.

## Project Structure

```
spring-app/
├── src/
│   ├── main/
│   │   ├── java/com/example/springapp/
│   │   │   ├── controller/      # REST API endpoints
│   │   │   ├── service/         # Business logic
│   │   │   ├── model/           # Entity classes
│   │   │   ├── repository/      # Data access layer
│   │   │   └── SpringAppApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/springapp/
│           ├── controller/      # Controller tests
│           └── service/         # Service tests
├── .github/workflows/
│   └── ci-cd.yml               # GitHub Actions workflow
├── Dockerfile                   # Docker build configuration
├── pom.xml                       # Maven dependencies
└── README.md
```

## Prerequisites

- Java 17 or higher
- Maven 3.9.2 or higher
- Docker (for local testing)
- Git

## Local Development

### Build the Application

```bash
mvn clean package
```

### Run Tests

```bash
mvn test
```

### Run the Application

```bash
mvn spring-boot:run
```

The application will be available at `http://localhost:8080`

## API Endpoints

### User Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Create a new user |
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| GET | `/api/users/email/{email}` | Get user by email |
| PUT | `/api/users/{id}` | Update user |
| DELETE | `/api/users/{id}` | Delete user |
| GET | `/api/users/health` | Health check |

### Example Requests

**Create User:**
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phoneNumber": "1234567890"
  }'
```

**Get All Users:**
```bash
curl http://localhost:8080/api/users
```

**Get User by ID:**
```bash
curl http://localhost:8080/api/users/1
```

**Update User:**
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phoneNumber": "9876543210"
  }'
```

**Delete User:**
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## Docker

### Build Docker Image

```bash
docker build -t spring-app:latest .
```

### Run Docker Container

```bash
docker run -d -p 8080:8080 --name spring-app spring-app:latest
```

### Push to Docker Hub

```bash
docker tag spring-app:latest <your-docker-username>/spring-app:latest
docker push <your-docker-username>/spring-app:latest
```

## Testing

### Run All Tests

```bash
mvn test
```

### Test Coverage

The project includes:
- **Unit Tests** for Service layer with Mockito
- **Integration Tests** for REST API endpoints
- **Repository Tests** with Spring Boot Test

### Test Files

- `UserServiceTest.java` - Tests for business logic
- `UserControllerTest.java` - Tests for REST endpoints

## GitHub Actions CI/CD

### Setup

1. Go to your GitHub repository
2. Navigate to Settings → Secrets and variables → Actions
3. Add the following secrets:

```
DOCKER_USERNAME       # Your Docker Hub username
DOCKER_PASSWORD       # Your Docker Hub password/token
VM_HOST              # Your VM IP or hostname
VM_USERNAME          # SSH username for VM
VM_SSH_KEY           # SSH private key for VM
VM_SSH_PORT          # SSH port (default: 22)
```

### Workflow Stages

1. **Build & Test** (runs on all pushes)
   - Checks out code
   - Sets up Java 17
   - Builds application
   - Runs unit tests

2. **Build & Push Docker** (runs on main/develop)
   - Builds Docker image
   - Pushes to Docker Hub
   - Tags: `latest` (main branch), `develop` (develop branch), `commit-sha`

3. **Deploy to VM** (runs on main branch only)
   - SSH into VM
   - Pulls latest Docker image
   - Stops and removes old container
   - Runs new container

### GitHub Actions Secrets Management

**Generate Docker Hub Token:**
1. Log into Docker Hub
2. Account Settings → Security → New Access Token
3. Copy the token

**Generate SSH Key Pair (for VM):**
```bash
ssh-keygen -t rsa -b 4096 -f vm_key
cat vm_key  # Add this as VM_SSH_KEY secret
cat vm_key.pub  # Add this to ~/.ssh/authorized_keys on VM
```

## VM Deployment Setup

### Prerequisites on VM

```bash
# Install Docker
sudo apt-get update
sudo apt-get install docker.io -y

# Add user to docker group (avoid sudo)
sudo usermod -aG docker $USER

# Verify Docker installation
docker --version
```

### Manual Deployment

```bash
# Pull image
docker pull <your-docker-username>/spring-app:latest

# Run container
docker run -d \
  --name spring-app \
  -p 8080:8080 \
  <your-docker-username>/spring-app:latest

# Check logs
docker logs spring-app

# Stop container
docker stop spring-app

# Remove container
docker rm spring-app
```

### Verify Deployment

```bash
# Check if container is running
docker ps

# Test health endpoint
curl http://localhost:8080/api/users/health
```

## Database

The application uses H2 in-memory database for development and testing.

### H2 Console

Access the H2 console at: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (leave empty)

## Troubleshooting

### Tests Fail Locally

```bash
mvn clean test -DskipIntegrationTests
```

### Docker Build Fails

```bash
docker build --no-cache -t spring-app:latest .
```

### Container Won't Start

```bash
docker logs spring-app
docker inspect spring-app
```

### SSH Connection Issues

```bash
ssh -v -i vm_key user@vm_host
```

## Monitoring and Logs

### Application Logs

```bash
# Inside container
docker exec -it spring-app tail -f /dev/stdout
```

### GitHub Actions Logs

1. Go to repository
2. Actions tab
3. Select the workflow run
4. View detailed logs

## Best Practices

1. **Environment Variables** - Add sensitive data to GitHub secrets, not in code
2. **Database** - Switch to PostgreSQL/MySQL for production
3. **Security** - Enable authentication/authorization
4. **Logging** - Use structured logging with appropriate levels
5. **Monitoring** - Add health checks and metrics

## Contributing

1. Create a feature branch
2. Make changes and write tests
3. Push to GitHub
4. Create a Pull Request

## License

MIT

## Support

For issues or questions, please create an issue in the repository.
