# 🧱 Database Layer: SQLAlchemy & Alembic
[← Back to Project Overview](Home)

---

## 1️⃣ SQLAlchemy — ORM and Database Toolkit

**SQLAlchemy** is the core database engine in many Python web applications (including FastAPI).  
It provides two main components:

<details>
<summary>🧩 SQLAlchemy Core (Low-Level Toolkit)</summary>

The **Core** lets you build SQL queries in a Pythonic way.

```python
from sqlalchemy import create_engine, text

engine = create_engine("postgresql+psycopg2://user:password@localhost/mydb")

with engine.connect() as conn:
    result = conn.execute(text("SELECT * FROM accounts"))
    for row in result:
        print(row)
