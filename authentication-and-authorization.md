# Understanding Authentication and Authorization

## 1. What is Authentication?

Authentication is the process of verifying the identity of a user before allowing access to an application.

It answers the question:

**Who are you?**

For example, in my HRMS application:

1. An employee enters their employee ID and password.
2. The backend verifies the submitted credentials.
3. If the credentials are valid, the user is authenticated.
4. The backend issues an authentication token.

Authentication helps ensure that users accessing the application are who they claim to be.

## 2. What is Authorization?

Authorization is the process of determining what an authenticated user is allowed to access or perform.

It answers the question:

**What are you allowed to do?**

In my HRMS application, there are two roles:

- HR
- Employee

Examples:

- HR can create and manage employee records.
- Employees can view their own profile.
- Employees cannot access HR-only operations.

Authorization ensures that users can perform only the operations permitted by their roles and permissions.

## 3. Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies the identity of a user | Determines what the user can access |
| Answers: Who are you? | Answers: What can you do? |
| Uses credentials or identity proofs | Uses roles and permissions |
| Example: Employee login | Example: HR-only employee creation |

Authentication establishes identity, while authorization controls access.

## 4. What is JWT?

JWT stands for JSON Web Token.

It is a compact token format commonly used to securely transmit claims between systems.

In my HRMS application, after successful authentication, the backend issues a JWT access token.

The token can contain claims such as:

- User identity
- User role
- Token expiration time

The frontend sends this token with subsequent requests to protected API endpoints.

### Example of Sending a JWT

The token is commonly sent through the HTTP Authorization header:

```http
Authorization: Bearer <access_token>
```

The backend verifies the token before allowing access to protected endpoints.

**Important:** A JWT is generally signed, not encrypted. Its payload can be decoded, so passwords and other secrets should never be stored inside it.

## 5. How Authentication and Authorization Work Together

In my HRMS application, the process works as follows:

1. The user submits their employee ID and password.
2. The backend verifies the credentials.
3. If authentication succeeds, the backend issues a JWT access token.
4. The frontend sends the token with subsequent protected API requests.
5. The backend verifies the token.
6. The backend checks whether the user has the required role or permission.
7. Access is granted or denied based on the authorization rules.

This process helps protect sensitive employee information and restrict operations based on user roles.

## 6. Practical Connection to My HRMS Backend

My HRMS backend uses JWT-based authentication and role-based authorization.

For example, protected HR operations use a role-checking dependency:

```python
current_user: dict = Depends(require_role("HR"))
```

This dependency checks whether the authenticated user has the required HR role before the endpoint's business logic proceeds.

An employee who is authenticated but does not have the required HR permission should not be allowed to access that operation.

## 7. Important HTTP Status Codes

| Status Code | Meaning | Example |
|---|---|---|
| 401 | Unauthorized | Missing, invalid, or expired authentication credentials |
| 403 | Forbidden | Authenticated user does not have the required permission |

These status codes help clients understand why access to an endpoint was denied.

## 8. What I Learned

- Authentication verifies the identity of a user.
- Authorization determines what an authenticated user can access.
- Authentication and authorization are different but work together.
- JWT stands for JSON Web Token.
- JWTs can carry identity-related claims and expiration information.
- Access tokens are commonly sent through the HTTP Authorization header.
- Role-based authorization helps restrict operations in applications.
- The HRMS backend uses JWT authentication and role-based access control.
