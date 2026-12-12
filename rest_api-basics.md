# REST API Fundamentals

## 1. What is REST?

REST stands for Representational State Transfer.

REST is an architectural style used to design APIs that allow different software systems to communicate with each other.

An API designed according to REST principles is commonly called a REST API.

REST APIs commonly use HTTP methods to perform operations on resources.

## 2. What is a Resource?

A resource is an entity or piece of information that an API makes available to clients.

Examples in an HRMS application:

- Employees
- Departments
- Projects
- Assets

Resources are commonly identified using URLs.

Examples:

```http
/employees
/employees/EMP000001
/departments
/projects
```

Here:

- `/employees` represents a collection of employees.
- `/employees/EMP000001` represents a particular employee.

## 3. What is an Endpoint?

An endpoint is a specific API URL through which a client accesses a resource or performs an operation.

Examples from an HRMS application:

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/employees/` | Retrieve employees |
| GET | `/employees/EMP000001` | Retrieve one employee |
| POST | `/employees/` | Create an employee |
| PATCH | `/employees/EMP000001` | Update employee information |
| DELETE | `/employees/EMP000001` | Delete an employee |

The HTTP method and URL together determine which operation the client is requesting.

## 4. REST Architectural Constraints

REST defines six architectural constraints.

### A. Client–Server

The client and server have separate responsibilities.

In an HRMS application:

- React handles the user interface.
- FastAPI handles backend operations and business logic.

### B. Statelessness

Each request should contain the information necessary for the server to understand and process it.

The server should not depend on remembering previous request-specific session state.

For example, an authenticated HRMS request can include an authentication token to identify the user.

### C. Cacheability

Responses should indicate whether they can be cached.

Caching can reduce unnecessary requests and improve application performance.

### D. Uniform Interface

The API should provide a consistent way to access and interact with resources.

It commonly uses standard HTTP methods and resource representations.

### E. Layered System

A client does not need to know whether it is communicating directly with the application server or through intermediate components such as proxies or gateways.

### F. Code on Demand (Optional)

A server can optionally provide executable code to a client.

This is the only optional REST architectural constraint.

## 5. REST vs HTTP

REST and HTTP are related, but they are not the same.

| HTTP | REST |
|---|---|
| Communication protocol | Architectural style |
| Defines how requests and responses are exchanged | Defines constraints for API design |
| Includes methods such as GET and POST | Commonly uses HTTP methods to access and manipulate resources |

An API can use HTTP without following REST principles. Therefore, not every HTTP API is a REST API.

## 6. Practical Connection to My HRMS

In my HRMS prototype, the React frontend communicates with the FastAPI backend using REST-style API endpoints.

For example, when an HR user requests employee information:

1. React sends a GET request to `/employees/`.
2. FastAPI receives the HTTP request.
3. The backend checks the user's authorization.
4. The backend retrieves employee information from PostgreSQL.
5. FastAPI returns the data as a JSON response.

This demonstrates how REST-style resource access can be implemented using HTTP.

## 7. What I Learned

- REST stands for Representational State Transfer.
- REST is an architectural style, not a communication protocol.
- Resources represent the data or entities exposed by an API.
- Endpoints provide access to resources and operations.
- REST defines six architectural constraints.
- REST APIs commonly use HTTP methods to interact with resources.
- Not every API that uses HTTP follows REST principles.
