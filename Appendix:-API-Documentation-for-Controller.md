# API Documentation for Controller

## GET /api/controllers

This endpoint retrieves all controllers for the current organization.

**Parameters**: None

**Response**: A JSON object containing an array of controllers.

```
{
  "data": [
    {
      "id": "1",
      "type": "controller",
      "attributes": {
        "name": "Controller 1",
        "contact_name": "John Doe",
        "company_name": "Company 1",
        "contact_email": "john.doe@company1.com",
        "contact_phone": "1234567890",
        "additional_details": "Additional details for Controller 1"
      }
    },
    {
      "id": "2",
      "type": "controller",
      "attributes": {
        "name": "Controller 2",
        "contact_name": "Jane Doe",
        "company_name": "Company 2",
        "contact_email": "jane.doe@company2.com",
        "contact_phone": "0987654321",
        "additional_details": "Additional details for Controller 2"
      }
    }
  ]
}
```

---

## GET /api/controllers/:id

This endpoint retrieves a specific controller by its ID.

**Parameters**:

- `id` (required): The ID of the controller.

**Response**: A JSON object containing the controller's details.

```
{
  "data": {
    "id": "1",
    "type": "controller",
    "attributes": {
      "name": "Controller 1",
      "contact_name": "John Doe",
      "company_name": "Company 1",
      "contact_email": "john.doe@company1.com",
      "contact_phone": "1234567890",
      "additional_details": "Additional details for Controller 1"
    }
  }
}
```

---

## POST /api/controllers

This endpoint creates a new controller.

**Parameters**:

- `data` (required): A JSON object containing the controller's details.
  - `type` (required): Must be "controller".
  - `attributes` (required): A JSON object containing the controller's attributes.
    - `name` (required): The name of the controller.
    - `contact_name` (required): The contact name for the controller.
    - `company_name` (required): The company name for the controller.
    - `contact_email` (required): The contact email for the controller. Must be a valid email address.
    - `contact_phone` (required): The contact phone for the controller. Must be a valid phone number.
    - `additional_details` (optional): Any additional details about the controller.

```
{
  "data": {
    "type": "controller",
    "attributes": {
      "name": "Controller 3",
      "contact_name": "Alice Smith",
      "company_name": "Company 3",
      "contact_email": "alice.smith@company3.com",
      "contact_phone": "1122334455",
      "additional_details": "Additional details for Controller 3"
    }
  }
}
```

## PUT /api/controllers/:id

This endpoint updates an existing controller.

**Parameters**:

- `data` (required): A JSON object containing the controller's details.
  - `type` (required): Must be "controller".
  - `attributes` (required): A JSON object containing the controller's attributes.
    - `name` (optional): The name of the controller.
    - `contact_name` (optional): The updated contact name for the controller.
    - `company_name` (optional): The updated company name for the controller.
    - `contact_email` (optional): The updated contact email for the controller. Must be a valid email address.
    - `contact_phone` (optional): The updated contact phone for the controller. Must be a valid phone number.
    - `additional_details` (optional): Any additional details about the controller.

---

Please note that all endpoints require organization-level authentication.