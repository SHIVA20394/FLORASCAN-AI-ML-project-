# FloraScan AI - Quick Start Guide

Get FloraScan AI running locally in minutes.

## Prerequisites

- **Python 3.10+**
- **Node.js 18+**
- **PostgreSQL 14+**
- **Docker & Docker Compose** (optional, for easy setup)

---

## Option 1: Docker Compose (Easiest)

```bash
# Clone and navigate
cd FLORASCAN-AI

# Copy environment files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend
```

**Access:**
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- Database: localhost:5432 (postgres/postgres)

---

## Option 2: Manual Setup

### 1. Database Setup

```bash
# Create database
createdb florascan

# Or using psql
psql -U postgres -c "CREATE DATABASE florascan;"
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your database URL and secrets

# Run migrations
alembic upgrade head

# Start server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env if needed (VITE_API_URL)

# Start dev server
npm run dev
```

---

## Quick Test

1. Open http://localhost:5173
2. Click "Get Started" to register
3. Go to "Scan Plant" page
4. Upload a plant leaf image (or use camera)
5. Click "Analyze Image"
6. View results!

---

## Project Structure

```
FLORASCAN-AI/
├── backend/                 # FastAPI backend
│   ├── app/
│   │   ├── api/            # API routes
│   │   ├── core/           # Config, database, security
│   │   ├── models/         # SQLAlchemy models
│   │   ├── schemas/        # Pydantic schemas
│   │   ├── services/       # Business logic
│   │   └── ml/             # ML inference
│   ├── alembic/            # Database migrations
│   └── requirements.txt
├── frontend/               # React + TypeScript frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── layouts/        # Layout components
│   │   ├── services/       # API services
│   │   ├── hooks/          # Custom hooks
│   │   └── types/          # TypeScript types
│   └── package.json
├── ml/                     # ML pipeline
│   ├── datasets/           # Dataset handling
│   ├── preprocessing/      # Image preprocessing
│   ├── training/           # Training scripts
│   ├── evaluation/         # Evaluation scripts
│   └── models/             # Saved models
├── docs/                   # Documentation
├── docker-compose.yml
└── README.md
```

---

## Key Features Implemented

✅ **Authentication** - JWT-based auth with register/login/password reset  
✅ **Plant Scanning** - Upload/capture images, AI analysis  
✅ **Results Dashboard** - Detailed disease info, treatments, recommendations  
✅ **Scan History** - Paginated, filterable history with images  
✅ **Plant Library** - Browse plants, diseases, categories  
✅ **User Profile** - Settings, notifications, statistics  
✅ **Admin Panel** - User/plant/disease/model/feedback management  
✅ **ML Pipeline** - Training, evaluation, model versioning  
✅ **Responsive UI** - Mobile-first, dark mode support  

---

## Development Commands

### Backend
```bash
# Run tests
pytest

# Create migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Shell
python -c "from app.core.database import engine; from app.models import *; print('Models loaded')"
```

### Frontend
```bash
# Build for production
npm run build

# Preview production build
npm run preview

# Lint
npm run lint
```

### ML Training
```bash
cd ml/training
python train.py --architecture mobilenet_v2 --epochs 50
```

---

## Environment Variables

### Backend (.env)
```bash
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/florascan
SECRET_KEY=your-secret-key-min-32-chars
DEBUG=true
BACKEND_CORS_ORIGINS=["http://localhost:5173"]
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_S3_BUCKET=florascan-images
```

### Frontend (.env)
```bash
VITE_API_URL=http://localhost:8000/api/v1
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register user |
| POST | `/api/v1/auth/login` | Login |
| GET | `/api/v1/auth/profile` | Get profile |
| POST | `/api/v1/predictions/analyze` | Analyze plant image |
| GET | `/api/v1/predictions` | List predictions |
| GET | `/api/v1/predictions/{id}` | Get prediction details |
| GET | `/api/v1/plants` | List plants |
| GET | `/api/v1/plants/{id}` | Get plant details |
| GET | `/api/v1/diseases` | List diseases |
| GET | `/api/v1/dashboard/stats` | User dashboard stats |

---

## Troubleshooting

### Database Connection Failed
```bash
# Check PostgreSQL is running
pg_isready

# Verify connection
psql -U postgres -d florascan -c "SELECT 1;"
```

### Module Import Errors
```bash
# Reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

### Frontend Build Errors
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### CORS Errors
- Ensure `BACKEND_CORS_ORIGINS` includes `http://localhost:5173`
- Check frontend `.env` has correct `VITE_API_URL`

---

## Next Steps

1. **Train Custom Model** - Follow `docs/ML_TRAINING.md`
2. **Deploy to Production** - Follow `docs/DEPLOYMENT.md`
3. **Add More Plants** - Use Admin Panel or API
4. **Customize UI** - Modify Tailwind config in `frontend/tailwind.config.js`

---

## Support

- **Documentation**: `docs/`
- **API Docs**: http://localhost:8000/docs (when running)
- **Issues**: GitHub Issues