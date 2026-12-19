# Architecture and module responsibilities

These are responsibilities observed in the inspected application package, not source files distributed by this repository.

| Component | Responsibility |
| --- | --- |
| `SAP_ZFI51APP` | PySide6 user interface, worker coordination, previews, operation state, review dialogs and user-facing outcomes. |
| `server_reference/SAP.py` | Authorization input handling, SAP session/navigation and execution of the selected ZFI51 case. |
| `fr_lookup` | Read-only lookup linking operational spreadsheet records to the relevant payment-receipt location; source freshness checks. |
| `fr_receipt` | Payment-receipt reading used by the fee lookup workflow. |
| `sap_fee` | Registration-fee preparation, reviewed field entry, add-row verification and receipt-attachment handling. |
| `insurance_lookup` | Insurance-record lookup, operation mapping and source/record validation. |
| `sap_insurance` | Insurance field entry and row verification; separate from the fee-document upload flow. |
| `sap_browser` | Selection and launch of the application-specific Chrome for Testing/ChromeDriver pair. |

## Design boundaries

Business lookup and parsing are separate from the user interface and browser interactions. Workers keep network-bound operations outside the main UI event path. Explicit review steps separate preparing data from adding a row.

The inspected app verifies its bundled engine against an expected hash. Sanitizing an implementation requires a legitimate rebuild with consistent integrity metadata; it is not sufficient to rename the executable or remove an adjacent file.

## Database scope

PostgreSQL and Microsoft SQL Server are resume skills; they are not established dependencies of this SAP project. Do not describe this application as having a SQL backend without additional implementation evidence.
