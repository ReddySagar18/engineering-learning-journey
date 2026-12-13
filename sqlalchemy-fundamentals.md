# Understanding SQLAlchemy Fundamentals

## 1. What is SQLAlchemy?

SQLAlchemy is a Python SQL toolkit and Object Relational Mapper (ORM).

It allows Python applications to interact with relational databases such as PostgreSQL.

Instead of manually writing SQL queries for every database operation, developers can use SQLAlchemy ORM to work with database records through Python classes and objects.

## 2. What is ORM?

ORM stands for Object Relational Mapping.

It connects two different programming concepts:

- Object-oriented programming (Python classes and objects).
- Relational databases (tables, rows and columns).

For example, my PostgreSQL database contains an `employees` table.

SQLAlchemy maps this table to a Python class called `Employee`.

This allows the application to interact with employee records using Python objects.

## 3. What is a Model?

A model is a Python class that represents a database table when using SQLAlchemy ORM.

Example:

```python
class Employee(Base):
    __tablename__ = "employees"

    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String, unique=True)
```

Understanding the example:

- `Employee` is the Python model class.
- `__tablename__` specifies the database table name.
- `id`, `name`, and `email` represent table columns.
- `primary_key=True` identifies the primary key.
- `unique=True` creates a uniqueness constraint for the email column.

The model defines how the Python application maps to the database table.

## 4. What is a Database Session?

A SQLAlchemy session manages interactions between the Python application and the database.

It is used to perform database operations such as:

- Executing queries.
- Adding new records.
- Updating existing records.
- Deleting records.
- Committing transactions.
- Rolling back transactions when necessary.

Example:

```python
employee = Employee(
    name="Sagar",
    email="sagar@example.com"
)

db.add(employee)
db.commit()
db.refresh(employee)
```

Understanding the operations:

- `Employee()` creates a Python object.
- `db.add(employee)` adds the object to the session.
- `db.commit()` commits the transaction to the database.
- `db.refresh(employee)` reloads the object with the latest database values.

Adding an object to a session does not permanently save it. The transaction must be committed.

## 5. What is a Relationship?

A relationship connects related tables in a relational database.

My HRMS contains several examples:

### One-to-Many Relationship

One department can have multiple employees, but each employee belongs to one department in the current design.

Example:

Department → Employees

### Many-to-Many Relationship

An employee can work on multiple projects, and a project can have multiple employees.

My HRMS uses an intermediate table called `employee_projects` to represent this relationship.

SQLAlchemy provides `relationship()` to work with related objects conveniently.

The actual database relationship is maintained using foreign keys and constraints.

## 6. What is a Database Migration?

A database migration is a controlled way to modify the database schema over time.

Examples:

- Adding a new column.
- Creating a new table.
- Changing a column type.
- Adding a foreign key.
- Modifying database constraints.

My HRMS uses Alembic to manage database migrations.

SQLAlchemy models define the application's database structure, while Alembic helps apply and track schema changes.

## 7. Practical Connection to My HRMS

My HRMS uses SQLAlchemy to interact with PostgreSQL.

The backend contains models representing entities such as:

- Employees
- Departments
- Teams
- Projects
- Assets

When an API endpoint needs to access database records, it receives a database session and performs the required operations through SQLAlchemy.

This separates database interaction from the frontend and allows the backend to manage application data through Python code.

## 8. What I Learned

- SQLAlchemy is a Python SQL toolkit and ORM.
- ORM stands for Object Relational Mapping.
- ORM maps Python classes to relational database tables.
- Models represent database tables.
- Database sessions manage interactions with the database.
- Commit saves transaction changes to the database.
- Relationships connect related database tables.
- Foreign keys help maintain relationships between tables.
- Alembic manages database schema migrations.
