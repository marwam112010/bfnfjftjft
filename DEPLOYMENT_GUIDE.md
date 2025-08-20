# 🚀 Kortix/Suna Web Application Deployment Guide

## Overview
This guide will help you deploy the Kortix/Suna AI agent platform. The application consists of:
- **Frontend**: Next.js 15+ React application
- **Backend**: Python FastAPI service with Redis and worker processes
- **Database**: Supabase (PostgreSQL)
- **Agent Runtime**: Docker containers for isolated execution

## 🎯 Deployment Options

### Option 1: Full Production Deployment (Recommended)
- Complete functionality with all features
- Requires Docker and cloud infrastructure
- Best for production use

### Option 2: Development/Testing Deployment
- Basic functionality for development
- Limited agent execution capabilities
- Good for testing and development

## 🛠️ Prerequisites

### Required Software
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for full deployment)
- [Python 3.11+](https://www.python.org/downloads/)
- [Node.js 18+](https://nodejs.org/)
- [Git](https://git-scm.com/)

### Required API Keys
- **Supabase Project**: Database and authentication
- **LLM Provider**: Anthropic, OpenAI, or Groq
- **Search Services**: Tavily, Firecrawl (optional)
- **Code Editing**: Morph (optional)

## 🚀 Quick Start Deployment

### Step 1: Environment Setup

#### Backend Environment (backend/.env)
```bash
# Copy the example file
cp backend/.env.example backend/.env

# Edit with your actual values
ENV_MODE=LOCAL
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
ANTHROPIC_API_KEY=your_anthropic_key
REDIS_HOST=localhost
REDIS_PORT=6379
```

#### Frontend Environment (frontend/.env.local)
```bash
# Copy the example file
cp frontend/.env.local.example frontend/.env.local

# Edit with your actual values
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

### Step 2: Install Dependencies

#### Backend Dependencies
```bash
cd backend
uv sync --locked
```

#### Frontend Dependencies
```bash
cd frontend
npm install
```

### Step 3: Database Setup

#### Option A: Local Supabase (Development)
```bash
# Install Supabase CLI
npm install -g supabase

# Start local Supabase
supabase start

# Run migrations
supabase db reset
```

#### Option B: Cloud Supabase (Production)
1. Create project at [supabase.com](https://supabase.com)
2. Run migrations from `backend/supabase/migrations/`
3. Update environment variables with your project details

### Step 4: Start Services

#### Development Mode (No Docker)
```bash
# Terminal 1: Backend
cd backend
uv run uvicorn api:app --reload --host 0.0.0.0 --port 8000

# Terminal 2: Frontend
cd frontend
npm run dev
```

#### Production Mode (With Docker)
```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps
```

## 🌐 Access Your Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs
- **Supabase Dashboard**: http://localhost:54323 (local) or your project URL

## 🔧 Configuration Details

### Backend Configuration
The backend uses environment variables for configuration. Key settings:

- `ENV_MODE`: LOCAL, STAGING, or PRODUCTION
- `SUPABASE_URL`: Your Supabase project URL
- `REDIS_HOST`: Redis server hostname
- `ANTHROPIC_API_KEY`: Your Anthropic API key

### Frontend Configuration
The frontend uses Next.js environment variables:

- `NEXT_PUBLIC_SUPABASE_URL`: Supabase project URL
- `NEXT_PUBLIC_BACKEND_URL`: Backend API URL
- `NEXT_PUBLIC_APP_URL`: Your application URL

## 🐳 Docker Deployment

### Build Images
```bash
# Build backend
docker build -t suna-backend ./backend

# Build frontend
docker build -t suna-frontend ./frontend
```

### Run with Docker Compose
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## ☁️ Cloud Deployment

### Vercel (Frontend)
1. Connect your GitHub repository
2. Set environment variables
3. Deploy automatically

### Railway/Heroku (Backend)
1. Connect your repository
2. Set environment variables
3. Deploy with Docker

### Supabase (Database)
1. Use cloud-hosted Supabase
2. Run migrations
3. Configure RLS policies

## 🔍 Troubleshooting

### Common Issues

#### Backend Won't Start
- Check environment variables
- Verify Supabase connection
- Check Redis availability

#### Frontend Build Errors
- Clear node_modules and reinstall
- Check Node.js version (18+)
- Verify environment variables

#### Database Connection Issues
- Verify Supabase credentials
- Check network connectivity
- Run migrations

### Logs and Debugging
```bash
# Backend logs
docker-compose logs backend

# Frontend logs
docker-compose logs frontend

# Redis logs
docker-compose logs redis
```

## 📚 Next Steps

1. **Set up your first agent** using the agent builder
2. **Configure authentication** and user management
3. **Set up monitoring** with Sentry and Langfuse
4. **Scale your deployment** based on usage

## 🆘 Getting Help

- **Documentation**: Check the docs/ folder
- **Issues**: Report on GitHub
- **Discord**: Join our community server
- **Email**: Contact the development team

## 🎉 Success!

Once deployed, you'll have a fully functional AI agent platform where you can:
- Build custom AI agents
- Automate workflows
- Process data and documents
- Integrate with external services
- Scale your AI operations

Happy deploying! 🚀
