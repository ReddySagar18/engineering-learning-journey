# Understanding HTTP (Hypertext Transfer Protocol)

## 1. What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

HTTP is an application-layer communication protocol that defines how clients and servers exchange information over a network.

In a web application:
- The frontend acts as a client.
- The backend acts as a server.
- HTTP is used for communication between them.

For example, in an HRMS application:
- React acts as the client.
- FastAPI acts as the server.
- HTTP enables communication between React and FastAPI.

## 2. What is an HTTP Request?

An HTTP request is a message sent by a client to a server to request information or perform an operation.

For example, when an employee opens their profile, the React frontend sends a request to the FastAPI backend.

Example:

```http
GET /employees/EMP000001 HTTP/1.1
Authorization: Bearer <token>
```

Here:
- GET is the HTTP method.
- `/employees/EMP000001` identifies the requested resource.
- Authorization contains credentials used to authenticate the request.

## 3. HTTP Methods

HTTP methods define the type of operation a client wants the server to perform.

| Method | Purpose | HRMS Example |
|---|---|---|
| GET | Retrieve information | View employee details |
| POST | Create a resource or perform an operation | Create a new employee |
| PUT | Replace a resource | Replace employee details |
| PATCH | Partially update a resource | Update employee phone number |
| DELETE | Delete a resource | Delete an employee record |

## 4. What is an HTTP Response?

An HTTP response is a message returned by the server after processing a client's request.

A response generally contains:

- Status code: Indicates the result of the request.
- Headers: Provide additional information about the response.
- Body: Contains the returned data, when applicable.

Example JSON response:

```json
{
  "employee_id": "EMP000001",
  "name": "Sagar",
  "department": "Engineering"
}
```

## 5. HTTP Status Codes

HTTP status codes indicate the result of a request.

| Status Code | Meaning | Example |
|---|---|---|
| 200 | OK | Employee details retrieved successfully |
| 201 | Created | New employee created successfully |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | User does not have permission |
| 404 | Not Found | Requested employee does not exist |
| 500 | Internal Server Error | Unexpected server-side error |

An important distinction:

- 401 indicates an authentication problem.
- 403 indicates that the user does not have sufficient permission.

## 6. What I Learned

- HTTP is an application-layer communication protocol.
- Clients send HTTP requests to servers.
- Servers process requests and return HTTP responses.
- HTTP methods define the intended operation.
- Status codes communicate the outcome of requests.
- APIs commonly use HTTP to enable communication between frontend and backend applications.

## 7. Practical Connection to My HRMS

In my HRMS prototype, the React frontend communicates with the FastAPI backend using HTTP requests.

For example, when an employee requests their profile, the backend receives the request, checks authentication and authorization, retrieves the necessary information from PostgreSQL, and returns a response to the frontend.
