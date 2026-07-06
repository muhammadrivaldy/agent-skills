# Examples

## Handler + Validation + Store

```text
title Save Order

participant Client
participant Handler
participant Validation
participant Store
participant Database as DB

Client->Handler: Submit order
Handler->Validation: Validate request
Validation->Handler: Validation error
Handler->Client: 400 Bad Request
Validation->Handler: Validation passed
Handler->Store: Save order
Store->DB: Insert order
DB->Store: order_id
Store->Handler: order_id
Handler->Client: 200 OK
```

## Controller + External API + Repository

```text
title Sync Customer

participant Client
participant Controller
participant "Customer API" as API
participant Repository
participant Database as DB

Client->Controller: Start sync
Controller->API: Fetch customer data
API->Controller: API error
Controller->Client: Error response
API->Controller: Customer data
Controller->Repository: Upsert customer
Repository->DB: Save data
DB->Repository: Success
Repository->Controller: Success
Controller->Client: 200 OK
```

## Validation-Heavy Flow

```text
title Submit Claim

participant Client
participant Handler
participant Validation
participant "Policy Service" as Policy
participant Store

Client->Handler: Submit claim
Handler->Validation: Validate claim
Validation->Policy: Verify policy
Policy->Validation: Policy error
Validation->Handler: Validation error
Handler->Client: 400 Bad Request
Policy->Validation: Policy valid
Validation->Handler: Validation passed
Handler->Store: Save claim
Store->Handler: claim_id
Handler->Client: 200 OK
```
