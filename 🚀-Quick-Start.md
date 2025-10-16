### Option 1: Deployment Setup

1. **Clone and setup:**
   ```bash
   git clone https://github.com/yourusername/ServicesDashboard.git
   cd ServicesDashboard
   ```

2. **Start all services:**
   ```bash
   # Start in detached mode
   docker-compose up -d
   
   # View logs (optional)
   docker-compose logs -f
   ```

3. **Access the application:**
   - **Frontend:** http://localhost:5173
   - **Backend API:** http://localhost:8080
   - **Swagger UI:** http://localhost:8080/swagger
   - **Database:** localhost:5432 (admin/admin123)

[//]: # (![Getting Started]&#40;./docs/images/getting-started.png&#41;)

### Option 2: Local Development Setup

Perfect for debugging and development with your IDE:

1. **Start the database:**
   ```bash
   # Create local development compose file
   cp compose.yaml compose.local.yaml
   # Edit compose.local.yaml to remove servicesdashboard service
   
   docker-compose -f compose.local.yaml up -d database
   ```

2. **Run the backend locally:**
   ```bash
   cd ServicesDashboard
   
   # Restore packages
   dotnet restore
   
   # Run with hot reload
   dotnet run --launch-profile "Development"
   # or
   dotnet watch run
   ```

3. **Run the frontend locally:**
   ```bash
   cd services-dashboard-frontend
   
   # Install dependencies
   npm install
   
   # Start development server
   npm run dev
   ```

4. **Access locally:**
   - **Frontend:** http://localhost:5173
   - **Backend:** http://localhost:5000
   - **Hot reload enabled** for both frontend and backend

## 🔧 Configuration

### Environment Variables

#### Backend Configuration (`appsettings.Development.json`):
```json
{ "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } }, "ConnectionStrings": { "DefaultConnection": "Host=localhost;Database=servicesdashboard;Username=admin;Password=admin123" }, "AppSettings": { "DefaultOllamaBaseUrl": "[http://localhost:11434](http://localhost:11434)", "DefaultOllamaModel": "llama3.2", "NetworkScanTimeout": "00:00:30", "MaxConcurrentScans": 50 } }
``` 

#### Frontend Configuration (`.env`):
```env
# API Configuration
VITE_API_URL=[http://localhost:8080/api](http://localhost:8080/api)
# Development Settings
VITE_DEV_MODE=true VITE_ENABLE_DEBUG=true
# Optional: Theme Settings
VITE_DEFAULT_THEME=dark
``` 

### Database Configuration

The application uses PostgreSQL with automatic schema migration:

**Default Connection Settings:**
- **Host:** localhost:5432
- **Database:** servicesdashboard
- **Username:** admin
- **Password:** admin123
- **Schema:** Auto-created on startup

### Docker Platform Support

The application supports multi-platform deployment:
```yaml
# In compose.yaml
services -> frontend -> platform: linux/amd64 # or linux/arm64 for Apple Silicon
``` 
