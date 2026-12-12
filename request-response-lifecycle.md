# Understanding the Request–Response Lifecycle

## 1. What is the Request–Response Lifecycle?

The request–response lifecycle describes the sequence of steps that takes place when a client sends a request to a server and receives a response.

In my HRMS application, the React frontend sends HTTP requests to the FastAPI backend. The backend processes these requests and returns appropriate responses.

## 2. Overview of the Complete Flow

The basic request–response flow is:

1. React frontend sends an HTTP request.
2. Uvicorn receives the incoming request.
3. Uvicorn passes the request to the FastAPI application through ASGI.
4. FastAPI identifies the matching route.
5. Required dependencies and request validation are processed.
6. The route function executes.
7. The backend interacts with the database if required.
8. FastAPI prepares the HTTP response.
9. Uvicorn sends the response back to the client.

## 3. Understanding Each Step

### Step 1: Client Sends a Request

The client initiates communication by sending an HTTP request to a backend API endpoint.

For example, the React frontend may request employee information using:

`GET /employees/`

### Step 2: Uvicorn Receives the Request

Uvicorn is an ASGI server used to run the FastAPI application.

It receives incoming HTTP requests and communicates them to the FastAPI application through the ASGI interface.

### Step 3: FastAPI Identifies the Route

FastAPI checks the HTTP method and URL path to identify the matching route.

For example:

`GET /employees/`

may match a route registered using:

`@router.get("/")`

The complete URL also depends on the router prefix.

### Step 4: Dependencies and Validation

Before executing the route function, FastAPI resolves the required dependencies and validates request data where applicable.

Examples from my HRMS backend include:

- `Depends(get_db)` — provides a database session.
- `Depends(require_role("HR"))` — checks whether the current user has the required HR role.
- Pydantic models — validate incoming request data.

Not every endpoint requires all these operations.

### Step 5: Route Function Executes

After the required processing, the matching route function executes its application logic.

For example, an employee retrieval endpoint calls a function to fetch employee information.

### Step 6: Database Interaction

If the requested operation requires database access, the backend interacts with PostgreSQL through SQLAlchemy.

For example, retrieving employees requires querying the employee records stored in the database.

Some endpoints may not need database access.

### Step 7: Response Is Prepared

After processing the request, the FastAPI application prepares an HTTP response.

The response generally contains:

- HTTP status code
- Response headers
- Response body

For APIs, the response body is commonly returned in JSON format.

### Step 8: Response Is Sent to the Client

Uvicorn transmits the HTTP response to the client.

The React frontend receives the response and can use the returned data to update the user interface.

## 4. Practical Example from My HRMS Backend

Consider the following route:

```python
@router.get("/")
def get_employees(
    db: Session = Depends(get_db),
    current_user: dict = Depends(require_role("HR"))
):
    return get_all_employees(db)
```

Understanding the route:

- `@router.get("/")` registers an HTTP GET route.
- `Depends(get_db)` provides the database session.
- `Depends(require_role("HR"))` checks the user's authorization.
- `get_employees()` contains the route-level logic.
- `get_all_employees(db)` retrieves employee information from the database.
- The returned data is converted into an HTTP response by FastAPI.

This example demonstrates how routing, dependency injection, authorization, database access, and response generation work together during a request.

## 5. What I Learned

- A request–response lifecycle describes how a client and server communicate.
- React sends HTTP requests to the FastAPI backend.
- Uvicorn acts as the ASGI server that runs the FastAPI application.
- FastAPI matches incoming requests with registered routes.
- Dependencies and validation are processed when required.
- The backend interacts with the database when the requested operation needs it.
- FastAPI prepares the response, and Uvicorn sends it back to the client.
