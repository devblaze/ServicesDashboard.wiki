## ✨ Overview

Services Dashboard is a comprehensive monitoring solution that combines real-time service health monitoring with AI-powered insights. It features an intuitive React frontend, a robust .NET backend, and seamless Docker integration for easy deployment and development.

## 📋 Prerequisites

### Development Environment
- **Docker Desktop** 4.0+ and **Docker Compose** 2.0+
- **Node.js** 18+ with npm package manager
- **.NET 9.0 SDK** for backend development
- **Git** for version control

### Production Environment
- **Docker Engine** 20.10+ and **Docker Compose** 2.0+
- **Minimum 2GB RAM** (4GB+ recommended)
- **PostgreSQL** (handled by Docker in default setup)

### Optional Components
- **Ollama** for AI-powered log analysis
- **SSH access** for remote log collection
- **SSL certificates** for HTTPS in production

## ⚡ Quick Install

### One-Line Install (Linux/macOS/Raspberry Pi)

Get started in seconds with our automated installer:

```bash
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-pizero-linux-arm.tar.gz | sudo tar -xzf - && cd servicesdashboard && sudo bash install.sh
```

**For other platforms:**
```bash
# Raspberry Pi 3/4 (32-bit)
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-pi-linux-arm.tar.gz | sudo tar -xzf - && cd servicesdashboard && sudo bash install.sh

# Raspberry Pi 4/5 (64-bit)
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-pi-linux-arm64.tar.gz | sudo tar -xzf - && cd servicesdashboard && sudo bash install.sh

# Linux x64
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-linux-x64.tar.gz | sudo tar -xzf - && cd servicesdashboard && sudo bash install.sh

# macOS (Intel)
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-macos-x64.tar.gz | tar -xzf - && cd servicesdashboard && sudo bash install.sh

# macOS (Apple Silicon)
curl -fsSL https://github.com/nickantoniadis/ServicesDashboard/releases/latest/download/servicesdashboard-macos-arm64.tar.gz | tar -xzf - && cd servicesdashboard && sudo bash install.sh
```

**After installation:**
```bash
# Start the service
sudo systemctl start servicesdashboard

# Check status
sudo systemctl status servicesdashboard

# View logs
sudo journalctl -u servicesdashboard -f

# Access the dashboard
# Navigate to http://your-ip:5050
```

**For Windows:**
Download the latest release from [GitHub Releases](https://github.com/nickantoniadis/ServicesDashboard/releases/latest) and run `install.ps1` as Administrator.

## 🚀 Key Features

### 📊 Service Management & Monitoring
- **Real-time Health Checks**: Continuous monitoring of service availability and response times
- **Docker Container Integration**: Native Docker container management and monitoring
- **Service Status Dashboard**: Visual indicators with uptime tracking and response metrics
- **Automated Health Detection**: Smart service health assessment with configurable thresholds

### 🔍 Intelligent Network Discovery
- **Network Range Scanning**: Comprehensive CIDR-based network discovery (e.g., `192.168.1.0/24`)
- **Single Host Analysis**: Detailed port scanning for individual hosts
- **Service Recognition**: Automatic identification of common services (HTTP, SSH, databases)
- **Banner Capture**: Service fingerprinting through banner analysis
- **One-Click Integration**: Add discovered services directly to your monitoring dashboard

![Network Discovery](./docs/images/network-discovery.png)

### 🤖 AI-Powered Analysis
- **Ollama Integration**: Local AI model integration for intelligent log analysis
- **Smart Service Recognition**: AI-powered service type detection from network banners
- **Automated Issue Detection**: Intelligent problem identification and resolution suggestions
- **Log Pattern Analysis**: AI-driven insights from application logs
- **Service Screenshot Analysis**: Visual service monitoring and analysis

### 📝 Advanced Log Management
- **Real-time Log Streaming**: Live log collection from Docker containers
- **Remote Log Collection**: SSH-based log retrieval from remote servers
- **Multi-format Support**: Support for various log formats and sources
- **Advanced Filtering**: Search, filter, and export capabilities
- **Historical Analysis**: Log retention and historical trend analysis

[//]: # (![Log Analysis]&#40;https://github.com/devblaze/ServicesDashboard/blob/main/docs/images/network-discovery.png?raw=true&#41;)

### 🎨 Modern User Experience
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Dark/Light Themes**: Automatic theme detection with manual override
- **Real-time Updates**: Live data updates using React Query and WebSocket connections
- **Smooth Animations**: Polished UI transitions and micro-interactions
- **Accessibility**: WCAG compliant interface design

![Dashboard UI](./docs/images/dashboard-ui.png)


### Live Server Managment and Problem Resolution

## 🏗️ Architecture

### System Overview
- Frontend
  - React
  - TypeScript
- Backend
  - .NET 9
  - EF Core
- Database
  - PostgreSQL
- Integrations
  - Docker
  - Ollama AI
  - Network Discovery

## 🛠️ Technology Stack

### Backend (.NET 9.0)
- **ASP.NET Core 9.0** - High-performance web API framework
- **Entity Framework Core** - Object-relational mapping (ORM)
- **PostgreSQL** - Production-ready relational database
- **Swagger/OpenAPI** - Interactive API documentation
- **Docker SDK** - Native Docker container integration
- **SSH.NET** - Secure Shell connectivity for remote operations
- **System.Net.NetworkInformation** - Network discovery and port scanning

### Frontend (React + TypeScript)
- **React 19** - Modern UI library with concurrent features
- **TypeScript 5.8.3** - Type-safe JavaScript development
- **Vite 6.3.5** - Lightning-fast build tool and development server
- **Tailwind CSS 4.1.11** - Utility-first CSS framework
- **TanStack Query 5.83.0** - Powerful data fetching and caching
- **Lucide React** - Beautiful, customizable icon library
- **React Hook Form** - Performant forms with easy validation

### Infrastructure & DevOps
- **Docker & Docker Compose** - Containerization and orchestration
- **PostgreSQL 16** - Database with advanced features
- **Nginx** - Production web server and reverse proxy
- **GitHub Actions** - CI/CD pipeline automation
- **SonarQube** - Code quality analysis
- **Ollama** - Local AI model integration (optional)