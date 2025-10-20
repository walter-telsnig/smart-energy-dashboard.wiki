# 🧱 Database Layer: SQLAlchemy & Alembic
[← Back to Project Overview](Home)

---

## 1️⃣ SQLAlchemy — ORM and Database Toolkit

**SQLAlchemy** is the core database engine in many Python web applications (including FastAPI).  
It provides two main components: **Core** and **ORM**.

---

### 🧩 SQLAlchemy Core (Low-Level Toolkit)

The **Core** lets you build SQL queries in a Pythonic way.

```python
from sqlalchemy import create_engine, text

engine = create_engine("postgresql+psycopg2://user:password@localhost/mydb")

with engine.connect() as conn:
    result = conn.execute(text("SELECT * FROM accounts"))
    for row in result:
        print(row)
```

✅ Great for fine-grained SQL control  
❌ More verbose than using the ORM

---

### 🏗️ SQLAlchemy ORM (Object-Relational Mapper)

The **ORM** maps Python classes → database tables.

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Account(Base):
    __tablename__ = "accounts"
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(unique=True)
```

Now you can work with database data through Python objects:

```python
from sqlalchemy.orm import Session

with Session(engine) as session:
    new_account = Account(username="walter")
    session.add(new_account)
    session.commit()
```

✅ Clean, high-level API  
✅ Integrates perfectly with FastAPI dependency injection  
✅ Works seamlessly with Alembic for migrations

---

## 2️⃣ Alembic — Schema Migration Tool

**Alembic** is a companion to SQLAlchemy.  
It tracks **schema changes** over time — think of it as *Git for your database*.

---

### ⚙️ How Alembic Works

1. You define or update SQLAlchemy models.  
2. Alembic detects the changes and creates a **migration script**.  
3. You apply the migration to your database — safely and versioned.

---

### 🧩 Example Workflow

#### Step 1 — Initialize Alembic

```bash
alembic init alembic
```

Creates:

```
alembic.ini
alembic/
    env.py
    versions/
```

---

#### Step 2 — Create a Migration

```bash
alembic revision --autogenerate -m "create accounts table"
```

Alembic compares your models with the DB and generates a script under `alembic/versions/`.

Example:

```python
def upgrade() -> None:
    op.create_table(
        'accounts',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('username', sa.String, nullable=False),
    )

def downgrade() -> None:
    op.drop_table('accounts')
```

---

#### Step 3 — Apply Migrations

```bash
alembic upgrade head
```

✅ Keeps dev and prod schemas consistent  
✅ Allows rollback (`downgrade`) if necessary  
✅ Perfect for CI/CD and Docker workflows

---

## 3️⃣ How It Fits Into *Smart Energy Dashboard*

```
infra/migrations/       ← Alembic versions folder
infra/accounts/         ← SQLAlchemy models + repositories
app/api/v1/accounts.py  ← FastAPI routes using the ORM
```

👉 Typical workflow:

1. Define models in `modules/accounts/models.py`  
2. Run Alembic autogenerate  
3. Apply migrations to your Postgres container  
4. Use ORM in FastAPI endpoints for CRUD operations

---

## 4️⃣ Design Principles Applied

| Principle | Explanation |
|------------|--------------|
| **SRP (Single Responsibility Principle)** | SQLAlchemy handles persistence; Alembic handles schema evolution. |
| **Separation of Concerns** | Database logic lives in `infra/`, isolated from API/business logic. |
| **DRY (Don’t Repeat Yourself)** | Autogeneration removes the need to hand-write SQL repeatedly. |
| **Maintainability & Evolvability** | Versioned migrations make future schema updates safe and traceable. |

---

## 5️⃣ Common Alembic Commands

| Action | Command |
|--------|----------|
| Create migration | `alembic revision --autogenerate -m "msg"` |
| Apply migrations | `alembic upgrade head` |
| Revert last migration | `alembic downgrade -1` |
| Show current version | `alembic current` |
| View history | `alembic history --verbose` |

---

## 6️⃣ Quick Summary

- **SQLAlchemy** → defines and manages your data models  
- **Alembic** → evolves your database schema safely  
- Both are essential for a clean, maintainable, and scalable backend architecture  

---

### 🚀 Next Step
👉 [Integrate Alembic into FastAPI + Docker](#)  
(*link this once your “DevOps Slice” or Milestone 3 page exists*)

---

*Last updated: 2025-10-20*  
*Author: Walter Telsnig / Smart Energy Dashboard Team*
