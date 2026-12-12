# FastAPI Fundamentals

## 1. What is FastAPI?

FastAPI is a modern Python web framework used to build APIs.

It helps developers create backend applications that handle HTTP requests, process data and return responses.

In my HRMS prototype, FastAPI acts as the backend framework between the React frontend and PostgreSQL database.

Some important features of FastAPI include:

- API routing
- Request and response handling
- Data validation
- Dependency injection
- Automatic API documentation

## 2. What is a Framework?

A framework is a collection of tools, libraries and predefined structures that helps developers build applications.

Instead of implementing everything from scratch, developers use the features provided by a framework.

For example, FastAPI provides built-in facilities for routing, request handling and data validation.

## 3. What is Routing?

Routing is the process of directing an incoming request to the appropriate function based on its URL path and HTTP method.

Example:

```python
@router.get("/")
def get_employees():
    return {"message": "Employees retrieved"}
```

Here:

- `@router.get("/")` registers a GET route.
- `/` represents the route path relative to the router.
- `get_employees()` is the function executed when the request matches the route.

The complete URL also depends on the router prefix and application configuration.

## 4. What are Decorators?

A decorator is a Python feature that allows additional behavior to be associated with a function without directly changing its function body.

Example:

```python
@router.get("/")
def get_employees():
    return {"message": "Employees retrieved"}
```

Here, `@router.get("/")` is a decorator provided by FastAPI's routing system.

It registers the function as a route handler.

## 5. What is Dependency Injection?

Dependency injection is a technique in which required objects or services are provided to a function instead of creating them manually inside that function.

Example from my HRMS:

```python
def get_employees(
    db: Session = Depends(get_db)
):
    return get_all_employees(db)
```

Here:

- `Depends()` is provided by FastAPI.
- `get_db` is the dependency function.
- FastAPI resolves the dependency and provides its result to the route function.

This approach helps organize, reuse and test application code.

## 6. What is Data Validation?

Data validation checks whether incoming data follows the expected structure and rules.

FastAPI commonly uses Pydantic models for request validation.

Example:

```python
from pydantic import BaseModel

class EmployeeCreate(BaseModel):
    name: str
    email: str
    age: int
```

This model defines the expected structure of employee data.

FastAPI uses the model to validate incoming request data.

## 7. Automatic API Documentation

FastAPI automatically generates interactive API documentation using the information defined in the application.

Two commonly available documentation interfaces are:

- Swagger UI: `/docs`
- ReDoc: `/redoc`

These interfaces help developers inspect API endpoints, understand their expected inputs and test requests.

## 8. What I Learned

- FastAPI is a Python web framework used to build APIs.
- Frameworks provide predefined structures and tools for application development.
- Routing connects incoming requests to appropriate functions.
- Decorators are used to register route handlers.
- Dependency injection provides required objects and services to functions.
- Pydantic models help validate incoming request data.
- FastAPI generates interactive API documentation automatically.
