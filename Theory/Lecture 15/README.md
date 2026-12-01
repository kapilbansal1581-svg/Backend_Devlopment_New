# Lecture 15: Data Modeling and Validation

This folder demonstrates relational data modeling with SQLAlchemy and FastAPI, CRUD operations in SQLite, Pydantic request validation, and Mongoose schema validation.

## Contents

~~~text
Lecture 15/
├── database.py
├── models.py
├── schemas.py
├── crud.py
├── main.py
├── demo_crud.py
├── data_modeling.md
├── requirements.txt
├── pytest.ini
├── tests/
│   └── test_api.py
└── mongoose/
    ├── package.json
    ├── package-lock.json
    ├── models/
    │   ├── student.js
    │   └── post.js
    └── validate_schemas.js
~~~

## Python Setup

The Python dependencies are pinned in requirements.txt. Python 3.9.6 was used for verification.

~~~bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
~~~

Start the FastAPI app from this folder:

~~~bash
uvicorn main:app --reload
~~~

By default, SQLAlchemy stores data in student_management.db in the current folder. Set DATABASE_URL to use a different SQLAlchemy-compatible database URL.

## Student Management Model

The SQLAlchemy models are Department, Student, Course, and Enrollment:

- Department has many Students and Courses.
- Student belongs to a Department.
- Student and Course are related many-to-many through Enrollment.
- Enrollment stores term and optional grade.

The database includes primary keys, foreign keys, unique email/course/dept values, a unique student-course pair, and check constraints for branches, ages, credits, and grades. Pydantic request schemas validate names, email format, age, branch, IDs, credits, and grades before database operations.

## API Routes

Run the server, then use the interactive docs at http://127.0.0.1:8000/docs.

| Method | Route | Purpose |
|---|---|---|
| GET | /departments | Read departments |
| GET | /courses | Read courses |
| POST | /students | Create a student |
| GET | /students | List students with department and enrollment data |
| GET | /students/{student_id} | Read one student |
| PATCH | /students/{student_id}/branch | Update a student's branch |
| DELETE | /students/{student_id} | Delete a student and related enrollment rows |
| POST | /enrollments | Enroll a student in a course |

A student request has this shape:

~~~json
{
  "name": "Aarav Sharma",
  "email": "aarav@example.com",
  "age": 20,
  "branch": "CSE",
  "department_id": 1
}
~~~

## CRUD Demonstration

Run the repeatable demonstration:

~~~bash
python demo_crud.py
~~~

It creates or reuses a Computer Science department and a CS101 course, creates a student and enrollment, reads the student list, changes the student's branch from CSE to IT, deletes the student, and verifies that the enrollment is also deleted.

The verified output showed one student after creation, the updated IT branch, enrollment rows changing from 1 to 0 after deletion, and an empty student list afterward. The department and course remain in the demonstration database.

## Tests

Run the API and database tests:

~~~bash
pytest -q
~~~

The tests use an isolated in-memory SQLite database and cover:

- Student create/read/list/update/delete.
- Pydantic rejection of invalid email, age, branch, and name values.
- Duplicate email and duplicate enrollment handling.
- Student-department-course-enrollment relationships.
- Missing department and student responses.

The verified Python suite result was 10 passed.

## Mongoose ODM Exercise

The Mongoose examples are in mongoose/. They do not connect to a MongoDB server; the exercise tests schema validation locally.

Node.js 20.19 or newer is required by the pinned Mongoose version. From the mongoose folder:

~~~bash
npm ci
npm test
npm audit --omit=dev
~~~

Student schema rules include required name/email/branch/age, email format, unique email index, branch enum, and age bounds of 16 through 100. The Post schema references a Student author and embeds validated Comment documents.

The verified Mongoose validation script passed. The production dependency audit reported zero vulnerabilities. The unique email rule is declared as a database index; actual duplicate-key enforcement requires a connected MongoDB database and index creation.

## Data Modeling Notes

data_modeling.md documents conceptual, logical, and physical modeling and maps e-commerce requirements to Customer, Order, Product, Category, and OrderItem concepts.

## How to Make It (Step by Step)

1. In `Theory/Lecture 15/`, configure `database.py` (SQLAlchemy engine, `SessionLocal`, `Base`) and `models.py` (`Department`, `Student`, `Course`, `Enrollment` with foreign keys, unique rules, and check constraints).
2. Create `schemas.py` with Pydantic request/response models and field validators (email, age bounds, branch values, credits, grades).
3. Implement database operations in `crud.py`, FastAPI endpoints in `main.py`, and repeatable scripted flows in `demo_crud.py`.
4. Add unit/API tests in `tests/test_api.py` and `pytest.ini`, plus Mongoose schema validation examples in `mongoose/models/` and `mongoose/validate_schemas.js`.

## How to Do / Run It (Step by Step)

1. Set up Python dependencies and run the FastAPI app:
   ```bash
   cd "Theory/Lecture 15"
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   python demo_crud.py
   pytest -q
   uvicorn main:app --reload
   ```
2. Open `http://127.0.0.1:8000/docs` to test endpoints via Swagger UI.
3. To run the Mongoose schema validation demo:
   ```bash
   cd mongoose
   npm ci
   npm test
   ```

## Code Snippet

Excerpt from `models.py` defining the `Student` SQLAlchemy model and database constraints:

~~~python
class Student(Base):
    __tablename__ = "students"
    __table_args__ = (
        CheckConstraint("branch IN ('CSE', 'ECE', 'IT', 'ME', 'CE')", name="check_student_branch"),
        CheckConstraint("age >= 16 AND age <= 100", name="check_student_age"),
    )

    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(254), nullable=False, unique=True, index=True)
    age = Column(Integer, nullable=False)
    branch = Column(String(3), nullable=False)
    department_id = Column(Integer, ForeignKey("departments.id", ondelete="CASCADE"), nullable=False)
~~~


