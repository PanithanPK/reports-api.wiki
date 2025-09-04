# Reports API - Wiki Documentation

## Project Overview

**Repository:** https://github.com/PanithanPK/reports-api
**Branch:** develop (and main)
**Language:** Go
**Framework:** Fiber Framework

The Reports API is a backend API built with Go for managing a problem reporting system. This project provides a robust and efficient backend for handling reports with modern architecture patterns and Docker deployment support.

## Key Features

- **Backend API**: Provides a robust and efficient backend for handling reports
- **Go Implementation**: Leverages the performance and concurrency features of Go
- **Dockerized**: Easily deployable and scalable using Docker
- **Structured Architecture**: Follows MVC, Repository, and Middleware patterns for maintainability
- **API Documentation**: Includes Swagger documentation for easy API usage
- **Database Integration**: Designed to connect to a database (potentially MySQL based on configuration)
- **Notification System**: Potentially integrates with Telegram for notifications

## Prerequisites

Before you begin, ensure you have the following installed:

- **Go** (version 1.23 or higher): https://go.dev/dl/
- **Docker**: https://www.docker.com/get-started/
- **Node.js** (for some tooling): https://nodejs.org/ (check package.json for version requirements if any)

Note: While Node.js is not strictly required for running the Go backend, it's listed as a technology used in the project.

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/PanithanPK/reports-api.git
cd reports-api
```

### 2. Docker Build & Run (Development)
```bash
# Build the Docker image
docker build -t <your-dockerhub-username>/reports-api:dev -f Dockerfile.dev .

# Run the Docker container
docker run -p 8080:8080 <your-dockerhub-username>/reports-api:dev
```

Replace `<your-dockerhub-username>` with your Docker Hub username.

### 3. Alternative Build Method
Execute the `build2.sh` script in the root directory for interactive build options:
```bash
./build2.sh
```

### 4. Database Configuration
The application likely requires a database. Refer to the code and potentially `.env` files for database connection details. You'll likely need to set up a database server (e.g., MySQL) and configure the connection string.

## API Documentation

This API includes comprehensive Swagger/OpenAPI documentation for all endpoints.

### Generate Swagger Documentation

1. **Install swag CLI tool:**
   ```bash
   go install github.com/swaggo/swag/cmd/swag@latest
   ```

2. **Generate swagger documentation:**
   ```bash
   swag init
   ```
   This will generate `docs/swagger.json` and `docs/swagger.yaml` files.

### Accessing API Documentation

**Option 1: Built-in Swagger UI (if implemented)**
- Start the application
- Navigate to `http://localhost:8080/swagger/index.html`

**Option 2: Online Swagger Editor**
- Go to https://editor.swagger.io/
- Upload the generated `docs/swagger.json` file

**Option 3: Local Swagger UI**
```bash
docker run -p 8081:8080 -e SWAGGER_JSON=/swagger.json -v $(pwd)/docs/swagger.json:/swagger.json swaggerapi/swagger-ui
```
- Access at `http://localhost:8081`

### Additional Resources
- **API Usage**: Refer to `docs/API_USAGE.md` for detailed instructions and examples
- **Interactive Testing**: Use Swagger UI to test API endpoints directly
- **API Reference**: Complete endpoint documentation with request/response examples

## Configuration

The application can be configured using environment variables. Based on the Dockerfile and other files, it looks for `.env` files:

- `.env.prod`: Used for production environments
- `.env`: Generic environment configuration

### Common Configuration Options

- Database connection details (host, port, username, password, database name)
- Port number: The port the application listens on
- Telegram Bot configuration (if notifications are enabled)
- Authentication settings (if JWT is used)

### Example .env File
```env
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=your_user
DATABASE_PASSWORD=your_password
DATABASE_NAME=reports_db
PORT=8080
```

## Architecture

The project follows established software architecture patterns:

- **MVC Pattern**: Model-View-Controller separation
- **Repository Pattern**: Data access layer abstraction
- **Middleware Pattern**: Request/response processing pipeline

## Technologies Used

- **Backend Framework**: Fiber Framework for Go
- **Package Management**: Standard Version for changelog management
- **Containerization**: Docker
- **API Documentation**: Swagger/OpenAPI
- **Database**: Likely MySQL (based on configuration examples)
- **Notifications**: Potentially Telegram integration

## File Structure

Based on the repository information, the project likely contains:

- `Dockerfile.dev` - Development Docker configuration
- `build2.sh` - Build script with interactive options
- `docs/` - Documentation directory
  - `API_USAGE.md` - API usage instructions
  - `swagger.json` & `swagger.yaml` - Generated API documentation
- `.env` & `.env.prod` - Environment configuration files
- `PROJECT_OVERVIEW.md` - Project overview documentation

## Development Workflow

### Contributing

We welcome contributions to this project!

1. Fork the repository
2. Create a new branch for your feature or bug fix
3. Make your changes
4. Commit your changes with clear and descriptive commit messages (following [[standard-version](https://github.com/conventional-changelog/standard-version)](https://github.com/conventional-changelog/standard-version) conventions is recommended)
5. Push your branch to your fork
6. Submit a pull request

### Development Branch

The main development work appears to be done on the `develop` branch. Make sure to check out the appropriate branch for your development work.

## Deployment

The application is designed to be deployed using Docker containers. The project includes:

- `Dockerfile.dev` for development builds
- Environment-specific configuration files
- Build scripts for automation

## Support & Documentation

- **API Usage**: Check `docs/API_USAGE.md` for detailed API usage instructions
- **Project Overview**: Refer to `PROJECT_OVERVIEW.md` for additional project details
- **Interactive Testing**: Use the generated Swagger UI for testing endpoints

## License

License information is not specified in the available documentation. It's recommended to add a relevant license (e.g., MIT, Apache 2.0) to the repository.

## Additional Notes

- This project appears to be actively developed with modern Go best practices
- The use of Fiber framework suggests focus on performance and ease of use
- Docker integration makes deployment and development environment setup straightforward
- Swagger documentation ensures good API discoverability and testing capabilities

---

*Last updated: Based on repository information available as of September 2025*
*Repository: https://github.com/PanithanPK/reports-api*