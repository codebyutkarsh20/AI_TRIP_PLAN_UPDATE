# AI Trip Planner - Code Summary

## Project Overview

This is an **AI-powered Travel Planning Agent** built with LangGraph, FastAPI, and Streamlit. It uses an agentic workflow to help users plan trips by gathering real-time information about destinations, weather, attractions, restaurants, activities, transportation, and expenses.

## Architecture

### Tech Stack
- **Backend:** FastAPI (REST API)
- **Frontend:** Streamlit (Web UI)
- **AI Framework:** LangGraph + LangChain
- **LLM Providers:** Groq (default) or OpenAI
- **Tools:** Multiple external APIs for real-time data

### Project Structure

```
AI_TRIP_PLAN_UPDATE/
├── agent/
│   └── agentic_workflow.py      # LangGraph workflow builder
├── config/
│   └── config.yaml               # LLM configuration
├── tools/                        # LangChain tools
│   ├── weather_info_tool.py      # Weather API integration
│   ├── place_search_tool.py      # Places/attractions search
│   ├── expense_calculator_tool.py # Cost calculations
│   └── currency_convertion_tool.py # Currency conversion
├── utils/                        # Utility modules
│   ├── model_loader.py           # LLM model initialization
│   ├── weather_info.py            # Weather service
│   ├── place_info_search.py      # Google Places + Tavily search
│   ├── expense_calculator.py     # Calculator logic
│   └── currency_convertor.py     # Currency conversion service
├── prompt_lib/
│   └── prompt.py                 # System prompt for AI agent
├── main.py                        # FastAPI backend server
└── app.py                         # Streamlit frontend
```

## Core Components

### 1. Agentic Workflow (`agent/agentic_workflow.py`)

**GraphBuilder Class:**
- Builds a LangGraph state graph for agentic workflow
- Integrates LLM with multiple tools
- Implements ReAct pattern (Reasoning + Acting)
- **Graph Structure:**
  ```
  START → agent → [tools_condition] → tools → agent → END
  ```

**Key Methods:**
- `__init__()`: Initializes LLM, loads tools, binds tools to LLM
- `agent_function()`: Main agent that processes user queries
- `build_graph()`: Constructs the LangGraph workflow
- `__call__()`: Returns compiled graph

### 2. Tools System

#### Weather Tool (`tools/weather_info_tool.py`)
- **Functions:**
  - `get_current_weather(city)`: Current weather data
  - `get_weather_forecast(city)`: 5-day forecast
- **API:** OpenWeatherMap

#### Place Search Tool (`tools/place_search_tool.py`)
- **Functions:**
  - `search_attractions(place)`: Tourist attractions
  - `search_restaurants(place)`: Restaurants and eateries
  - `search_activities(place)`: Activities and experiences
  - `search_transportation(place)`: Transportation options
- **APIs:** Google Places API (primary), Tavily Search (fallback)

#### Expense Calculator Tool (`tools/expense_calculator_tool.py`)
- **Functions:**
  - `estimate_total_hotel_cost(price_per_night, total_days)`: Hotel cost
  - `calculate_total_expense(*costs)`: Sum of expenses
  - `calculate_daily_expense_budget(total_cost, days)`: Daily budget

#### Currency Converter Tool (`tools/currency_convertion_tool.py`)
- **Function:**
  - `convert_currency(amount, from_currency, to_currency)`: Currency conversion
- **API:** ExchangeRate-API

### 3. Backend API (`main.py`)

**FastAPI Application:**
- **Endpoint:** `POST /query`
- **Request:** `{"question": "Plan a trip to..."}`
- **Response:** `{"answer": "..."}`
- **Features:**
  - CORS enabled
  - Error handling
  - Graph visualization (saves mermaid PNG)

### 4. Frontend (`app.py`)

**Streamlit Application:**
- Simple chat interface
- Sends queries to backend API
- Displays formatted travel plans in Markdown
- Error handling with user-friendly messages

### 5. Model Loader (`utils/model_loader.py`)

**ModelLoader Class:**
- Supports multiple LLM providers (Groq, OpenAI)
- Loads configuration from YAML
- Initializes appropriate ChatModel based on provider

### 6. Configuration (`config/config.yaml`)

```yaml
llm:
  groq:
    provider: groq
    model_name: "deepseek-r1-distill-llama-70b"
  openai:
    provider: openai
    model_name: "o4-mini"
```

## Workflow

1. **User Input:** User enters travel query in Streamlit UI
2. **API Request:** Frontend sends POST request to FastAPI backend
3. **Graph Execution:**
   - LangGraph agent receives query
   - Agent decides which tools to use
   - Tools fetch real-time data (weather, places, etc.)
   - Agent synthesizes information
   - Returns comprehensive travel plan
4. **Response:** Formatted travel plan displayed to user

## Key Features

✅ **Real-time Data:** Weather, places, restaurants from live APIs  
✅ **Cost Calculation:** Automatic expense estimation  
✅ **Currency Conversion:** Multi-currency support  
✅ **Comprehensive Planning:** Day-by-day itineraries, hotels, activities  
✅ **Fallback Mechanisms:** Tavily search if Google Places fails  
✅ **Agentic Workflow:** AI decides which tools to use dynamically  

## Bugs Fixed

1. ✅ **Import Error:** Fixed `currency_converter` → `currency_convertor` import
2. ✅ **Type Mismatch:** Fixed `price_per_night` type (str → float)
3. ✅ **Message Format:** Fixed LangChain message format (string → HumanMessage)
4. ✅ **Error Handling:** Fixed incorrect `raise` statement in Streamlit
5. ✅ **Missing Dependencies:** Added `uvicorn`, `pyyaml`, `langchain-core`
6. ✅ **Python Version:** Changed requirement from 3.13 to 3.10

## API Keys Required

- `GROQ_API_KEY` or `OPENAI_API_KEY` (LLM)
- `OPENWEATHERMAP_API_KEY` (Weather)
- `GPLACES_API_KEY` (Google Places)
- `EXCHANGE_RATE_API_KEY` (Currency)
- `TAVILY_API_KEY` (Optional, fallback search)

## Usage

### Local Development

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Create `.env` file with API keys

3. Start backend:
   ```bash
   uvicorn main:app --reload
   ```

4. Start frontend:
   ```bash
   streamlit run app.py
   ```

5. Access at http://localhost:8501

## Future Enhancements

- Add database for saving travel plans
- Implement user authentication
- Add PDF export functionality
- Support for multiple languages
- Integration with booking APIs
- Chat history persistence
- Multi-user support

