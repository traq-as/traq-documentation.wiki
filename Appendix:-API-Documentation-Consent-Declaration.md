# Consent Declarations API

## Endpoint: `POST /api/consent_declarations`

This endpoint is used to create a new consent declaration.

**Request Parameters:**

- `data:` Required. Contains the main body of the request.
  - `type:` Required. Should always be "consent_declaration".
  - `attributes:` Required. Contains the details of the consent declaration.
    - `controller_id:` Required. Specifies the ID of the controller.
    - `title:` Required. Specifies the title of the consent declaration.
    - `body:` Required. Specifies the body of the consent declaration.
    - `purpose:` Required. Specifies the purpose of the consent declaration.
    - `processing:` Required. Specifies the processing details of the consent declaration.
    - `purpose_title:` Optional. Specifies the title of the purpose, used in Traq dashboard UI.
    - `personal_data_categories_title:` Optional. Specifies the title of the personal data categories, used in Traq dashboard UI.
    - `personal_data_categories_description:` Required. Specifies the description of the personal data categories.
    - `consent_valid_title:` Optional. Specifies the title of the consent validity, used in Traq dashboard UI.
    - `processing_of_data_title:` Required. Specifies the title of the data processing, used in Traq dashboard UI.
    - `processor_title:` Optional. Specifies the title of the processor, used in Traq dashboard UI.
    - `processor_description:` Required. Specifies the description of the processor.
    - `withdrawal_title:` Optional. Specifies the title of the withdrawal, used in Traq dashboard UI.
    - `company_details_title:` Optional. Specifies the title of the company details, used in Traq dashboard UI.
    - `automated_decision_making_title:` Optional. Specifies the title of the automated decision making, used in Traq dashboard UI.
    - `third_parties_title:` Optional. Specifies the title of the third parties, used in Traq dashboard UI.
    - `validity_indefinite_title:` Optional. Specifies the title of the indefinite validity, used in Traq dashboard UI.
    - `data_sources:` Optional. Specifies the data sources.
    - `personal_data_categories:` Required. Specifies the personal data categories.
    - `processor_record_ids:` Optional. Specifies the processor record IDs.
    - `validity:` Optional. Specifies the validity of the consent declaration.
    - `test:` Optional. Specifies if the consent declaration is a test.
    - `validity_unit:` Optional. Specifies the unit of the validity.
    - `withdraw_details:` Required. Specifies the details of the withdrawal.
    - `automated_decision_making_enabled:` Optional. Specifies if automated decision making is enabled.
    - `automated_decision_making_description:` Optional. Specifies the description of the automated decision making.
    - `third_parties:` Optional. Specifies the third parties involved.
      - `company_name:` Required. Specifies the name of the third party company.
      - `email:` Required. Specifies the email of the third party company.
      - `phone:` Optional. Specifies the phone number of the third party company.


```
{ 
    "data": {
        "type": "consent_declaration",
        "attributes": {
            "controller_id": "RANDOM-CONTROLLER-ID",
            "title": "Random Consent Declaration for Marketing SMS/Email",
            "purpose": "Random Marketing Purpose",
            "body": "Acceptance text goes here.",
            "processing": "Processing text",
            "withdraw_details": "Withdrawal process is described here.",
            "processor_record_ids": [
                "RANDOM-PROCESSOR-RECORD-ID"
            ],
            "personal_data_categories": [
                "random-email"
            ]
        }
    }
}
```

---
## Endpoint: `PUT /api/consent_declarations/:id`

This endpoint is used to update an existing consent declaration.

All the fields listed in create endpoint are updatable except:
* `controller_id`
* `processor_record_ids`

---
*Note: All endpoints require organization-level authentication.*