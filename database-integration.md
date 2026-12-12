# Understanding Database Integration

## 1. What is Database Integration?

Database integration is the process of connecting an application to a database so that it can store, retrieve, update and delete information.

In my HRMS application, FastAPI communicates with PostgreSQL through SQLAlchemy.

This allows the backend to perform database operations whenever required.

## 2. How Does Database Integration Work?

My HRMS application uses the following architecture:

1. React handles the user interface.
2. FastAPI receives HTTP requests and executes backend logic.
3. SQLAlchemy provides the interface for interacting with the database.
4. PostgreSQL stores and retrieves application data.

The backend communicates with PostgreSQL through SQLAlchemy rather than allowing the React frontend to access the database directly.

## 3. What is SQLAlchemy?

SQLAlchemy is a Python SQL toolkit and Object Relational Mapper (ORM).

An ORM allows developers to interact with database records using Python objects instead of manually writing SQL queries for every operation.

For example, the following SQL query retrieves all employee records:

```sql
SELECT * FROM employees;
```

The equivalent SQLAlchemy ORM operation is:

```python
employees = db.query(Employee).all()
```

Understanding the example:

- `db` represents the database session.
- `Employee` represents the SQLAlchemy model mapped to the employee table.
- `.all()` retrieves all matching records.

SQLAlchemy translates ORM operations into SQL statements that are executed against the database.

## 4. What is a Database Session?

A database session represents a unit of interaction between an application and the database.

It is used to:

- Execute database queries.
- Add new records.
- Update existing records.
- Delete records.
- Commit transactions.
- Roll back transactions when necessary.

In FastAPI, database sessions can be provided to route functions using dependency injection.

Example:

```python
db: Session = Depends(get_db)
```

Here, `Depends(get_db)` provides the database session required by the route.

The session should be properly closed after its use.

## 5. What is CRUD?

CRUD represents the four basic operations performed on stored data.

| Operation | Meaning | HRMS Example |
|---|---|---|
| Create | Add new data | Register an employee |
| Read | Retrieve existing data | View employee details |
| Update | Modify existing data | Update employee information |
| Delete | Remove data | Delete a record where permitted |

These operations form the foundation of most database-driven applications.

## 6. Practical Connection to My HRMS

My HRMS uses PostgreSQL as its relational database and SQLAlchemy to interact with it.

For example, when HR requests the employee list:

1. React sends an HTTP request.
2. FastAPI receives the request.
3. The backend obtains a database session.
4. SQLAlchemy executes the required database query.
5. PostgreSQL processes the query and returns the matching records.
6. The backend prepares an HTTP response and sends it to React.

This demonstrates how the frontend, backend, ORM and database work together.

## 7. What I Learned

- Database integration connects an application with a database.
- PostgreSQL is used to store application data in my HRMS.
- SQLAlchemy is a Python SQL toolkit and ORM.
- ORM allows developers to interact with database records using Python objects.
- A database session manages interactions with the database.
- CRUD represents Create, Read, Update and Delete.
- FastAPI uses database dependencies to provide sessions to route functions.
- The backend acts as the communication layer between the frontend and database.
