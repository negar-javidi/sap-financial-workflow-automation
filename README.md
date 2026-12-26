# SAP Financial Workflow Automation

A portfolio case study of a Python desktop application for SAP financial and insurance workflows.

## Repository status

**Documentation-only case study.** This repository does not include the production source code, executable, business documents, internal configuration, credentials, or a runnable demonstration. Features below describe the original application; they are not executable features of this repository. A sanitized demo is a proposed future addition, not an available feature.

## Business problem

The workflow requires bringing together case information, operational spreadsheet records, payment receipts and insurance requests before entering and reviewing financial information in SAP. Repeated manual transfer of these fields creates opportunities for mismatched identifiers, stale inputs and inconsistent document handling.

## Application scope

The original implementation contains:

- A PySide6 desktop interface with company/case selection, operation selection, previews and progress reporting.
- Excel-based lookups linking operational records to registration-fee receipts and insurance information.
- PDF payment-receipt parsing for the registration-fee workflow.
- Selenium-driven navigation and field entry in SAP WebGUI.
- Review and user confirmation before adding a financial row, plus checks of the resulting row.
- Receipt-attachment handling in the registration-fee branch.
- Separate insurance handling for opening, endorsement, refund and reduction operations.
- Input freshness checks and guards against repeated add attempts within the relevant application-session context.

**Final saving in SAP remains a manual user action.** The insurance branch does not upload the registration-fee receipt. Session-level duplicate-attempt guards are not a claim of system-wide, restart-persistent idempotency.

## Technology

Python · PySide6 · Selenium · openpyxl · pypdf · SAP WebGUI

The inspected Windows distribution bundles a private Chrome for Testing/ChromeDriver pair. Packaging and installation details are intentionally not offered as runnable instructions in this documentation-only repository.

## Workflow

```text
User/company/case validation
             |
             v
Read relevant records and documents
             |
             v
Preview, business-rule checks and user confirmation
             |
             v
SAP navigation and field entry
             |
             v
Add-row verification
             |
             +--> Fee branch: receipt attachment and verification
             |
             v
User review and manual final save
```

## Documentation

- [Architecture and module responsibilities](docs/architecture.md)
- [Workflow and human-control boundaries](docs/workflow.md)
- [Limitations and evidence](docs/limitations.md)
- [Proposed validation plan](docs/validation-plan.md)
- [Screenshot publication guidance](docs/screenshots/README.md)
- [Synthetic example guidance](examples/README.md)

## Results and limitations

No measured time savings, accuracy rates, transaction volumes or production test results are reported in this case study. Those claims require measured evidence and permission to disclose it. Code inspection is not evidence that a specific transaction completed successfully in a live SAP environment.

## Confidentiality and publication

Only approved high-level descriptions and deliberately synthetic examples should be public. Production files, internal paths, organization endpoints, access-control workbooks and document identifiers must remain outside this repository. Screenshots require separate review and sanitization.

## License and affiliation

No open-source license has been assigned to the production application through this case study. Obtain the necessary permissions before distributing implementation code or binaries, and review the licenses of any third-party components. This is not an official SAP product or an SAP-endorsed project.
## Application Screenshots

## Application Screenshots

### 1. Main Interface
![Main Interface](docs/screenshots/01-SAP-Main.png)

### 2. Data Entry
![Data Entry](docs/screenshots/02-SAP-Data-Entry.png)

### 3. Review and Confirmation
![Review and Confirmation](docs/screenshots/03-SAP-Review.png)
