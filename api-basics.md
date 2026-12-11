# Understanding APIs (Application Programming Interfaces)

## 1. What is an API?

API stands for Application Programming Interface.

An API is a defined interface that allows different software applications or components to communicate and interact with each other through specified rules and operations.

## 2. Why do applications need APIs?

Applications often need to exchange information with other systems or components.

For example, in an HRMS application, the React frontend needs employee information stored in a PostgreSQL database.

Instead of allowing the frontend to directly interact with the database, it communicates with the FastAPI backend through APIs.

This architecture provides:

- Security
- Data validation
- Authorization
- Centralized business logic

## 3. How does frontend communicate with backend?

The frontend sends HTTP requests to backend API endpoints.

The backend processes these requests, interacts with the database when necessary, and returns an appropriate HTTP response.

REST is one commonly used architectural style for designing such APIs.

## 4. What I learned

- API stands for Application Programming Interface.
- APIs define how software components interact.
- HTTP is a communication protocol.
- REST is an architectural style, not an HTTP method.
- API endpoints allow clients to request specific resources or operations.
