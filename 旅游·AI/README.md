# AI Travel Platform MVP

## Core Product Modules

1. Inspiration
- AI destination recommendation from budget + days + preferences
- Tech: embedding-style matching, vector scoring, tag matching

2. Planning
- Structured itinerary generation
- Day/activity/location/time/transport/cost output

3. Optimization
- Route optimization with objectives:
  - shortest_path
  - least_time
  - least_transfer
- Transport modes:
  - walk
  - subway
  - taxi

4. Budget
- Flight/hotel/food/transport/tickets breakdown
- Total budget, daily budget, savings tips

5. Booking
- MVP placeholder page, API-ready integration point

6. Travel Assistant
- Metro/booking/weather/crowd alerts
- Conversational itinerary updates

7. Social
- Guide generation (Xiaohongshu/Moments/PDF)
- Community sharing/copy/favorite/comment

## System Architecture

Frontend (Next.js)
-> API Gateway (FastAPI routers)
-> Backend Services
-> AI Services
-> External APIs (Map/LLM/Booking providers, pluggable)

### Backend services (current module mapping)
- user-service: auth
- trip-service: trip create/get
- route-service: route optimizer
- budget-service: budget estimator
- booking-service: placeholder integration module
- community-service: posts/favorite/comment/copy

### AI services (current module mapping)
- recommendation-agent: inspiration engine
- itinerary-agent: planner engine
- budget-agent: budget engine
- content-agent: guide generation engine
- assistant-agent: assistant alert engine

## API Endpoints

### Auth
- POST `/auth/register`
- POST `/auth/login`

### Trip
- POST `/trip/create`
- GET `/trip/{id}`

### AI
- POST `/ai/inspiration`
- POST `/ai/generate-itinerary`
- POST `/ai/optimize-route`
- POST `/ai/calculate-budget`
- POST `/ai/generate-guides`
- POST `/ai/assistant-context`
- POST `/ai/chat`

### Community
- POST `/community/posts`
- GET `/community/posts`
- POST `/community/posts/{id}/like`
- POST `/community/posts/{id}/favorite`
- POST `/community/posts/{id}/copy-route`
- POST `/community/posts/{id}/comments`

## Frontend Routes

- `/inspiration`
- `/planning`
- `/optimization`
- `/budget`
- `/booking`
- `/assistant`
- `/social`
- `/trip/[id]`

## Tech Stack

- Frontend: Next.js 14, React, Tailwind, Mapbox GL (planned)
- Backend: FastAPI
- AI: LLM API + Embedding/Vector-style retrieval (MVP local)
- Data: PostgreSQL/SQLite, Redis (planned), Vector DB (planned)

## Local Run

### Backend
```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
copy .env.example .env.local
npm run dev
```

## Gemini 2.5 Flash 接入

已接入 `gemini-2.5-flash`，并支持密钥加密存储。

环境变量：
- `GEMINI_MODEL=gemini-2.5-flash`
- `GEMINI_API_KEY`（可选，明文）
- `GEMINI_API_KEY_ENCRYPTED`（推荐）
- `APP_ENCRYPTION_KEY`（用于解密）

加密脚本：
```bash
cd backend
python scripts/encrypt_secret.py --secret "YOUR_GEMINI_KEY"
```

将输出的 `APP_ENCRYPTION_KEY` 与 `GEMINI_API_KEY_ENCRYPTED` 写入 `.env`。
