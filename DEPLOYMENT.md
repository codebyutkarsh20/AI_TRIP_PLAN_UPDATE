# Deployment Guide for AI Trip Planner

## Free Deployment Options

### Option 1: Render.com (Recommended - Easiest)

#### Backend (FastAPI) Deployment:
1. **Create a Render account** at https://render.com
2. **Create a new Web Service**
3. **Connect your GitHub repository**
4. **Configure the service:**
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Environment Variables:**
     - `GROQ_API_KEY` (or `OPENAI_API_KEY`)
     - `OPENWEATHERMAP_API_KEY`
     - `GPLACES_API_KEY`
     - `EXCHANGE_RATE_API_KEY`
     - `TAVILY_API_KEY` (optional, for fallback search)

#### Frontend (Streamlit) Deployment:
1. **Create a new Web Service** on Render
2. **Configure:**
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
   - **Update BASE_URL** in `app.py` to your backend URL

**Note:** Update `BASE_URL` in `app.py` to point to your deployed backend URL.

### Option 2: Railway.app

1. **Sign up** at https://railway.app
2. **Create a new project** from GitHub
3. **Add environment variables** (same as above)
4. **Railway auto-detects** FastAPI and Streamlit apps
5. **Deploy both services** separately

### Option 3: Fly.io

1. **Install flyctl:** `curl -L https://fly.io/install.sh | sh`
2. **Login:** `fly auth login`
3. **Create apps:**
   - `fly launch` for backend
   - `fly launch` for frontend (separate app)
4. **Set secrets:** `fly secrets set GROQ_API_KEY=xxx ...`
5. **Deploy:** `fly deploy`

### Option 4: Streamlit Cloud (Frontend Only)

1. **Push code to GitHub**
2. **Go to** https://share.streamlit.io
3. **Connect repository**
4. **Select** `app.py` as main file
5. **Add secrets** for API keys
6. **Deploy**

**Note:** You'll still need to deploy the backend separately on Render/Railway.

### Option 5: Hugging Face Spaces

1. **Create account** at https://huggingface.co
2. **Create new Space** (Streamlit)
3. **Upload code** or connect GitHub
4. **Add secrets** in Space settings
5. **Deploy**

## Environment Variables Required

Create a `.env` file locally or set these in your deployment platform:

```env
GROQ_API_KEY=your_groq_api_key
# OR
OPENAI_API_KEY=your_openai_api_key

OPENWEATHERMAP_API_KEY=your_openweathermap_key
GPLACES_API_KEY=your_google_places_key
EXCHANGE_RATE_API_KEY=your_exchange_rate_key
TAVILY_API_KEY=your_tavily_key  # Optional
```

## Local Testing Before Deployment

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables** in `.env` file

3. **Run backend:**
   ```bash
   uvicorn main:app --reload
   ```

4. **Run frontend** (in another terminal):
   ```bash
   streamlit run app.py
   ```

5. **Test the application** at http://localhost:8501

## Quick Start Commands

### Backend
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Frontend
```bash
streamlit run app.py
```

## Recommended: Render.com Setup

1. **Backend Service:**
   - Name: `ai-trip-planner-backend`
   - Environment: Python 3
   - Build: `pip install -r requirements.txt`
   - Start: `uvicorn main:app --host 0.0.0.0 --port $PORT`

2. **Frontend Service:**
   - Name: `ai-trip-planner-frontend`
   - Environment: Python 3
   - Build: `pip install -r requirements.txt`
   - Start: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`

3. **Update app.py:**
   - Change `BASE_URL = "http://localhost:8000"` to your backend URL
   - Example: `BASE_URL = "https://ai-trip-planner-backend.onrender.com"`

## Cost Considerations

- **Render.com:** Free tier available (spins down after inactivity)
- **Railway:** $5/month free credit
- **Fly.io:** Free tier with limited resources
- **Streamlit Cloud:** Free for public repos
- **Hugging Face:** Free tier available

All platforms offer free tiers suitable for development and small-scale deployments.

