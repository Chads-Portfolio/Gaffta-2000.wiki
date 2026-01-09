Sample API Documentation.

# Sample of API Documentation from USTA
## Overview

The `POST /customers` endpoint allows external applications to create a new customer record within the USTA Customer Service system. This operation requires the Cognito scope `api-customer/customer:create` and accepts a structured JSON payload containing demographic, contact, and identification details.

## Endpoint
```
POST /customers
Base URL: https://dev-services.usta.com/dev/v1/
```

## Authentication

This endpoint requires a valid Cognito access token with the scope: 

```
api-customer/customer:create
```

## Request Body

The request body must include a `customerPostDto` object. This object contains the customer’s personal information, address details, and optional district/section metadata.

## customerPostDto Fields

 | Field | Type | Required | Description |
|------|-----|--------|--------| 
| `firstName`| string | Yes | Max 50 characters |
| `lastName` | string | Yes | Customer's legal last name |
| `dateOfBirth` | string | Yes | Date of birth in ISO format |
| `gender` | string | No | Gender identifier |


## Example Request

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com"
}
```

## Responses

**200 OK**

A successful request returns a unique USTA customer identifier.

```json
{
  "uaid": 201800000
}
```

### Error Handling

Common error scenarios include:

* **400 Bad Request** - Missing required fields or invalid JSON
* **401 Unauthorized** - Missing or invalid Cognito token
* **403 Forbidden** - Token lacks required scope
* **500 Internal Server Error** - Unexpected server failure
