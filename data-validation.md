# Understanding Data Validation

## 1. What is Data Validation?

Data validation is the process of checking whether the data received by an application satisfies the expected rules and requirements before it is processed.

For example, when HR creates an employee in my HRMS application, the backend should check whether:

- The employee's name is provided.
- The email address has a valid format.
- The age contains an integer value, if required.
- The submitted data follows the expected structure.

If the submitted data does not satisfy the validation rules, the application should reject it with an appropriate error.

## 2. Why is Data Validation Important?

Data validation helps applications:

- Prevent invalid input from being processed.
- Maintain data consistency.
- Reduce unexpected errors.
- Protect business logic.
- Improve the reliability of the application.

Frontend validation alone is not sufficient because users or other applications can send requests directly to backend APIs.

Therefore, validation must also happen at the backend.

## 3. Where Does Validation Happen?

Data validation can happen at different layers of an application.

### Frontend Validation

The frontend checks user input before sending a request.

Example: checking whether required form fields are empty.

### Backend Validation

The backend validates incoming request data before processing it.

In my HRMS backend, FastAPI uses Pydantic models for request data validation.

### Database Constraints

The database enforces data integrity through constraints.

Examples:

- NOT NULL — prevents a column from storing NULL values.
- UNIQUE — prevents duplicate values in a column or combination of columns.
- FOREIGN KEY — ensures referenced records exist.

These layers complement each other and serve different purposes.

## 4. What is Pydantic?

Pydantic is a Python library used for data validation and parsing.

FastAPI integrates with Pydantic to validate incoming request data using models.

A Pydantic model defines the expected structure and types of data.

### Example

```python
from pydantic import BaseModel, EmailStr

class EmployeeCreate(BaseModel):
    name: str
    email: EmailStr
    age: int
```

Understanding the example:

- `BaseModel` is the base class used to define a Pydantic model.
- `name: str` expects a string.
- `email: EmailStr` validates the email format.
- `age: int` expects an integer.

When FastAPI receives a request body using this model, it validates the incoming data against the defined fields and types.

If the request data is invalid, FastAPI normally returns a `422 Unprocessable Entity` response for request validation errors.

## 5. Practical Connection to My HRMS Backend

In my HRMS application, employee creation requires the backend to receive employee information from the frontend.

Before processing the employee creation request, the backend validates the incoming data using the appropriate Pydantic schema.

This helps ensure that the backend receives data in the expected format before executing the employee creation logic.

For example:

- Employee details should follow the expected data structure.
- Required fields should be provided.
- Values should satisfy their expected types and validation rules.

After validation succeeds, the backend can continue with the business logic and database operations.

## 6. What I Learned

- Data validation checks whether incoming data satisfies expected rules.
- Frontend validation improves user experience.
- Backend validation is essential because clients can bypass the frontend.
- Pydantic is used by FastAPI for request data validation and parsing.
- Pydantic models define the expected structure of request data.
- Database constraints help maintain data integrity.
- Validation and database constraints work together to improve application reliability.
