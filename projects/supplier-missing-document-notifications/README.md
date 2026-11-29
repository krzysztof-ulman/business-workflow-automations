# Supplier Missing-Document Notifications

A manually triggered Power Automate cloud workflow that sends each supplier a personalized table of missing items and required documents.

**Author:** Krzysztof Ulman  
**Status:** Built, tested and used operationally

## Business problem

The team needs to contact suppliers about missing documents associated with outstanding items.

The input can contain multiple records for the same supplier. These records need to be matched to the correct recipient and presented as a supplier-specific request.

## Objective and scope

The workflow prepares and sends an individual email containing a table of the relevant missing items and required documents for each supplier.

A related reminder workflow supports follow-up communication.

The workflow does not claim to track supplier responses or verify that the requested documents have been received.

## Technology

- Microsoft Power Automate cloud flows
- Excel table in a file stored in SharePoint
- Data filtering and transformation actions
- HTML table generation
- Outlook `Send an email (V2)` action

## Input and matching logic

The user prepares current data in Excel before starting the workflow.

A shared supplier identifier is used to match:

- The supplier
- The supplier’s missing-item records
- The recipient email details

The workflow uses this matching logic to prepare supplier-specific email content.

Exact input columns, filter conditions and handling of missing identifiers remain to be documented.

## Workflow
<img width="320" height="971" alt="image" src="https://github.com/user-attachments/assets/8ef9bf6e-92ab-4127-8b96-a28d729c8c78" />

1. The user starts the flow manually.
2. The flow reads the Excel table.
3. Filtering and transformation actions prepare the data.
4. The flow iterates through the supplier groups.
5. Records and recipient details are matched using the supplier identifier.
6. An HTML table is created for the supplier.
7. A personalized email is composed and sent.
8. A row is added to an Excel table.

The exact fields and purpose of the final Excel entry remain to be documented.

An action named `Remove duplicates` appears in the workflow. This does not by itself establish protection against sending the same email again during a later run.

## Operational scale

| Measure | Approximate volume |
|---|---|
| Missing items | 1,000 per month |
| Suppliers | 100 |
| Emails | 100 per monthly batch |

These are approximate operational figures provided by the author.

Multiple missing items can be consolidated into one supplier email.

The reminder workflow is related to this process, but its sending volume and selection rules have not yet been documented.

## Testing performed

Before sending to suppliers, the workflow was tested using the developer’s email address and the addresses of several colleagues.

Received messages were checked before the recipient data was switched to the actual supplier addresses.

This was practical validation before business use. A formal error-rate measurement and complete scenario-coverage report are not available in this documentation.

## Results

The workflow supports recurring supplier-specific communication at the scale described above.

No measured time savings, financial savings or improvement in supplier response rates are claimed.

## Limitations and risks

- Input data must be current and checked before execution.
- Incorrect identifiers can assign records to the wrong supplier.
- Incorrect email addresses can cause failed delivery or disclosure to an unintended recipient.
- Handling of missing addresses and empty supplier tables remains to be documented.
- Protection against duplicate sends across repeated runs has not been confirmed.
- A successful sending action does not prove delivery or a supplier response.
- Detailed failure recovery and retry behavior remain to be documented.

## Proposed test cases

The following are future documentation and validation scenarios, not a claim that each has already been tested.

| Scenario | Expected behavior to validate |
|---|---|
| One supplier with multiple missing items | One message containing only that supplier’s relevant items |
| Two suppliers with different items | Each receives only their own records |
| Missing recipient address | Sending is prevented or the record is flagged for review |
| Duplicate input records | Duplicate handling follows a defined rule |
| No relevant items for a supplier | No empty request is sent |
| Repeated run with the same input | Duplicate-send behavior is controlled and documented |
| Email action fails | The failure is recorded and recovery is defined |

## Confidentiality

Public examples must use synthetic supplier identifiers, document requests and email addresses.

No real supplier data, production spreadsheets, internal URLs or connection information should be published.

## Further improvements

Proposed improvements include:

- Input validation before sending
- A documented preview or test mode
- Explicit duplicate-send protection
- Per-recipient outcome logging
- Controlled recovery from partial failures
- Comparable manual-versus-automated time measurements

## Related variant

A reminder workflow uses a similar approach for follow-up communication.

Its recipient selection, timing and logging rules remain to be documented.

## Navigation

[Back to the portfolio overview](../../README.md)
