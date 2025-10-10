### Interactive Documentation
- **Swagger UI:** http://localhost:8080/swagger
- **OpenAPI Spec:** http://localhost:8080/swagger/v1/swagger.json

### Core API Endpoints

#### Services Management
```http
GET /api/services # List all monitored services POST /api/services # Add new service to monitoring GET /api/services/{id} # Get service details PUT /api/services/{id} # Update service configuration DELETE /api/services/{id} # Remove service from monitoring GET /api/services/{id}/status # Get real-time service status
``` 

#### Network Discovery
```http
GET /api/networkdiscovery/common-ports # Get default scanning ports POST /api/networkdiscovery/scan-network # Scan network range (CIDR) POST /api/networkdiscovery/scan-host # Scan single host POST /api/networkdiscovery/add-to-services # Add discovered service GET /api/networkdiscovery/scan-history # Get scanning history
``` 

#### Log Management
```http
GET /api/logs/{serviceId} # Retrieve service logs POST /api/logs/analyze # AI-powered log analysis GET /api/logs/stream/{id} # WebSocket log streaming POST /api/logs/export # Export logs in various formats
``` 

#### Settings & Configuration
```http
GET /api/settings # Get application settings PUT /api/settings # Update application settings GET /api/settings/ollama # Get AI model configuration PUT /api/settings/ollama # Update AI model settings
``` 

[//]: # (![API Documentation]&#40;./docs/images/swagger-ui.png&#41;)

## 🔍 Usage Guide

### Adding and Managing Services

1. **Manual Service Addition:**
   ```bash
   # Via UI: Click "Add New Service"
   # Fill in details:
   # - Name: My Web Application
   # - URL: https://myapp.example.com
   # - Description: Production web service
   # - Check Interval: 30 seconds
   ```

2. **Bulk Service Import:**
   ```bash
   # Import from CSV/JSON file via settings panel
   # Support for service discovery integration
   ```

### Network Discovery Workflows

1. **Network Range Discovery:**
   ```bash
   # Enter network: 192.168.1.0/24
   # Select custom ports or use defaults
   # Review discovered services
   # Add relevant services with one click
   ```

2. **Targeted Host Scanning:**
   ```bash
   # Enter specific IP: 192.168.1.100
   # Specify port range: 80,443,8080-8090
   # Analyze service banners
   # Configure monitoring parameters
   ```

![Network Scan Results](./docs/images/network-scan-results.png)