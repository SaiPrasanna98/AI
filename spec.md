# Project Specification: ML Prediction Platform MVP

## Project Name
**MLOps Prediction Platform** (or "AI Model Serving Platform")

## Project Overview
A full-stack machine learning platform that demonstrates end-to-end ML workflows: data processing, model training with experiment tracking, model serving via REST API, and an interactive web frontend. This MVP showcases modern MLOps practices using free/open-source technologies.

## Target Timeline
**1-2 days** for a beginner learning the stack

## Project Goals
1. Demonstrate ML model training with experiment tracking (MLflow)
2. Build a production-ready REST API for model inference (FastAPI)
3. Create an interactive web frontend for predictions (React/Next.js)
4. Implement basic observability (OpenTelemetry)
5. Use cloud storage for data/models (AWS S3 - free tier)
6. Containerize services (Docker)
7. Showcase resume-worthy skills in MLOps, full-stack development, and cloud services

## Use Case
**House Price Prediction** (or Customer Churn Prediction - choose one)
- Users input property features (size, location, age, etc.)
- System returns predicted price with confidence score
- Frontend displays prediction with visualizations

## Technology Stack (All FREE)

### Backend & ML
- **Python 3.10+** - Core language
- **FastAPI** - REST API framework (async, auto-docs)
- **MLflow** - Experiment tracking & model registry (runs locally)
- **scikit-learn** - ML model library (Random Forest or XGBoost)
- **pandas** - Data processing
- **Pydantic** - Request/response validation

### Frontend
- **React 18+** or **Next.js 14+** - Modern UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Axios** - API client

### Cloud & Infrastructure
- **AWS S3** - Data/model storage (free tier: 5GB storage, 20K GET requests/month)
- **Docker** - Containerization
- **Docker Compose** - Local orchestration

### Observability
- **OpenTelemetry** - Instrumentation (free, open-source)
- **Prometheus** (optional) - Metrics collection
- **Console logging** - Simple logging

### Development Tools
- **Git** - Version control
- **VS Code** - IDE
- **Postman/Thunder Client** - API testing

## Core Features

### 1. Data Pipeline (Simplified)
- **Input**: CSV file with house data (or synthetic data generation)
- **Processing**: 
  - Load data from S3 or local file
  - Basic cleaning (handle missing values, encode categoricals)
  - Feature engineering (simple transformations)
  - Save processed data to S3 (Bronze → Silver concept)
- **Output**: Clean dataset ready for training

### 2. ML Training Pipeline
- **Training Script**:
  - Load processed data
  - Train Random Forest or XGBoost model
  - Evaluate (RMSE, R², MAE)
  - Log experiment to MLflow (parameters, metrics, artifacts)
  - Register model in MLflow Model Registry
  - Save model to S3
- **MLflow Tracking**:
  - Track hyperparameters
  - Log metrics (accuracy, loss)
  - Store model artifacts
  - Version control models

### 3. Feature Store (Simplified)
- **Offline Store**: CSV/Parquet files in S3 (simulates offline feature store)
- **Online Store**: In-memory cache or SQLite (for real-time features)
- **Feature Registry**: Simple JSON/YAML file defining features

### 4. Inference API (FastAPI)
- **Endpoints**:
  - `POST /api/v1/predict` - Get prediction
  - `GET /api/v1/models` - List available models
  - `GET /api/v1/models/{model_version}` - Get model info
  - `GET /api/v1/health` - Health check
  - `GET /docs` - Auto-generated API documentation
- **Features**:
  - Request validation (Pydantic models)
  - Load model from MLflow or S3
  - Feature transformation
  - Prediction with confidence score
  - Error handling
  - Rate limiting (simple in-memory)
  - CORS enabled for frontend

### 5. Web Frontend
- **Pages**:
  - Home page with prediction form
  - Results page with visualization
  - Model info page (showing MLflow metrics)
- **Features**:
  - Input form for house features
  - Real-time API calls
  - Loading states
  - Error handling
  - Responsive design
  - Charts (using Chart.js or Recharts)

### 6. Observability
- **Logging**: Structured logging with Python logging
- **Metrics**: Basic metrics (request count, latency, error rate)
- **Tracing**: OpenTelemetry instrumentation (optional but recommended)
- **Health Checks**: API health endpoint

### 7. Containerization
- **Dockerfile** for API service
- **Dockerfile** for frontend (or use Next.js standalone)
- **docker-compose.yml** to run all services locally

## Project Structure
```
ml-prediction-platform/
├── data/
│   ├── raw/              # Raw data (Bronze)
│   ├── processed/        # Cleaned data (Silver)
│   └── features/         # Feature store
├── ml/
│   ├── training/         # Training scripts
│   ├── models/           # Saved models
│   └── feature_store/    # Feature definitions
├── api/
│   ├── app/
│   │   ├── main.py       # FastAPI app
│   │   ├── models/       # Pydantic models
│   │   ├── services/     # Business logic
│   │   └── utils/        # Utilities
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/        # Next.js pages or React components
│   │   ├── components/   # UI components
│   │   └── services/     # API client
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── .env.example
└── README.md
```

## Success Criteria
✅ Model trains successfully and logs to MLflow  
✅ API serves predictions with < 200ms latency  
✅ Frontend displays predictions with visualizations  
✅ All services run via Docker Compose  
✅ Code is clean, documented, and follows best practices  
✅ README explains setup and usage  
✅ Project can be demonstrated in interviews  

## Resume Points
After completion, you can highlight:
- **Full-Stack Development**: React/Next.js frontend + FastAPI backend
- **MLOps**: MLflow for experiment tracking, model versioning, and registry
- **Cloud Services**: AWS S3 for data storage and model artifacts
- **API Development**: RESTful API design with FastAPI, request validation, error handling
- **Containerization**: Docker and Docker Compose for deployment
- **Observability**: Logging, metrics, and OpenTelemetry instrumentation
- **Best Practices**: Code organization, type safety, documentation

## Learning Outcomes
By completing this project, you will understand:
1. End-to-end ML workflow (data → training → serving)
2. MLflow for experiment tracking and model management
3. Building production-ready APIs with FastAPI
4. Frontend-backend integration
5. Cloud storage integration (S3)
6. Containerization and orchestration
7. Basic observability patterns

## Constraints & Simplifications
- **No streaming**: Batch processing only
- **No Delta Lake**: Use CSV/Parquet files
- **No Spark**: Use pandas for data processing
- **No Kubernetes**: Docker Compose for local deployment
- **No authentication**: Skip auth for MVP (add later if needed)
- **No CI/CD**: Manual deployment (can add GitHub Actions later)
- **Simple feature store**: Files/SQLite instead of dedicated service
- **Local MLflow**: Run MLflow tracking server locally (not Databricks)

## Next Steps (Post-MVP)
- Add authentication (JWT tokens)
- Implement CI/CD pipeline (GitHub Actions)
- Add data drift detection
- Deploy to AWS (ECS/Fargate or EC2)
- Add more sophisticated feature store
- Implement A/B testing for models
- Add monitoring dashboards

## Resources Needed
- AWS Free Tier account (for S3)
- Python 3.10+ installed
- Node.js 18+ installed
- Docker Desktop installed
- Git installed
- Code editor (VS Code recommended)

---

**Note**: This is a learning-focused MVP. Focus on understanding concepts rather than building a production-grade system. The goal is to demonstrate skills and create a portfolio piece.
