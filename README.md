# MLOps Prediction Platform

A full-stack machine learning platform demonstrating end-to-end ML workflows: data processing, model training with experiment tracking, model serving via REST API, and an interactive web frontend.

## 🎯 Project Overview

This project showcases modern MLOps practices using industry-grade technologies:

- **Backend**: FastAPI (Python) with MLflow integration
- **Frontend**: Next.js 14 (App Router) with React Query
- **ML**: scikit-learn models with MLflow tracking
- **Cloud**: AWS S3 for data and model storage
- **Infrastructure**: Docker & Docker Compose

## 🏗️ Architecture

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │
       ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Frontend   │─────▶│  FastAPI    │─────▶│   MLflow    │
│  (Next.js)  │      │    API      │      │   Server    │
└─────────────┘      └──────┬──────┘      └─────────────┘
                            │
                            ▼
                      ┌─────────────┐
                      │   AWS S3    │
                      │ (Data/Models)│
                      └─────────────┘
```

## 🚀 Quick Start

### Prerequisites

- **Docker Desktop** installed and running
- **AWS Account** (free tier) with S3 bucket created
- **Python 3.10+** (for local development)
- **Node.js 18+** (for local development)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ml-prediction-platform
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your AWS credentials
   ```

3. **Start all services with Docker Compose**
   ```bash
   docker-compose up --build
   ```

4. **Access the services**
   - Frontend: http://localhost:3000
   - API: http://localhost:8000
   - API Docs: http://localhost:8000/docs
   - MLflow UI: http://localhost:5000

## 📁 Project Structure

```
ml-prediction-platform/
├── api/                    # FastAPI backend
│   ├── app/
│   │   ├── main.py         # FastAPI application
│   │   ├── models/         # Pydantic models
│   │   ├── services/       # Business logic
│   │   ├── routers/        # API routes
│   │   └── utils/          # Utilities
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/               # Next.js frontend
│   ├── src/
│   │   ├── app/            # Next.js App Router
│   │   ├── components/     # React components
│   │   ├── lib/            # API client, utils
│   │   └── types/          # TypeScript types
│   ├── Dockerfile
│   └── package.json
│
├── ml/                     # ML training scripts
│   ├── training/          # Training pipeline
│   └── feature_store/     # Feature definitions
│
├── data/                   # Data storage (local)
│   ├── raw/               # Bronze layer
│   ├── processed/         # Silver layer
│   └── features/          # Gold layer
│
├── docker-compose.yml      # Service orchestration
├── .env.example           # Environment template
└── README.md              # This file
```

## 🛠️ Technology Stack

### Backend
- **FastAPI**: Modern, fast Python web framework
- **MLflow**: Experiment tracking and model registry
- **scikit-learn**: Machine learning models
- **pandas**: Data processing
- **boto3**: AWS S3 integration

### Frontend
- **Next.js 14**: React framework with App Router
- **TypeScript**: Type safety
- **TanStack Query**: Data fetching and caching
- **React Hook Form + Zod**: Form management and validation
- **Tailwind CSS**: Styling
- **Zustand**: State management

### Infrastructure
- **Docker**: Containerization
- **Docker Compose**: Local orchestration
- **AWS S3**: Cloud storage

## 📚 Features

### Data Pipeline
- **Bronze Layer**: Raw data ingestion
- **Silver Layer**: Cleaned and validated data
- **Gold Layer**: ML-ready features

### ML Training
- Model training with scikit-learn
- Experiment tracking with MLflow
- Model versioning and registry
- Metrics logging (RMSE, R², MAE)

### API
- RESTful API with FastAPI
- Request validation with Pydantic
- Model inference endpoints
- Health checks and monitoring

### Frontend
- Interactive prediction form
- Real-time API integration
- Results visualization
- Model information display

## 🔧 Development

### Running Services Individually

**Backend API:**
```bash
cd api
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

**MLflow Server:**
```bash
mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:///mlflow.db
```

### Training a Model

```bash
cd ml/training
python train.py
```

## 📖 API Documentation

Once the API is running, visit:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Key Endpoints

- `POST /api/v1/predict` - Get prediction
- `GET /api/v1/models` - List models
- `GET /api/v1/models/{version}` - Model details
- `GET /api/v1/health` - Health check

## 🧪 Testing

```bash
# Backend tests
cd api
pytest

# Frontend tests
cd frontend
npm test
```

## 📝 Environment Variables

See `.env.example` for all required environment variables.

**Required:**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_S3_BUCKET`
- `MLFLOW_TRACKING_URI`

## 🎓 Learning Outcomes

By completing this project, you'll understand:

1. End-to-end ML workflow (data → training → serving)
2. MLflow for experiment tracking and model management
3. Building production-ready APIs with FastAPI
4. Modern frontend development with Next.js
5. Cloud storage integration (AWS S3)
6. Containerization and orchestration
7. Industry-grade architecture patterns

## 📄 License

This project is for educational purposes.

## 🤝 Contributing

This is a learning project. Feel free to fork and modify for your own learning!

## 📧 Contact

For questions or feedback, please open an issue in the repository.

---

**Built with ❤️ for learning MLOps and full-stack development**
