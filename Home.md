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

✅ Great for fine-grained SQL control
❌ More verbose than using the ORM

</details> <details> <summary>🏗️ SQLAlchemy ORM (Object-Relational Mapper)</summary>

The ORM maps Python classes → database tables.

from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Account(Base):
    __tablename__ = "accounts"
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(unique=True)

Now you can work with database data through Python objects:

from sqlalchemy.orm import Session

with Session(engine) as session:
    new_account = Account(username="walter")
    session.add(new_account)
    session.commit()

✅ Clean, high-level API
✅ Integrates perfectly with FastAPI dependency injection
✅ Works seamlessly with Alembic for migrations

</details>

2️⃣ Alembic — Schema Migration Tool

Alembic is a companion to SQLAlchemy.
It tracks schema changes over time — think of it as Git for your database.

⚙️ How Alembic Works

You define or update SQLAlchemy models.

Alembic detects the changes and creates a migration script.

You apply the migration to your database — safely and versioned.

🧩 Example Workflow
Step 1 — Initialize Alembic

alembic init alembic

Creates:

alembic.ini
alembic/
    env.py
    versions/

Step 2 — Create a Migration

alembic revision --autogenerate -m "create accounts table"

Alembic compares your models with the DB and generates a script under alembic/versions/.

Example:

def upgrade() -> None:
    op.create_table(
        'accounts',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('username', sa.String, nullable=False),
    )

def downgrade() -> None:
    op.drop_table('accounts')

Step 3 — Apply Migrations

alembic upgrade head

✅ Keeps dev and prod schemas consistent
✅ Allows rollback (downgrade) if necessary
✅ Perfect for CI/CD and Docker workflows

3️⃣ How It Fits Into Smart Energy Dashboard

infra/migrations/       ← Alembic versions folder
infra/accounts/         ← SQLAlchemy models + repositories
app/api/v1/accounts.py  ← FastAPI routes using the ORM

👉 Typical workflow:

Define models in modules/accounts/models.py

Run Alembic autogenerate

Apply migrations to your Postgres container

Use ORM in FastAPI endpoints for CRUD operations

<html>
<body>
<!--StartFragment--><h2 data-start="3439" data-end="3471">4️⃣ Design Principles Applied</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Principle | Explanation
-- | --
SRP (Single Responsibility Principle) | SQLAlchemy handles persistence; Alembic handles schema evolution.
Separation of Concerns | Database logic lives in infra/, isolated from API/business logic.
DRY (Don’t Repeat Yourself) | Autogeneration removes the need to hand-write SQL repeatedly.
Maintainability & Evolvability | Versioned migrations make future schema updates safe and traceable.

</div></div><!--EndFragment-->
</body>
</html>






