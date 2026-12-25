# GSTBridge

**A finance operations application for invoice review, GST checks, supplier reconciliation, and advance tracking.**

GSTBridge helps turn invoice documents and supplier spreadsheets into reviewable financial records. It combines a React interface, a FastAPI backend, deterministic Python rules, and PostgreSQL storage. An optional Gemini assistant answers a fixed set of questions using results from database-backed tools.

> **Built with an FDE mindset:** start with an operational workflow, handle real-world input formats, make exceptions understandable, and keep financial calculations traceable.

## What it does

- **Accepts finance files:** upload PDF invoices and CSV/XLSX statements or registers.
- **Extracts and reviews invoice fields:** parse text-based PDF invoices into drafts that a user can correct before saving.
- **Validates GST arithmetic:** flag missing amounts, total mismatches, CGST/SGST differences, mixed tax types, unusual rates, and invalid GSTIN formats.
- **Reconciles supplier records:** compare invoice identifiers and amounts; report matches, mismatches, duplicates, and records missing from either side with reasons.
- **Tracks supplier advances:** summarize received, adjusted, remaining, and invoiced amounts.
- **Answers supported questions:** route natural-language questions to a fixed set of six Python/SQL tools and show supporting records.
- **Summarizes activity:** view invoice, tax, reconciliation, and advance figures on the dashboard.

## Architecture

```text
Finance user
    |
    v
React + Vite frontend  -- REST/JSON -->  FastAPI routers
                                            |
                 +--------------------------+--------------------------+
                 |                          |                          |
                 v                          v                          v
        Document processing         Domain services             Assistant router
        - PDF text extraction       - GST validation            - Fixed tool selection
        - CSV/XLSX loading          - Invoice reconciliation    - Gemini phrasing (optional)
        - Field parsing             - Advance calculations              |
                 |                          |                         v
                 +--------------------------+                 Python/SQL tools
                                            |                          |
                                            v                          v
                                    PostgreSQL via SQLAlchemy <--------+
                                            |
                               Local uploads directory
```

### Main data flow

1. A user uploads a supported file. The API checks its extension and size, stores it with a generated filename, and records document metadata.
2. For a PDF invoice, the backend extracts embedded text and parses known labels into a draft invoice. The user reviews and can edit the fields before saving.
3. Python services run GST arithmetic checks and compare supplier register rows with statement rows. Reconciliation results include status, source row references, compared amounts, and an explanation.
4. SQLAlchemy stores invoice, document, advance, and reconciliation data in PostgreSQL.
5. For supported assistant questions, Gemini selects one of six fixed tools. Python and SQL calculate the answer and return evidence. Gemini only phrases the returned result; it does not calculate financial totals or process uploaded files.

### Engineering choices

- Financial checks and totals use deterministic Python and SQL logic rather than LLM-generated calculations.
- Extraction output remains editable so users can correct uncertain or incomplete parses.
- Exceptions include reasons and source references to support investigation and follow-up.
- Sample inputs include representative cases such as duplicate invoices, missing records, supplier-name variation, and amount mismatches.
- The project documents its current format assumptions and operational limitations instead of presenting a prototype as production-ready.

## Technology

| Area | Tools |
| --- | --- |
| Frontend | React, Vite, React Router, Tailwind CSS, Recharts |
| API | Python, FastAPI, Pydantic |
| Persistence | PostgreSQL, SQLAlchemy |
| File processing | PyMuPDF, Pandas, OpenPyXL |
| Optional assistant | Google Gemini via Google Gen AI SDK |
| Unit tests | pytest (`backend/tests`) |

## Run locally

### Requirements

- Python 3.12+
- Node.js 20+
- PostgreSQL
- Git

### 1. Clone the repository and create a database

```powershell
git clone https://github.com/its-ish/GSTBridge.git
cd GSTBridge
```

Create an empty PostgreSQL database:

```sql
CREATE DATABASE gstbridge;
```

### 2. Configure and start the backend

From the repository root:

```powershell
cd backend
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env` with your PostgreSQL credentials. A Gemini API key is optional; without it, the rest of the application remains available.

```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/gstbridge
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
```

Start the API from the `backend` directory:

```powershell
uvicorn app.main:app --reload
```

API base URL: `http://127.0.0.1:8000`  
Interactive API docs: `http://127.0.0.1:8000/docs`

### 3. Start the frontend

Open another terminal at the repository root:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The current frontend API client targets `http://127.0.0.1:8000`, and the backend allows the Vite origin shown above.

### 4. Try the sample workflow

All files in `sample_data/` are fictional. Upload a PDF invoice and review its extracted draft. Then upload `purchase_register.xlsx` and `supplier_statement.csv` together from the Reconciliation page. The sample data is designed to demonstrate matches, a duplicate, missing records, supplier-name variation, and an amount mismatch.

To regenerate sample files, run `python scripts\generate_samples.py` from `backend`.

## API overview

| Route | Purpose |
| --- | --- |
| `POST /documents/upload` | Upload a PDF, XLSX, or CSV file |
| `GET /documents` | List uploaded documents |
| `POST /documents/{id}/extract` | Create an invoice draft from a PDF |
| `GET /invoices` | List invoice records |
| `PUT /invoices/{id}` | Save reviewed invoice fields and return validation results |
| `GET /invoices/{id}/validate` | Run GST arithmetic validation |
| `POST /reconciliation/run` | Compare a purchase register and supplier statement |
| `GET /reconciliation/{run_id}` | Retrieve reconciliation results |
| `POST /advances` | Record an advance entry |
| `GET /advances/summary` | Summarize advances by supplier |
| `GET /dashboard` | Retrieve dashboard figures |
| `POST /assistant/ask` | Ask a supported question about stored records |

## Sample file format

The register and statement loader expects these columns:

```text
supplier, invoice_no, taxable, cgst, sgst, igst, total
```

Supplier names are normalized for case, punctuation, and common company suffixes. Invoice identifiers are normalized for punctuation and case. Matching is rule-based and does not use fuzzy similarity.

## Limitations

- PDF extraction reads embedded text and uses label-based parsing. Scanned PDFs need OCR; unfamiliar layouts may need manual correction.
- GST checks cover arithmetic and GSTIN format only. They do not verify legal compliance, registration status, applicable rates, or input tax credit eligibility.
- Reconciliation expects the columns listed above and does not merge suppliers using fuzzy matching.
- Advance outstanding amounts are simplified; adjustments are not linked to individual invoices.
- Files are stored locally. The schema uses SQLAlchemy `create_all`; migrations, authentication, and user-level data isolation are not implemented.
- The dashboard summarizes the latest reconciliation run.
- The assistant requires a Gemini API key and only supports its fixed tool set. Use fictional data when connecting an external model.

## Future improvements

- Add OCR and configurable extraction for scanned or unfamiliar invoice layouts.
- Add column mapping for customer-specific spreadsheets.
- Add authentication, user-scoped records, secure object storage, and deployment configuration.
- Introduce database migrations, integration coverage, and CI checks.
- Link advance adjustments to specific invoices and show reconciliation history.

## License

MIT. See [LICENSE](LICENSE).
