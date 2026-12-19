# Workflow and human-control boundaries

## Registration-fee branch

Select an authorized company and case, choose the relevant operation, obtain a receipt preview, and check the amount, payment identifier and date. The application opens the corresponding ZFI51 context and prepares the fee fields. A review step precedes the add request. The workflow checks the resulting row and associated item before handling the payment receipt attachment. Final saving remains the user's responsibility.

## Insurance branch

The interface distinguishes opening, endorsement, refund and reduction. It obtains insurance records, validates the requested operation and relevant fields, prepares the SAP input, requests review and checks the resulting insurance row. This branch is separate from the registration-fee receipt-attachment flow. Final saving remains manual.

## Uncertain outcomes

An add request and a verified row are different states. A verified row and a verified attachment are also different states. When the result cannot be established, the operator should inspect SAP before repeating the action. Do not present an ambiguous result as a completed posting.

## Proposed public demonstration

A future demo should use synthetic local records and a local mock interface. It should have no route to a production SAP endpoint and no production credentials. Such a demo is not included in this repository.
