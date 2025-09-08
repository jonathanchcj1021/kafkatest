# Kafka Test Platform

A comprehensive platform for testing and monitoring Apache Kafka message queue performance, built with .NET 8 and MySQL.

## Features

- **Message Producer Management**: Create, configure, and control Kafka message producers
- **Message Consumer Management**: Manage Kafka message consumers with group coordination  
- **Real-time Monitoring**: Performance metrics collection and visualization
- **Health Monitoring**: System health checks and alerting
- **Docker Support**: Complete containerized deployment
- **RESTful API**: Comprehensive REST API for all operations

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web API       │────│   Business      │────│   Data Access   │
│   (.NET Core)   │    │   Services      │    │   Layer         │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                        │
                                │                        │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Monitoring    │    │   Message       │    │   Data Storage  │
│  (Prometheus)   │    │   Queue         │    │   (MySQL)       │
│                 │    │   (Kafka)       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Technology Stack

- **Backend**: .NET 8 / ASP.NET Core
- **Database**: MySQL 8.0
- **Message Queue**: Apache Kafka
- **Monitoring**: Prometheus + Grafana
- **Containerization**: Docker + Docker Compose
- **Logging**: Serilog

## Quick Start

### Prerequisites

- Docker and Docker Compose (for full containerized deployment)
- .NET 8 SDK (for local development)

### Option 1: Full Docker Deployment

1. Clone the repository:
```bash
git clone <repository-url>
cd kafkatest
```

2. Start all services:
```bash
docker-compose up -d
```

3. Verify deployment:
```bash
curl http://localhost:5000/health
```

### Option 2: Hybrid Mode (Recommended for Development)

Infrastructure in Docker, API running locally:

```powershell
# Windows
.\scripts\start-hybrid.ps1

# Or manually
docker-compose -f docker-compose.infrastructure.yml up -d
cd src/KafkaTestPlatform.API
dotnet run
```

### Option 3: Local Development Only

```powershell
# Windows
.\scripts\start-local.ps1

# Requires manual setup of MySQL, Kafka, and Zookeeper
```

### Troubleshooting Docker Issues

If Docker Desktop is not running or you encounter Docker issues:

1. **Start Docker Desktop** first
2. **Use Hybrid Mode**: `.\scripts\start-hybrid.ps1`
3. **Use Local Mode**: `.\scripts\start-local.ps1` (requires manual service setup)

### Services

After starting with Docker Compose, the following services will be available:

- **API**: http://localhost:5000
- **Swagger UI**: http://localhost:5000/swagger
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3001 (admin/admin)
- **MySQL**: localhost:3306
- **Kafka**: localhost:9092
- **Zookeeper**: localhost:2181

## API Endpoints

### Producers

- `POST /api/producers` - Create producer
- `GET /api/producers` - Get all producers
- `GET /api/producers/{id}` - Get producer by ID
- `PUT /api/producers/{id}` - Update producer
- `DELETE /api/producers/{id}` - Delete producer
- `POST /api/producers/{id}/start` - Start producer
- `POST /api/producers/{id}/stop` - Stop producer
- `GET /api/producers/{id}/metrics` - Get producer metrics

### Consumers

- `POST /api/consumers` - Create consumer
- `GET /api/consumers` - Get all consumers
- `GET /api/consumers/{id}` - Get consumer by ID
- `PUT /api/consumers/{id}` - Update consumer
- `DELETE /api/consumers/{id}` - Delete consumer
- `POST /api/consumers/{id}/start` - Start consumer
- `POST /api/consumers/{id}/stop` - Stop consumer
- `GET /api/consumers/{id}/metrics` - Get consumer metrics

### Metrics

- `GET /api/metrics/realtime` - Get real-time metrics
- `GET /api/metrics/history` - Get historical metrics
- `GET /api/health` - System health check

## Configuration

### Application Settings (appsettings.json)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=kafkatest;User=kafkauser;Password=kafkapassword;"
  },
  "Kafka": {
    "BootstrapServers": "localhost:9092",
    "ClientId": "kafkatest-client"
  },
  "Monitoring": {
    "MetricsInterval": 5000,
    "EnableHealthChecks": true
  }
}
```

### Environment Variables

- `ASPNETCORE_ENVIRONMENT` - Application environment
- `ConnectionStrings__DefaultConnection` - Database connection string
- `Kafka__BootstrapServers` - Kafka broker addresses

## Development

### Local Development Setup

1. Start infrastructure services:
```bash
docker-compose up -d kafka mysql prometheus grafana
```

2. Update connection strings in `appsettings.Development.json`

3. Run the application:
```bash
cd src/KafkaTestPlatform.API
dotnet run
```

### Building

```bash
dotnet build
```

### Testing

```bash
dotnet test
```

## Monitoring

### Prometheus Metrics

The application exposes metrics at `/metrics` endpoint including:

- HTTP request metrics
- Producer performance metrics
- Consumer lag metrics
- System resource usage

### Grafana Dashboards

Pre-configured dashboards for:

- Kafka Producer Performance
- Consumer Lag Monitoring
- System Health Overview
- API Performance

### Health Checks

Health check endpoint at `/health` monitors:

- Database connectivity
- Kafka broker connectivity
- Application health status

## Usage Examples

### Create and Start a Producer

```bash
# Create producer
curl -X POST http://localhost:5000/api/producers \
  -H "Content-Type: application/json" \
  -d '{
    "name": "test-producer",
    "topic": "test-topic",
    "messageRate": 100,
    "messageSize": 1024,
    "config": {
      "brokers": ["localhost:9092"],
      "acks": "all",
      "retries": 3
    }
  }'

# Start producer
curl -X POST http://localhost:5000/api/producers/{producer-id}/start
```

### Create and Start a Consumer

```bash
# Create consumer
curl -X POST http://localhost:5000/api/consumers \
  -H "Content-Type: application/json" \
  -d '{
    "name": "test-consumer",
    "groupId": "test-group",
    "topics": ["test-topic"],
    "offset": "earliest",
    "config": {
      "brokers": ["localhost:9092"],
      "sessionTimeout": 30000
    }
  }'

# Start consumer
curl -X POST http://localhost:5000/api/consumers/{consumer-id}/start
```

## Project Structure

```
KafkaTestPlatform/
├── src/
│   ├── KafkaTestPlatform.API/           # Web API Layer
│   ├── KafkaTestPlatform.Core/          # Business Logic Layer
│   ├── KafkaTestPlatform.Infrastructure/ # Data Access Layer
│   └── KafkaTestPlatform.Tests/         # Test Projects
├── docker/                              # Docker Configuration
├── monitoring/                          # Monitoring Configuration
├── scripts/                             # Deployment Scripts
├── docker-compose.yml                   # Docker Compose Configuration
├── Dockerfile                           # Application Dockerfile
└── README.md                           # This file
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:

- Create an issue in the repository
- Check the documentation in the `/docs` folder
- Review the system specification in `system-spec.md`
# kafkatest
