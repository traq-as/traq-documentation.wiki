# API Documentation for Processor

These processor API endpoints are scoped to a specific controller, and `controller_id` is expected to be passed via URL.

## GET /api/controllers/:controller_id/processors

This endpoint retrieves all processors for the specified controller.

**Parameters**: None

**Response**: A JSON object containing an array of processors.

```
{
  "data": [
    {
      "id": "1",
      "type": "processor",
      "attributes": {
        "name": "processor 1",
        "contact_name": "John Doe",
        "company_name": "Company 1",
        "contact_email": "john.doe@company1.com",
        "contact_phone": "1234567890",
        "additional_details": "Additional details for processor 1"
      }
    },
    {
      "id": "2",
      "type": "processor",
      "attributes": {
        "name": "processor 2",
        "contact_name": "Jane Doe",
        "company_name": "Company 2",
        "contact_email": "jane.doe@company2.com",
        "contact_phone": "0987654321",
        "additional_details": "Additional details for processor 2"
      }
    }
  ]
}
```

---

## GET /api/controllers/:controller_id/processors/:id

This endpoint retrieves a specific processor by its ID.

**Parameters**:

- `id` (required): The ID of the processor.

**Response**: A JSON object containing the processor's details.

```
{
  "data": {
    "id": "1",
    "type": "processor",
    "attributes": {
      "name": "processor 1",
      "contact_name": "John Doe",
      "company_name": "Company 1",
      "contact_email": "john.doe@company1.com",
      "contact_phone": "1234567890",
      "additional_details": "Additional details for processor 1"
    }
  }
}
```

---

## POST /api/controllers/:controller_id/processors

This endpoint creates a new processor.

**Parameters**:

- `data` (required): A JSON object containing the processor's details.
  - `type` (required): Must be "processor".
  - `attributes` (required): A JSON object containing the processor's attributes.
    - `name` (required): The name of the processor.
    - `contact_name` (required): The contact name for the processor.
    - `company_name` (required): The company name for the processor.
    - `contact_email` (required): The contact email for the processor. Must be a valid email address.
    - `contact_phone` (required): The contact phone for the processor. Must be a valid phone number.
    - `additional_details` (optional): Any additional details about the processor.

```
{
  "data": {
    "type": "processor",
    "attributes": {
      "name": "processor 3",
      "contact_name": "Alice Smith",
      "company_name": "Company 3",
      "contact_email": "alice.smith@company3.com",
      "contact_phone": "1122334455",
      "additional_details": "Additional details for processor 3"
    }
  }
}
```

## PUT /api/controllers/:controller_id/processors/:id

This endpoint updates an existing processor.

**Parameters**:

- `data` (required): A JSON object containing the processor's details.
  - `type` (required): Must be "processor".
  - `attributes` (required): A JSON object containing the processor's attributes.
    - `name` (optional): The name of the processor.
    - `contact_name` (optional): The updated contact name for the processor.
    - `company_name` (optional): The updated company name for the processor.
    - `contact_email` (optional): The updated contact email for the processor. Must be a valid email address.
    - `contact_phone` (optional): The updated contact phone for the processor. Must be a valid phone number.
    - `additional_details` (optional): Any additional details about the processor.

---

Please note that all endpoints require organization-level authentication.