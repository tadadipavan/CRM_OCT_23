# FastAPI + React CRM Application

A full-stack CRM application for managing candidate resumes, emails, and recruitment workflows with Microsoft5. Candidate auto-created in database
6. Resume parsed with AI (extract name, skills, experience, etc.)
7. Case created with parsed data
8. Acknowledgment email sent to candidate
9. **Intake form link automatically sent via email with unique token**
10. Candidate completes intake form at provided URLh API integration and AI-powered resume parsing.

## 🎯 Features Implemented

### Backend (FastAPI)
- ✅ **Azure AD OAuth2** authentication with MSAL
- ✅ **Microsoft Graph API** integration for email sync
- ✅ **Background email polling** (every 60s via APScheduler)
- ✅ **Smart candidate creation** from resume emails
- ✅ **AI-powered resume parsing** (Groq/OpenAI)
- ✅ **Auto-acknowledgment emails** for resume submissions
- ✅ **Intake form system** with unique tokens
- ✅ **Async SQLAlchemy** with SQLite
- ✅ **Alembic migrations**

### Frontend (React + Vite)
- ✅ Dashboard with sidebar navigation
- ✅ Messages/Inbox page
- ✅ Candidates page
- ✅ Cases page
- ✅ TailwindCSS styling
- ✅ Auth UI with Microsoft login button
- ✅ 401 redirect handling with Axios interceptor
- ✅ React intake form page with full validation
- ✅ Session persistence with localStorage
- ✅ User context and authentication state management

## 🚀 Quick Start

### Prerequisites
- Python 3.9+
- Node.js 18+
- Azure AD app registration with delegated permissions

### 1. Setup Environment

**📘 For detailed Azure AD setup instructions, see [AZURE_SETUP_GUIDE.md](AZURE_SETUP_GUIDE.md)**

Copy and configure backend environment:
```bash
cp backend/.env.example backend/.env
# Edit backend/.env with your Azure AD credentials
```

Required Azure AD permissions (see setup guide for details):
- `User.Read` - Read user profile
- `Mail.Read` - Read emails
- `Mail.ReadWrite` - Modify emails (mark read/unread)
- `Mail.Send` - Send acknowledgment emails
- `offline_access` - Refresh tokens (automatic)

### 2. Start Application

**Option A: Using start script (recommended)**
```bash
chmod +x start_crm.sh
./start_crm.sh
```

**Option B: Manual start**
```bash
# Terminal 1 - Backend
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
uvicorn main:app --reload --port 8000

# Terminal 2 - Frontend
cd frontend
npm install
npm run dev
```

### 3. Access Application

- **Frontend**: http://localhost:5001
- **Backend API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs

### 4. Authenticate

1. Visit http://localhost:8000/auth/login
2. Sign in with your Microsoft account
3. Grant requested permissions
4. Return to frontend and refresh

## 📁 Project Structure

```
backend/
├── app/
│   ├── models/          # SQLAlchemy models
│   ├── routes/          # API endpoints
│   ├── services/        # Business logic (Graph, AI, resume parsing)
│   ├── config.py        # Environment configuration
│   └── database.py      # Async DB setup
├── jobs/
│   └── email_polling_job.py  # Background email sync
├── alembic/             # Database migrations
└── main.py              # FastAPI app entry

frontend/
├── src/
│   ├── pages/          # React pages (Dashboard, Messages, etc.)
│   ├── services/       # API client
│   └── App.jsx         # Main layout
└── vite.config.js      # Vite config with proxy
```

## 🔧 Configuration

### Environment Variables (backend/.env)

```bash
# Azure AD
AZURE_CLIENT_ID=your-client-id
AZURE_TENANT_ID=your-tenant-id
AZURE_CLIENT_SECRET=your-client-secret
AZURE_REDIRECT_URI=http://localhost:8000/auth/callback

# Email
MAILBOX_EMAIL=your-email@company.com
INBOX_SYNC_INTERVAL=60

# Database
DATABASE_URL=sqlite+aiosqlite:///./crm_database.db

# AI (choose one or both)
GROQ_API_KEY=your-groq-key
GROQ_MODEL=llama-3.1-8b-instant
OPENAI_API_KEY=your-openai-key
OPENAI_MODEL=gpt-3.5-turbo
```

## 📊 Data Flow

### Resume Email Processing
1. External candidate sends resume to `MAILBOX_EMAIL`
2. Background job fetches email via Graph API (every 60s)
3. Smart filtering:
   - ✅ Has non-inline PDF/DOCX attachment
   - ✅ Email is inbound to recruiter
   - ✅ Sender is external (not company domain)
4. Candidate auto-created in database
5. Resume parsed with AI (extract name, skills, experience, etc.)
6. Case created with parsed data
7. Acknowledgment email sent to candidate
8. Intake form link generated (pending: email delivery)

### Intake Form Flow
1. Admin sends intake form: `POST /api/intake/send?case_id=<id>`
2. Unique token generated and stored
3. Candidate fills form: `GET /api/intake/form?token=<token>`
4. Form submitted: `POST /api/intake/submit?token=<token>`
5. Data saved to `case.intake_data` JSON field

## 🔐 API Endpoints

### Authentication
- `GET /auth/login` - Redirect to Microsoft login
- `GET /auth/callback` - OAuth callback handler (redirects to frontend)
- `GET /auth/me` - Get current authenticated user info
- `GET /auth/logout` - Clear session

### Messages
- `GET /api/messages` - List messages (paginated, filterable)
- `GET /api/messages/{id}` - Get message details
- `POST /api/messages/{id}/summarize` - AI summary
- `POST /api/messages/{id}/suggest-replies` - AI reply suggestions
- `POST /api/messages/{id}/reply` - Send reply
- `PATCH /api/messages/{id}` - Update message

### Candidates
- `GET /api/candidates` - List candidates
- `GET /api/candidates/{id}` - Get candidate
- `POST /api/candidates` - Create candidate
- `PATCH /api/candidates/{id}` - Update candidate
- `GET /api/candidates/{id}/resume` - Download resume
- `GET /api/candidates/{id}/messages` - Candidate's messages

### Cases
- `GET /api/cases` - List cases
- `GET /api/cases/{id}` - Get case with parsed data
- `POST /api/cases` - Create case
- `PATCH /api/cases/{id}` - Update case
- `POST /api/cases/{id}/activities` - Add activity/note

### Intake Forms
- `POST /api/intake/send` - Generate and send intake form link
- `GET /api/intake/form?token=<token>` - Display form
- `POST /api/intake/submit?token=<token>` - Submit intake data

## 🚧 Pending Improvements

### High Priority
1. **Enhanced Azure AD Scopes** (✅ DONE):
   - Added `openid`, `profile`, `offline_access` to SCOPES
   - Re-consent required in Azure portal for reliable refresh tokens

2. **Production Deployment**:
   - Update intake form URL from localhost to production domain
   - Configure CORS for production frontend URL
   - Set up HTTPS/SSL certificates

### Nice to Have
- Attachment `contentBytes` fallback fetch (if missing in expanded response)
- Object storage migration (S3/Azure Blob) for resumes
- Richer AI parsing with validation
- Case activity timeline UI
- Message detail page with AI actions
- Resume preview/download in frontend
- Real-time notifications

## 🧪 Testing

### Test Email Sync
```bash
# After authenticating, check backend logs
tail -f /tmp/crm-backend.log

# Manually trigger sync (or wait 60s)
# Send a test email with resume attachment to MAILBOX_EMAIL
```

### Test Intake Form
```bash
# Create a test case
curl -X POST http://localhost:8000/api/intake/send?case_id=1

# Visit returned token URL
open "http://localhost:8000/api/intake/form?token=<your-token>"
```

## 📝 Database Schema

```sql
candidates: id, name, email, phone, title, location, resume_data (BLOB), source, ...
messages: id, candidate_id, sender, receiver, subject, body, direction, graph_id, attachments (JSON), ...
cases: id, candidate_email, status, parsed_skills (JSON), parsed_experience (JSON), intake_data (JSON), linkedin_url, ...
users: id, email, azure_id, access_token, refresh_token, token_expires_at, ...
```

## 🐛 Troubleshooting

### Backend won't start
```bash
# Check port 8000 is free
lsof -nP -iTCP:8000 -sTCP:LISTEN
# Kill if needed
pkill -9 -f "uvicorn.*main:app"
```

### Frontend 401 errors
- Visit http://localhost:8000/auth/login first
- Check Azure AD permissions are granted
- Verify .env credentials match Azure portal

### Email sync not working
- Ensure user has signed in at least once
- Check `MAILBOX_EMAIL` matches authenticated account
- Verify Graph API permissions in Azure portal
- Check backend logs for errors

### Alembic migration issues
```bash
cd backend
alembic upgrade head
# If needed, regenerate
alembic revision --autogenerate -m "update"
alembic upgrade head
```

## 📚 Tech Stack

**Backend:**
- FastAPI 0.104.1
- SQLAlchemy 2.0 (async)
- Alembic 1.12
- MSAL 1.25
- APScheduler 3.10
- OpenAI SDK (Groq/OpenAI)
- PyPDF2, python-docx

**Frontend:**
- React 18
- Vite 5
- React Router 6
- Axios
- TailwindCSS 3

**Infrastructure:**
- SQLite (dev) → PostgreSQL (prod recommended)
- Microsoft Graph API
- Azure AD OAuth2
- Groq AI (free tier) or OpenAI

## 🔒 Security Notes

**Important:** The `.env` file contains sensitive credentials:
- Never commit backend/.env to git (included in .gitignore)
- Rotate all keys if exposed
- Use environment-specific secrets in production
- Enable HTTPS in production
- Add rate limiting and input validation

## 📚 Additional Documentation

- **[AZURE_SETUP_GUIDE.md](AZURE_SETUP_GUIDE.md)** - Complete step-by-step Azure AD app registration & permissions
- **[GRAPH_API_REFERENCE.md](GRAPH_API_REFERENCE.md)** - Microsoft Graph API endpoints, examples & best practices
- **[OAUTH_FLOW_DIAGRAM.md](OAUTH_FLOW_DIAGRAM.md)** - Visual OAuth 2.0 authentication flow diagrams
- **[TEST_INSTRUCTIONS.md](TEST_INSTRUCTIONS.md)** - Testing procedures and verification steps

## 📄 License

This project is for internal use. Modify as needed.

---

**Status:** ✅ Backend running | ✅ Frontend running | ✅ Auth UI complete | ✅ Intake form email delivery | 🚀 Ready for production deployment
# Backupcrm
