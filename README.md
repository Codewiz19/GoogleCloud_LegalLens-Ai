# Frontend - Legal Document Analysis Application

React-based frontend for the Legal Document Analysis application.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm, yarn, or bun

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:5173`

## ⚙️ Configuration

### API Configuration

The API base URL is configured in `src/lib/api.ts`:

```typescript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || "http://localhost:8000";
```

### Environment Variables

Create a `.env` file in the `Frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:8000
```

For production:
```env
VITE_API_BASE_URL=https://your-backend-url.com
```

## 📁 Project Structure

```
Frontend/
├── src/
│   ├── pages/              # Main application pages
│   │   ├── Upload.tsx      # Document upload page
│   │   ├── Dashboard.tsx   # Overview dashboard
│   │   ├── RiskAnalysis.tsx # Risk analysis with highlighting
│   │   ├── ChatBot.tsx     # Chat interface
│   │   ├── DocumentSummary.tsx # Document summary view
│   │   └── Export.tsx      # Export functionality
│   ├── components/         # Reusable UI components
│   │   ├── ui/            # Shadcn UI components
│   │   ├── dashboard/     # Dashboard-specific components
│   │   └── layout/        # Layout components
│   ├── lib/
│   │   ├── api.ts         # API endpoint configuration
│   │   ├── documentCache.ts # Local storage cache
│   │   └── utils.ts       # Utility functions
│   └── App.tsx            # Main app component
├── public/                # Static assets
└── package.json          # Dependencies
```

## 🔌 API Integration

### API Endpoints (defined in `src/lib/api.ts`)

```typescript
export const API = {
  upload: `${API_BASE_URL}/upload`,
  summarize: `${API_BASE_URL}/summarize`,
  risks: `${API_BASE_URL}/risks`,
  chat: `${API_BASE_URL}/chat`,
  getDocument: (docId: string) => `${API_BASE_URL}/document/${docId}`,
  debugRag: (docId: string) => `${API_BASE_URL}/debug_rag/${docId}`,
  lawyerQuestions: `${API_BASE_URL}/lawyer-questions`,
};
```

### Usage Example

```typescript
import API from "@/lib/api";

// Upload document
const formData = new FormData();
formData.append('file', file);
const response = await fetch(API.upload, {
  method: 'POST',
  body: formData
});

// Get document data
const docResponse = await fetch(API.getDocument(docId));
const data = await docResponse.json();
```

## 🎨 Features

### 1. Document Upload
- Drag-and-drop interface
- File validation
- Progress tracking

### 2. Dashboard
- Document summary display
- Risk overview
- Quick navigation

### 3. Risk Analysis
- Filtered risk display (Medium/High only)
- Real explanations (no generic content)
- Document highlighting
- Page navigation

### 4. Chat Interface
- Query document content
- Context-aware responses
- Message history

### 5. Export
- Export analysis results
- Multiple format support

## 🛠️ Development

### Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

### Tech Stack

- **React 18.3** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Shadcn UI** - Component library
- **React Router** - Routing
- **Framer Motion** - Animations

## 🌐 Deployment

### Build for Production

```bash
npm run build
```

Output will be in the `dist/` directory.

### Deploy to Vercel

```bash
vercel --prod
```

### Deploy to Netlify

```bash
netlify deploy --prod --dir=dist
```

### Environment Variables for Production

Set `VITE_API_BASE_URL` in your deployment platform's environment variables.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🐛 Troubleshooting

### API Connection Issues
1. Check `VITE_API_BASE_URL` in `.env`
2. Verify backend server is running
3. Check CORS configuration on backend

### Build Errors
1. Clear `node_modules` and reinstall
2. Check Node.js version (18+)
3. Verify all dependencies are installed

### Development Server Issues
1. Check port 5173 is available
2. Try clearing Vite cache: `rm -rf node_modules/.vite`

## 📄 License

[Add license information]



# Backend - Legal Document Analysis API

FastAPI backend for the Legal Document Analysis application with Google Cloud Vertex AI integration.

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Google Cloud Account
- Service Account with permissions

### Installation

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Setup

Create a `.env` file:

```env
GCP_CREDENTIALS=path/to/service-account.json
STAGING_BUCKET=gs://your-bucket-name
PROJECT_ID=your-project-id
LOCATION=asia-south2
```

### Run Server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Server will be available at `http://localhost:8000`

## 📡 API Endpoints

### POST /upload
Upload a PDF document for analysis.

**Request:**
- `file`: PDF file (multipart/form-data)

**Response:**
```json
{
  "doc_id": "uuid",
  "gs_path": "gs://bucket/path",
  "message": "Uploaded and extracted text.",
  "corpus_name": "legal_doc_abc123"
}
```

### POST /summarize
Generate document summary.

**Request:**
```json
{
  "doc_id": "uuid",
  "display_name": "optional-name"
}
```

**Response:**
```json
{
  "doc_id": "uuid",
  "summary": "Document summary...",
  "fallback": false
}
```

### POST /risks
Analyze document for risks.

**Request:**
```json
{
  "doc_id": "uuid"
}
```

**Response:**
```json
{
  "doc_id": "uuid",
  "risks": [
    {
      "id": "risk-0-123",
      "short_risk": "Risk title",
      "explanation": "Detailed explanation",
      "recommendations": ["Action 1", "Action 2"],
      "severity_level": "High",
      "severity_score": 75,
      "page_number": 1,
      "page_text": "Full page text",
      "highlight_start": 100,
      "highlight_end": 250
    }
  ]
}
```

### POST /chat
Chat with document using RAG.

**Request:**
```json
{
  "doc_id": "uuid",
  "messages": [
    {"role": "user", "content": "Question"}
  ]
}
```

### GET /document/{doc_id}
Get stored document data.

**Response:**
```json
{
  "doc_id": "uuid",
  "status": "complete",
  "summary": "...",
  "risks": [...]
}
```

### POST /lawyer-questions
Generate questions for lawyers.

**Request:**
```json
{
  "doc_id": "uuid"
}
```

**Response:**
```json
{
  "doc_id": "uuid",
  "questions": ["Question 1", "Question 2"],
  "count": 2
}
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GCP_CREDENTIALS` | Path to service account JSON | Yes* |
| `GOOGLE_APPLICATION_CREDENTIALS` | Alternative credential path | Yes* |
| `STAGING_BUCKET` | GCS bucket URL | Yes |
| `PROJECT_ID` | GCP Project ID | Optional |
| `LOCATION` | GCP Region | Optional |

*At least one credential variable required

### Required GCP Permissions

Service account needs:
- Vertex AI User
- Storage Object Admin
- Storage Object Creator

## 📁 Project Structure

```
backend/
├── main.py              # FastAPI app and endpoints
├── rag_service.py       # Vertex AI RAG integration
├── pdf_utils.py         # PDF text extraction
├── gcs_utils.py         # GCS file operations
├── prompts.py           # LLM prompt templates
├── requirements.txt     # Python dependencies
└── .env                 # Environment variables
```

## 🛠️ Development

### Dependencies

- **FastAPI** - Web framework
- **uvicorn** - ASGI server
- **google-cloud-aiplatform** - Vertex AI SDK
- **google-cloud-storage** - GCS SDK
- **PyMuPDF** - PDF processing

### Running Tests

```bash
# If tests exist
pytest
```

### API Documentation

Once server is running, visit:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 🚢 Deployment

### Google Cloud Run

```bash
# Build and deploy
gcloud run deploy legal-backend \
  --source . \
  --platform managed \
  --region asia-south2 \
  --allow-unauthenticated \
  --set-env-vars STAGING_BUCKET=gs://your-bucket,GCP_CREDENTIALS=...
```

### Docker

```bash
docker build -t legal-backend .
docker run -p 8000:8000 legal-backend
```

## 🔍 Risk Detection

The system uses rule-based pattern matching with LLM elaboration:

1. **Pattern Matching**: Regex patterns for common risk types
2. **Context Expansion**: Expands matches to full clauses/sentences
3. **LLM Elaboration**: Adds explanations and recommendations
4. **Filtering**: Removes generic content, validates quality

### Risk Types Detected

- Indemnity clauses
- Penalties / liquidated damages
- Governing law / jurisdiction
- Termination rights
- Warranties
- Liability limitations
- Confidentiality clauses
- Assignment restrictions
- Notice periods
- Automatic renewals

## 🐛 Troubleshooting

### Vertex AI Errors
- Verify API is enabled in GCP
- Check service account permissions
- Verify project ID and location

### Storage Errors
- Check bucket exists and is accessible
- Verify bucket URL format (gs://bucket-name)
- Check service account has storage permissions

### PDF Processing Errors
- Verify PyMuPDF is installed
- Check PDF file is not corrupted
- Ensure file size is reasonable

## 📄 License

[Add license information]
