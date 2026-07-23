# Enterprise Banking ERP

A unified enterprise resource planning system for banking institutions, integrating:

- **Finance** — general ledger, accounts payable/receivable, budgeting, financial close
- **HR** — payroll, recruitment, employee records, performance management
- **Procurement** — vendor management, purchase orders, contract lifecycle
- **Compliance** — regulatory reporting, KYC/AML, audit trails, risk controls
- **Customer Operations** — onboarding, account servicing, case management
- **Treasury** — liquidity management, cash positioning, FX, investments
- **Lending** — loan origination, underwriting, servicing, collections
- **Reporting** — cross-module BI dashboards, regulatory filings, analytics

## Project Structure

```
Enterprise Banking ERP/
├── frontend/           # React/TypeScript client
│   └── src/
│       ├── components/ # UI components, one folder per module + common/
│       ├── pages/      # Route-level pages, one folder per module + dashboard/ + auth/
│       ├── layouts/    # App shell, nav, layout wrappers
│       ├── hooks/       # Shared React hooks
│       ├── services/    # API clients, one folder per module
│       ├── store/       # State management, one folder per module
│       ├── utils/        # Shared helpers
│       ├── types/        # Shared TS types
│       └── assets/       # Static assets
├── backend/             # FastAPI/Python service
│   ├── app/
│   │   ├── routers/     # HTTP endpoints, one folder per module + auth/
│   │   ├── models/       # ORM models, one folder per module + auth/
│   │   ├── schemas/      # Pydantic request/response schemas
│   │   ├── services/     # Business logic
│   │   ├── ai_agents/    # fraud_detection, credit_scoring, compliance_monitoring,
│   │   │                 # customer_insights, collections_optimization, treasury_forecasting
│   │   ├── database/      # DB session, connection, migrations glue
│   │   ├── middleware/    # Auth, logging, rate limiting
│   │   ├── core/           # Settings, config, security
│   │   └── utils/          # Shared helpers
│   ├── tests/               # One folder per module
│   ├── main.py               # App entrypoint
│   └── requirements.txt
├── docs/
│   ├── architecture/         # System design docs
│   ├── api/                  # API specs
│   ├── database/             # Schema/ERD docs
│   └── modules/              # One folder per business module
├── infra/
│   ├── docker/                # Dockerfiles, docker-compose
│   └── kubernetes/            # K8s manifests
└── .github/workflows/         # CI/CD pipelines
```

## Getting Started

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Status
This is a scaffold: folders and placeholders only, ready for implementation module by module.
