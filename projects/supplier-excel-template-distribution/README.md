# Supplier Excel Template Distribution

A manually triggered Power Automate cloud workflow that distributes a common Excel template through personalized supplier emails.

**Author:** Krzysztof Ulman  
**Status:** Built, tested and used operationally  
**Typical use:** Monthly batches of approximately 200 emails

## Business purpose

The team asks suppliers to complete and return a standard Excel template.

The template content is the same for all suppliers. However, naming each attachment after its supplier helps the team identify, store and use completed files when they are returned.

The workflow supports this process by sending separate, personalized emails with supplier-specific attachment names.

## Objective and scope

For each supplier listed in SharePoint, the workflow:

- Sends a personalized email
- Attaches the common Excel template
- Uses the supplier’s name as part of the attachment name

The workflow distributes the template. It does not automatically receive, save, validate or process suppliers’ replies.

Personalization applies to the email and attachment name, not to the workbook content.

## Technology

- Microsoft Power Automate cloud flows
- SharePoint list
- Excel template stored in SharePoint
- Outlook `Send an email (V2)` action
- SharePoint `Update item` action
- `Delay` action

## Input data

A SharePoint list contains one item per supplier.

Each item is processed separately and represents one supplier email.

The precise list columns and attachment-naming expression remain to be documented.

Public examples must use synthetic supplier names and email addresses.

## Workflow
<img width="428" height="697" alt="Screenshot 2026-11-29 164124" src="https://github.com/user-attachments/assets/44ba195c-8630-46de-b32f-00224fc9a6f4" />

1. The user starts the flow manually when the recipient data is ready.
2. `Get items` reads the SharePoint list.
3. `Apply to each` processes the supplier items.
4. `Get file content` retrieves the common Excel template.
5. `Send an email (V2)` sends the personalized message with the supplier-named attachment.
6. `Update item` updates the SharePoint list item.
7. `Delay` pauses before the next iteration.

The fields changed by `Update item` and the purpose and duration of `Delay` remain to be documented.

The presence of these actions does not by itself establish duplicate-send protection or a complete sending audit trail.

## Operational scale

| Measure | Reported use |
|---|---|
| Frequency | Approximately once per month |
| Batch size | Approximately 200 emails |
| Supplier handling | One SharePoint item per supplier |

The workflow is started manually. Monthly use does not mean that it has an automatic monthly schedule.

These figures describe operational scale, not measured time savings.

## Testing performed

Before sending to suppliers, I tested the workflow using my own email address and the addresses of several colleagues.

Received messages were checked before the recipient data was switched to the actual supplier addresses.

This describes practical testing before business use. No formal error-rate measurement or complete scenario-coverage report is provided.

## Results and evidence boundaries

The workflow supports recurring distribution of the standard supplier template at approximately 200 emails per monthly batch.

Supplier-specific attachment names help the team identify returned files.

No measured financial savings, time savings, response-rate improvement or reduction in filing errors is claimed.

## Limitations and risks

- Recipient data must be current and checked before execution.
- Incorrect email addresses can result in failed delivery or disclosure to an unintended recipient.
- Supplier names may require normalization for consistent attachment naming.
- Duplicate supplier names may make returned files harder to distinguish.
- Handling of missing recipient addresses or unavailable template files remains to be documented.
- Protection against duplicate sends during repeated runs has not been confirmed.
- The workflow does not track completion or validate returned templates.
- A successful sending action does not prove delivery, receipt or response.
- Connector limits, permissions and tenant configuration can affect execution.
- Failure recovery and retry behavior remain to be documented.

## Proposed test cases

These are proposed validation scenarios, not a claim that all have already been tested.

| Scenario | Expected behavior to validate |
|---|---|
| Two suppliers | Each receives the common template with the correct supplier-specific filename |
| Template consistency | Renaming the attachment does not change the workbook content |
| Missing recipient address | Sending is prevented or the item is flagged for review |
| Missing supplier name | A defined naming or review rule is applied |
| Duplicate supplier names | Returned files can still be distinguished under a defined naming rule |
| Template unavailable | Failure is surfaced and no incomplete message is sent |
| Email action fails | The failure and recovery process are recorded |
| Repeated run | Duplicate-send behavior is controlled and documented |
| Partial batch failure | Completed and outstanding items can be identified |

## Confidentiality

The public repository must not contain:

- Real supplier names or email addresses
- The production recipient list
- The original business template unless separately approved
- Internal SharePoint URLs
- Connection identifiers, credentials or tenant information

Any example workbook will be a separately created synthetic template.

## Proposed improvements

The following are proposals, not confirmed existing features:

- Validate addresses and supplier names before sending
- Add an explicit preview or test mode
- Include a stable supplier identifier in attachment names where appropriate
- Add duplicate-send protection
- Record run identifiers and per-recipient outcomes
- Define recovery from partially completed batches
- Measure human preparation and exception-handling effort against the manual process

## Author

**Krzysztof Ulman**

## Navigation

[Back to the portfolio overview](../../README.md)
