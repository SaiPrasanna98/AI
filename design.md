# Design Document: MLOps Prediction Platform MVP

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User Browser                          │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP/HTTPS
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                       │
│  - React Components                                         │
│  - API Client (Axios)                                       │
│  - UI/UX                                                    │
└──────────────────────────┬──────────────────────────────────┘
                           │ REST API
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Backend API (FastAPI)                       │
│  - REST Endpoints                                           │
│  - Request Validation                                       │
│  - Model Loading & Inference                                 │
│  - Rate Limiting                                            │
└──────────┬──────────────────────────────┬───────────────────┘
           │                              │
           │                              │
           ▼                              ▼
┌──────────────────────┐    ┌──────────────────────────────┐
│   MLflow Server      │    │      AWS S3                  │
│  - Experiment Track  │    │  - Raw Data (Bronze)         │
│  - Model Registry    │    │  - Processed Data (Silver)    │
│  - Artifacts Store   │    │  - Model Artifacts           │
└──────────────────────┘    │  - Feature Store             │
                            └──────────────────────────────┘
```

### 1.2 Component Architecture

#### Frontend Layer (Industry-Grade Stack)
- **Framework**: Next.js 14+ (App Router) - Industry standard for production React apps
- **Language**: TypeScript - Type safety, better DX, industry requirement
- **Styling**: Tailwind CSS - Utility-first, maintainable, industry standard
- **Data Fetching**: TanStack Query (React Query) - Industry standard for server state
- **API Client**: Axios + React Query integration - Robust HTTP client with caching
- **Form Management**: React Hook Form + Zod - Industry standard form validation
- **State Management**: Zustand (for client state) - Lightweight, modern alternative to Redux
- **Charts**: Recharts - React-native, type-safe charting
- **Error Handling**: React Error Boundaries - Proper error UI
- **Code Quality**: ESLint + Prettier - Industry standard tooling
- **Testing**: Vitest + React Testing Library - Modern testing stack

#### Backend Layer
- **Framework**: FastAPI
- **Language**: Python 3.10+
- **Validation**: Pydantic models
- **Async Support**: FastAPI async/await
- **CORS**: FastAPI CORS middleware

#### ML Layer
- **Training**: scikit-learn (Random Forest/XGBoost)
- **Tracking**: MLflow
- **Data Processing**: pandas
- **Model Storage**: MLflow Model Registry + S3

#### Infrastructure Layer
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Cloud Storage**: AWS S3
- **Observability**: OpenTelemetry + Python logging

## 2. Module Design

### 2.1 Frontend Modules (Industry-Grade Structure)

```
frontend/
├── src/
│   ├── app/                          # Next.js 14 App Router
│   │   ├── layout.tsx                # Root layout with providers
│   │   ├── page.tsx                  # Home page (prediction form)
│   │   ├── results/
│   │   │   └── page.tsx              # Results page
│   │   ├── models/
│   │   │   └── page.tsx              # Model info page
│   │   ├── error.tsx                 # Error boundary
│   │   ├── loading.tsx               # Loading UI
│   │   └── not-found.tsx             # 404 page
│   ├── components/
│   │   ├── ui/                       # Reusable UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Card.tsx
│   │   │   └── LoadingSpinner.tsx
│   │   ├── forms/
│   │   │   └── PredictionForm.tsx   # Form with React Hook Form + Zod
│   │   ├── features/
│   │   │   ├── PredictionResult.tsx  # Results display
│   │   │   └── ModelInfo.tsx         # Model metrics
│   │   └── layout/
│   │       ├── Header.tsx
│   │       └── Footer.tsx
│   ├── lib/
│   │   ├── api/
│   │   │   ├── client.ts             # Axios instance with interceptors
│   │   │   ├── endpoints.ts          # API endpoint definitions
│   │   │   └── queries.ts            # React Query hooks
│   │   ├── utils/
│   │   │   ├── formatters.ts         # Data formatting
│   │   │   └── validators.ts         # Zod schemas
│   │   └── store/
│   │       └── useStore.ts            # Zustand store
│   ├── types/
│   │   ├── api.ts                    # API request/response types
│   │   ├── models.ts                 # Domain models
│   │   └── index.ts                  # Re-exports
│   ├── hooks/
│   │   ├── usePrediction.ts          # Custom hooks
│   │   └── useModelInfo.ts
│   └── styles/
│       └── globals.css               # Global styles + Tailwind
├── public/                            # Static assets
├── .env.local.example                 # Environment variables template
├── .eslintrc.json                     # ESLint config
├── .prettierrc                        # Prettier config
├── next.config.js                     # Next.js config
├── tailwind.config.ts                 # Tailwind config
├── tsconfig.json                      # TypeScript config
├── vitest.config.ts                   # Vitest config
├── Dockerfile
└── package.json
```

**Industry-Grade Architecture Decisions:**

1. **Next.js 14 App Router** (not Pages Router):
   - ✅ Modern, industry-standard (2024+)
   - ✅ Server Components by default (better performance)
   - ✅ Built-in layouts, loading, error boundaries
   - ✅ Better SEO and performance
   - ✅ Used by: Vercel, Netflix, TikTok, Hulu

2. **TanStack Query (React Query)**:
   - ✅ Automatic caching and refetching
   - ✅ Background updates
   - ✅ Optimistic updates
   - ✅ Better than manual useEffect + Axios
   - ✅ Industry standard for data fetching
   - ✅ Used by: GitHub, Shopify, Microsoft

3. **React Hook Form + Zod**:
   - ✅ Performance (uncontrolled components, less re-renders)
   - ✅ Type-safe validation
   - ✅ Better UX
   - ✅ Industry standard combo
   - ✅ Used by: Airbnb, Stripe, Atlassian

4. **Zustand for State Management**:
   - ✅ Simpler than Redux (no boilerplate)
   - ✅ TypeScript-first
   - ✅ Perfect for client-side state
   - ✅ Modern alternative to Redux
   - ✅ Used by: GitHub, Vercel

5. **Component Organization**:
   - ✅ `ui/` - Reusable primitives (Button, Input, Card)
   - ✅ `features/` - Feature-specific components
   - ✅ `forms/` - Form components
   - ✅ Separation of concerns (industry pattern)

6. **Type Safety**:
   - ✅ Shared types between frontend/backend
   - ✅ Zod schemas for runtime validation
   - ✅ Full TypeScript coverage
   - ✅ Type-safe API calls

7. **Code Quality Tools**:
   - ✅ ESLint - Code linting
   - ✅ Prettier - Code formatting
   - ✅ Vitest - Modern testing (faster than Jest)
   - ✅ Industry standard tooling

### 2.2 Backend Modules

```
api/
├── app/
│   ├── main.py                 # FastAPI application entry
│   ├── config.py               # Configuration management
│   ├── models/                 # Pydantic models
│   │   ├── request.py          # Request schemas
│   │   └── response.py         # Response schemas
│   ├── services/               # Business logic
│   │   ├── model_service.py    # Model loading & inference
│   │   ├── feature_service.py  # Feature transformation
│   │   └── mlflow_service.py   # MLflow integration
│   ├── routers/                # API route handlers
│   │   ├── predict.py          # Prediction endpoint
│   │   ├── models.py           # Model info endpoints
│   │   └── health.py           # Health check
│   ├── middleware/             # Custom middleware
│   │   ├── rate_limit.py       # Rate limiting
│   │   └── logging.py          # Request logging
│   └── utils/                  # Utilities
│       ├── logger.py            # Logging setup
│       └── errors.py            # Error handlers
├── Dockerfile
├── requirements.txt
└── .env.example
```

**Key Modules:**
- **main.py**: FastAPI app initialization, middleware setup, route registration
- **model_service.py**: Loads models from MLflow/S3, performs inference
- **feature_service.py**: Transforms raw input to model features
- **mlflow_service.py**: Interacts with MLflow tracking server

### 2.3 ML Training Modules

```
ml/
├── training/
│   ├── train.py                # Main training script
│   ├── data_loader.py          # Data loading utilities
│   ├── feature_engineering.py  # Feature transformations
│   └── evaluator.py            # Model evaluation
├── feature_store/
│   ├── feature_registry.yaml   # Feature definitions
│   └── feature_compute.py      # Feature computation logic
└── scripts/
    └── generate_data.py        # Synthetic data generation (optional)
```

**Key Modules:**
- **train.py**: Orchestrates training pipeline, MLflow logging
- **data_loader.py**: Loads data from S3/local, handles preprocessing
- **feature_engineering.py**: Applies feature transformations
- **evaluator.py**: Calculates metrics (RMSE, R², MAE)

## 3. API Specifications

### 3.1 API Endpoints

#### POST /api/v1/predict
**Description**: Get prediction for input features

**Request Body**:
```json
{
  "bedrooms": 3,
  "bathrooms": 2,
  "sqft_living": 1500,
  "sqft_lot": 4000,
  "floors": 2,
  "waterfront": 0,
  "view": 0,
  "condition": 3,
  "grade": 7,
  "sqft_above": 1500,
  "sqft_basement": 0,
  "yr_built": 2000,
  "yr_renovated": 0,
  "zipcode": 98101,
  "lat": 47.6062,
  "long": -122.3321,
  "sqft_living15": 1500,
  "sqft_lot15": 4000
}
```

**Response** (200 OK):
```json
{
  "prediction": 450000.50,
  "confidence_score": 0.85,
  "model_version": "v1.0",
  "model_name": "house_price_predictor",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Error Response** (400 Bad Request):
```json
{
  "error": "ValidationError",
  "message": "Invalid input: bedrooms must be >= 0",
  "details": {...}
}
```

#### GET /api/v1/models
**Description**: List all available models

**Response** (200 OK):
```json
{
  "models": [
    {
      "name": "house_price_predictor",
      "version": "v1.0",
      "stage": "Production",
      "metrics": {
        "rmse": 125000.50,
        "r2": 0.85,
        "mae": 95000.25
      },
      "created_at": "2024-01-15T08:00:00Z"
    }
  ]
}
```

#### GET /api/v1/models/{model_version}
**Description**: Get detailed model information

**Path Parameters**:
- `model_version`: Model version (e.g., "v1.0")

**Response** (200 OK):
```json
{
  "name": "house_price_predictor",
  "version": "v1.0",
  "stage": "Production",
  "metrics": {
    "rmse": 125000.50,
    "r2": 0.85,
    "mae": 95000.25
  },
  "parameters": {
    "n_estimators": 100,
    "max_depth": 10,
    "random_state": 42
  },
  "training_data_version": "2024-01-15",
  "created_at": "2024-01-15T08:00:00Z"
}
```

#### GET /api/v1/health
**Description**: Health check endpoint

**Response** (200 OK):
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00Z",
  "services": {
    "mlflow": "connected",
    "s3": "connected",
    "model": "loaded"
  }
}
```

### 3.2 API Design Principles

1. **RESTful Design**: Resource-based URLs, proper HTTP methods
2. **Versioning**: `/api/v1/` prefix for future compatibility
3. **Validation**: Pydantic models for request/response validation
4. **Error Handling**: Consistent error response format
5. **Documentation**: Auto-generated OpenAPI/Swagger docs at `/docs`
6. **CORS**: Enabled for frontend domain
7. **Rate Limiting**: Simple in-memory rate limiter (e.g., 100 req/min)

## 4. Data Flow

### 4.1 Training Pipeline Flow

```
1. Data Ingestion
   Raw CSV → S3 (Bronze Layer)
   
2. Data Processing
   S3 (Bronze) → pandas → Clean/Transform → S3 (Silver Layer)
   
3. Feature Engineering
   S3 (Silver) → Feature Transformations → Feature Store (S3)
   
4. Model Training
   Feature Store → Train/Test Split → scikit-learn → Model
   
5. Model Evaluation
   Model → Test Set → Metrics (RMSE, R², MAE)
   
6. MLflow Logging
   Parameters + Metrics + Artifacts → MLflow Tracking Server
   
7. Model Registration
   Model → MLflow Model Registry → S3 (Model Artifacts)
```

### 4.2 Inference Flow

```
1. User Input
   Frontend Form → HTTP POST → FastAPI /api/v1/predict
   
2. Request Validation
   Raw Input → Pydantic Model → Validated Features
   
3. Feature Transformation
   Validated Features → Feature Service → Model-Ready Features
   
4. Model Loading
   MLflow Registry → Load Model → In-Memory Model Object
   
5. Prediction
   Model-Ready Features → Model.predict() → Raw Prediction
   
6. Response Formation
   Raw Prediction → Confidence Calculation → Response Object
   
7. Return to User
   Response Object → JSON → Frontend → Display
```

### 4.3 Data Storage Flow (Medallion Architecture - Simplified)

```
Bronze Layer (Raw Data)
├── Location: S3://bucket/data/bronze/
├── Format: CSV/Parquet
├── Schema: As ingested (no validation)
└── Purpose: Raw data preservation

Silver Layer (Cleaned Data)
├── Location: S3://bucket/data/silver/
├── Format: Parquet
├── Schema: Validated, cleaned, deduplicated
└── Purpose: Quality-assured data for ML

Gold Layer (Features)
├── Location: S3://bucket/data/gold/features/
├── Format: Parquet
├── Schema: Engineered features
└── Purpose: ML-ready features

Model Artifacts
├── Location: S3://bucket/models/
├── Format: MLflow model format (.pkl or native)
└── Purpose: Model versioning and deployment
```

## 5. Database/Storage Schema

### 5.1 Feature Store Schema (Simplified)

**Offline Feature Store** (Parquet files in S3):
```python
{
  "house_id": str,
  "timestamp": datetime,
  "bedrooms": int,
  "bathrooms": float,
  "sqft_living": int,
  "sqft_lot": int,
  "floors": float,
  "waterfront": int,
  "view": int,
  "condition": int,
  "grade": int,
  "sqft_above": int,
  "sqft_basement": int,
  "yr_built": int,
  "yr_renovated": int,
  "zipcode": int,
  "lat": float,
  "long": float,
  "sqft_living15": int,
  "sqft_lot15": int,
  "price": float  # Target variable (for training only)
}
```

**Online Feature Store** (SQLite or in-memory cache):
```sql
CREATE TABLE features (
    feature_key TEXT PRIMARY KEY,
    feature_value TEXT,
    updated_at TIMESTAMP
);
```

### 5.2 MLflow Schema

**Experiment Tracking**:
- Experiment Name: "house_price_prediction"
- Run Parameters: `n_estimators`, `max_depth`, `random_state`, etc.
- Run Metrics: `rmse`, `r2`, `mae`, `train_time`
- Run Artifacts: Model file, feature importance plot, evaluation report

**Model Registry**:
- Model Name: "house_price_predictor"
- Versions: v1.0, v1.1, etc.
- Stages: None → Staging → Production
- Metadata: Training data version, code commit hash

### 5.3 S3 Bucket Structure

```
s3://ml-prediction-platform/
├── data/
│   ├── bronze/
│   │   └── raw_data.csv
│   ├── silver/
│   │   └── processed_data.parquet
│   └── gold/
│       └── features.parquet
├── models/
│   └── house_price_predictor/
│       ├── v1.0/
│       └── v1.1/
└── mlflow/
    └── artifacts/
```

## 6. Technology Choices & Rationale

### 6.1 Backend: FastAPI
**Why**: 
- High performance (async support)
- Automatic OpenAPI documentation
- Type validation with Pydantic
- Easy to learn and deploy
- Great for ML inference APIs

### 6.2 Frontend: Next.js 14+ (App Router) - Industry-Grade Stack
**Why This is Industry-Grade**:

**Next.js 14 App Router**:
- ✅ **Industry Standard**: Used by Vercel, Netflix, TikTok, Hulu, GitHub
- ✅ **Server Components**: Better performance, less JavaScript bundle
- ✅ **Built-in Optimizations**: Image optimization, font optimization, code splitting
- ✅ **SEO-Friendly**: Server-side rendering out of the box
- ✅ **TypeScript First**: Excellent TypeScript support
- ✅ **Production-Ready**: Battle-tested at scale

**TanStack Query (React Query)**:
- ✅ **Industry Standard**: Used by GitHub, Shopify, Microsoft
- ✅ **Automatic Caching**: Reduces API calls, improves UX
- ✅ **Background Refetching**: Keeps data fresh automatically
- ✅ **Optimistic Updates**: Better perceived performance
- ✅ **Better than useEffect**: Eliminates manual loading/error states

**React Hook Form + Zod**:
- ✅ **Performance**: Uncontrolled components = less re-renders
- ✅ **Type Safety**: Zod schemas = runtime + compile-time validation
- ✅ **Industry Standard**: Used by Airbnb, Stripe, Atlassian
- ✅ **Better UX**: Instant validation feedback

**Zustand**:
- ✅ **Modern Alternative**: Simpler than Redux, no boilerplate
- ✅ **TypeScript-First**: Excellent type inference
- ✅ **Lightweight**: Small bundle size
- ✅ **Used by**: GitHub, Vercel

**Why Not Alternatives**:
- ❌ **Pages Router**: Legacy, App Router is the future
- ❌ **useState + useEffect**: Manual data fetching is error-prone
- ❌ **Redux**: Too much boilerplate for this use case
- ❌ **Formik**: Slower, more re-renders than React Hook Form

### 6.3 ML Tracking: MLflow
**Why**:
- Industry standard for MLOps
- Free and open-source
- Model registry built-in
- Easy integration with scikit-learn
- Can run locally (no cloud dependency)

### 6.4 Cloud Storage: AWS S3
**Why**:
- Free tier (5GB, 20K requests/month)
- Industry standard
- Reliable and scalable
- Easy integration with Python (boto3)
- Demonstrates cloud skills

### 6.5 Containerization: Docker
**Why**:
- Industry standard
- Reproducible environments
- Easy deployment
- Docker Compose for local orchestration
- Resume-worthy skill

## 7. Deployment Architecture

### 7.1 Local Development (Docker Compose)

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - API_URL=http://api:8000
    depends_on:
      - api

  api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      - MLFLOW_TRACKING_URI=http://mlflow:5000
      - AWS_S3_BUCKET=ml-prediction-platform
    depends_on:
      - mlflow

  mlflow:
    image: ghcr.io/mlflow/mlflow:v2.8.1
    ports:
      - "5000:5000"
    volumes:
      - ./mlflow:/mlflow
    command: mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:///mlflow/mlflow.db --default-artifact-root s3://ml-prediction-platform/mlflow/
```

### 7.2 Service Communication

- **Frontend ↔ API**: HTTP REST calls (port 8000)
- **API ↔ MLflow**: HTTP REST API (port 5000)
- **API ↔ S3**: AWS SDK (boto3) over HTTPS
- **Training Script ↔ MLflow**: MLflow Python client
- **Training Script ↔ S3**: AWS SDK (boto3)

### 7.3 Environment Variables

**API Service**:
```env
MLFLOW_TRACKING_URI=http://mlflow:5000
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=ml-prediction-platform
AWS_REGION=us-east-1
MODEL_NAME=house_price_predictor
MODEL_VERSION=latest
LOG_LEVEL=INFO
```

**Frontend Service**:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 8. Security Considerations (MVP - Basic)

### 8.1 Input Validation
- Pydantic models validate all inputs
- Type checking and range validation
- Sanitize user inputs

### 8.2 CORS Configuration
- Allow specific frontend origin only
- Restrict HTTP methods (GET, POST)

### 8.3 Rate Limiting
- Simple in-memory rate limiter
- 100 requests per minute per IP (configurable)

### 8.4 Secrets Management
- Environment variables for AWS credentials
- Never commit secrets to Git
- Use `.env` files (gitignored)

### 8.5 Error Handling
- Don't expose internal errors to users
- Log errors server-side
- Return generic error messages to clients

## 9. Observability Design

### 9.1 Logging
- **Structured Logging**: JSON format
- **Log Levels**: DEBUG, INFO, WARNING, ERROR
- **Log Categories**: 
  - Request/Response logs
  - Model inference logs
  - Error logs
  - Performance logs

### 9.2 Metrics (Basic)
- Request count
- Request latency (p50, p95, p99)
- Error rate
- Model inference time

### 9.3 Tracing (Optional)
- OpenTelemetry instrumentation
- Trace prediction requests end-to-end
- Span for: API → Feature Transform → Model Inference

## 10. Error Handling Strategy

### 10.1 API Error Responses

**Validation Error** (400):
```json
{
  "error": "ValidationError",
  "message": "Invalid input parameters",
  "details": {...}
}
```

**Model Not Found** (404):
```json
{
  "error": "ModelNotFound",
  "message": "Model version v1.0 not found"
}
```

**Internal Server Error** (500):
```json
{
  "error": "InternalServerError",
  "message": "An unexpected error occurred"
}
```

### 10.2 Frontend Error Handling
- Display user-friendly error messages
- Retry logic for transient errors
- Loading states during API calls
- Fallback UI for errors

## 11. Performance Considerations

### 11.1 Model Loading
- Lazy loading: Load model on first request
- Cache model in memory
- Model version can be hot-swapped

### 11.2 API Performance
- Async endpoints for I/O operations
- Connection pooling for S3/MLflow
- Response caching for model info endpoints

### 11.3 Frontend Performance
- Code splitting
- Lazy loading components
- Optimize bundle size

## 12. Testing Strategy (MVP - Basic)

### 12.1 Unit Tests
- Feature transformation logic
- Model service functions
- API route handlers

### 12.2 Integration Tests
- API endpoints (test client)
- MLflow integration
- S3 integration

### 12.3 Manual Testing
- End-to-end user flow
- Error scenarios
- Edge cases

---

## Design Decisions Summary

1. **Simplified Medallion Architecture**: Use S3 folders instead of Delta Lake
2. **Local MLflow**: Run MLflow server locally (not Databricks)
3. **No Authentication**: Skip for MVP (add later)
4. **In-Memory Rate Limiting**: Simple implementation (upgrade to Redis later)
5. **SQLite for Online Features**: Lightweight alternative to dedicated feature store
6. **Docker Compose**: Local deployment (not Kubernetes)
7. **Basic Observability**: Logging + optional OpenTelemetry (not full monitoring stack)

This design balances learning objectives with practical implementation within 1-2 days.
