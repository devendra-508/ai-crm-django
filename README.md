# AI CRM

A full-stack, AI-powered Customer Relationship Management (CRM) & Inventory Operations platform built with **Django**, **Django REST Framework**, **Django Channels**, **React**, and **Google Gemini**.

---

## Key Features

- **Analytics Dashboard**: Real-time overview of sales, revenue trends, inventory health, and customer activity with interactive charts.
- **Customer Management**: Track customer profiles, contact details, and purchase history.
- **Product & Stock Control**: Manage product catalogs, monitor stock levels, and receive low-stock alerts.
- **Purchase Tracking**: Record and manage purchase orders, line items, and supplier/customer transactions.
- **Reports**: Generate operational and financial summaries across sales, products, and stock.
- **AI Business Insights**: Powered by Google Gemini (`google-genai`) to analyze CRM data and surface actionable recommendations.
- **Real-Time Notifications**: WebSocket-driven live alerts via Django Channels and Redis.
- **Global Search**: Unified search across customers, products, and purchases.
- **JWT Authentication**: Secure stateless authentication with access/refresh token rotation and blacklisting.

---

## Tech Stack

### Backend
- **Framework**: Django 6, Django REST Framework
- **Real-Time**: Django Channels, Daphne (ASGI), Redis
- **Authentication**: SimpleJWT (`djangorestframework-simplejwt`)
- **Database**: MySQL (`mysqlclient`)
- **AI Integration**: Google GenAI SDK (`google-genai`)

### Frontend
- **Framework**: React 19, Vite
- **Styling**: Tailwind CSS v4
- **Routing**: React Router v7
- **Charts & Icons**: Recharts, Lucide React
- **HTTP Client**: Axios

---

## Architecture Overview

```text
ai-crm-django/
├── config/          # Core project configuration & ASGI/URL routing
├── accounts/        # Authentication & user management
├── customers/       # Customer records & endpoints
├── products/        # Product catalog management
├── stock/           # Inventory tracking & stock updates
├── purchases/       # Purchase orders & transaction history
├── reports/         # Reporting & data aggregation
├── dashboard/       # Dashboard metrics & KPIs
├── ai_insights/     # Gemini AI integration for insights
├── notifications/   # Real-time WebSocket & REST notifications
├── search_api/      # Global search across modules
└── frontend/        # React + Vite single-page application
```

---

## Getting Started

### Prerequisites

- Python 3.13+
- Node.js 20+
- MySQL
- Redis

### 1. Backend Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables in a `.env` file at the project root (using your own local/service credentials):
   ```env
   SECRET_KEY=your-secret-key
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1

   # Database
   DB_NAME=your_db_name
   DB_USER=your_db_user
   DB_PASSWORD=your_db_password
   DB_HOST=localhost
   DB_PORT=3306

   # Redis
   REDIS_URL=redis://127.0.0.1:6379/0

   # Google Gemini AI
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. Apply database migrations and start the ASGI server:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   daphne -b 0.0.0.0 -p 8000 config.asgi:application
   ```

### 2. Frontend Setup

1. Navigate to the `frontend` directory and install dependencies:
   ```bash
   cd frontend
   npm install
   ```

2. Configure your frontend API base URL in `frontend/.env` as needed, then start the development server:
   ```bash
   npm run dev
   ```

3. Build for production:
   ```bash
   npm run build
   ```

---

## Docker

A `Dockerfile` is included for containerized backend deployment with Daphne on port `8000`:

```bash
docker build -t ai-crm-backend .
docker run -p 8000:8000 --env-file .env ai-crm-backend
```

---

## API Modules

| Prefix | Purpose |
| --- | --- |
| `/api/auth/` | Authentication (login, token refresh, user profile) |
| `/api/dashboard/` | Dashboard KPIs and summary metrics |
| `/api/customers/` | Customer CRUD operations |
| `/api/products/` | Product catalog management |
| `/api/stock/` | Stock levels and inventory adjustments |
| `/api/purchases/` | Purchase records and order management |
| `/api/reports/` | Sales and inventory reports |
| `/api/ai-insights/` | AI-generated business insights |
| `/api/notifications/` | Notification management & WebSocket alerts |
| `/api/search/` | Global search |
