# FP&A Platform (MIT License)

Modern financial planning & analysis backend using FastAPI + PostgreSQL.

## Quick Start

1. **Run Postgres** (Docker recommended; default user/pw: postgres/postgres db: fpa_db)
2. **Install deps:** `pip install -r requirements.txt`
3. **Create DB tables:**  
   ```
   python
   from app.db.models import Base
   from app.db.session import engine
   Base.metadata.create_all(bind=engine)
   ```
4. **Serve app:**  
   ```
   uvicorn app.main:app --reload
   ```
5. **Test endpoints:**  
   - [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) (Swagger UI)