flatz-backend/
├─ app/
│  ├─ main.py              # FastAPI app + routes
│  ├─ db.py                # async DB + tables
│  ├─ models.py            # Pydantic + SQL models
│  ├─ crud.py              # DB access functions (async)
│  ├─ ai_client.py         # OpenAI integration + fallback
│  └─ utils.py             # helpers (score calc, decay)
├─ requirements.txt
├─ README.md
└─ .env                   # (for API keys, optional)
