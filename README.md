# Business Workflow Automations

A portfolio of Microsoft Power Automate cloud workflows supporting supplier communication, document requests and Excel template distribution.

**Author:** Krzysztof Ulman  
**Status:** Built, tested and used for recurring business communication  
**Execution model:** Manually triggered cloud flows

## Overview

This repository documents smaller business automations alongside my larger SAP desktop automation project.

The workflows described here support two recurring supplier communication processes:

- Sending supplier-specific tables of missing items and required documents
- Distributing a common Excel template with supplier-specific attachment names

Both workflows are started manually when the input data is ready.

The figures below describe operational scale. They are not measured time savings or financial savings.

## Projects
### Detailed project documentation

| Project | Description | Documentation |
|---|---|---|
| Supplier Missing-Document Notifications | Supplier-specific HTML tables requesting missing documents | [View project](projects/supplier-missing-document-notifications/README.md) |
| Supplier Excel Template Distribution | Personalized emails with a common Excel template and supplier-specific attachment names | [View project](projects/supplier-excel-template-distribution/README.md) |
### 1. Supplier Missing-Document Notifications

**Purpose:** Send each supplier a consolidated table of their missing items and required documents.

#### Business process

The team prepares current data in an Excel table stored in SharePoint.

The workflow uses a shared supplier identifier to match the relevant records and recipient details. It prepares a supplier-specific HTML table and sends a personalized email.

A related reminder workflow supports follow-up communication. Its selection rules and timing will be documented separately.

#### Main steps

1. Start the workflow manually after preparing the current data.
2. Read records from the Excel table.
3. Filter and transform the data.
4. Match records and recipients using the supplier identifier.
5. Build the supplier-specific HTML table.
6. Send the personalized email.
7. Add a row to an Excel table.

The exact purpose and fields of the final Excel entry remain to be documented.

#### Operational scale

- Approximately **1,000 missing items per month**
- Approximately **100 suppliers**
- Approximately **100 emails in a monthly batch**

The missing-item count is not the number of emails: multiple items can be consolidated into one supplier-specific message.

#### Technology

- Microsoft Power Automate cloud flows
- Excel table stored in SharePoint
- Data filtering and transformation actions
- HTML table generation
- Outlook email action: `Send an email (V2)`

#### Documentation status

Built and used operationally.

Detailed filtering rules, reminder behavior, logging and error handling remain to be documented.

---

### 2. Supplier Excel Template Distribution

**Purpose:** Send suppliers a standard Excel template for completion, with a supplier-specific attachment name.

#### Business process

A SharePoint list contains one item per supplier.

The workflow processes each item individually and sends a personalized email with a common Excel template.

The template content is the same for all suppliers. The attachment name changes to identify the supplier.

This naming convention helps the team identify, store and use the completed files when suppliers return them.

#### Main steps

1. Start the workflow manually.
2. Read supplier items from the SharePoint list.
3. Process each supplier item separately.
4. Retrieve the common Excel template.
5. Send a personalized email with the attachment named after the supplier.
6. Update the SharePoint item.
7. Execute a Delay action before continuing.

The exact fields updated and the purpose and duration of the delay remain to be documented.

#### Operational scale

- Used approximately **once per month**
- Approximately **200 emails per monthly batch**

#### Technology

- Microsoft Power Automate cloud flows
- SharePoint list
- SharePoint file storage
- Outlook email action: `Send an email (V2)`
- List update and Delay actions

#### Scope boundary

This workflow distributes the template.

It does not claim to automatically receive, save, validate or process completed files returned by suppliers.

It also does not generate supplier-specific workbook content: personalization applies to the email and attachment name.

## Testing approach

Before sending to suppliers, I tested the workflows using my own email address and the addresses of several colleagues.

Received messages were checked before the recipient data was switched to the actual supplier email addresses.

The recipient addresses were then updated for business use.

This describes the practical testing approach. It is not a claim of complete scenario coverage or a formally measured error rate.

## Business value and evidence

| Workflow | Supported activity | Reported scale |
|---|---|---|
| Missing-document notifications | Consolidated, supplier-specific document requests | Approximately 100 emails covering 1,000 missing items per month |
| Excel template distribution | Personalized delivery of a common supplier form | Approximately 200 emails per month |

The figures are approximate and based on the author’s account of operational use.

No measured time-saving, response-rate improvement or financial benefit is claimed.

The approximately 50,000-record backlog and approved 200-hour overtime budget belong to the separate SAP automation project. They are not outcomes of these cloud workflows.

## Limitations and risks

- Users must prepare and check current input data before starting a run.
- Incorrect supplier identifiers or recipient addresses can lead to incorrect delivery.
- Supplier-specific data must be checked to prevent disclosure to the wrong recipient.
- Duplicate rows and repeated runs may create duplicate emails unless appropriate safeguards are in place.
- Duplicate-send protection has not yet been confirmed in this documentation.
- A successful email action does not by itself confirm delivery, receipt or a supplier response.
- Connector limits, permissions and tenant configuration can affect execution.
- Detailed failure recovery, logging and retry behavior remain to be documented.
- No automatic monthly schedule is claimed: the workflows are manually triggered.

## Confidentiality

Permission to publish descriptions of these projects has been confirmed by the author.

Public examples must still exclude:

- Real supplier names, identifiers and email addresses
- Production document requests and material data
- Internal SharePoint URLs and file paths
- Connection details, credentials and tenant identifiers
- Original business spreadsheets and recipient lists

Future examples will use synthetic data and reserved example addresses such as `supplier01@example.com`.

Original presentation files and production flow exports are not included in the initial version.

## Proposed improvements

The following are proposals, not confirmed existing features:

- Validate recipient addresses and supplier identifiers before sending
- Provide a preview or test mode using non-production recipients
- Add explicit protection against duplicate sends
- Record run identifiers and per-recipient outcomes
- Document partial-failure recovery and controlled retries
- Add test cases for missing addresses, duplicate records and empty datasets
- Measure preparation, sending and exception-handling effort against the manual process

## Repository roadmap

The initial version contains this project overview.

Planned documentation additions:

- Polish README
- Detailed English and Polish project descriptions
- Sanitized workflow diagrams
- Synthetic input examples
- Documented test cases
- Confirmed logging and error-handling behavior
- Additional cloud automation case studies

## Related project

[SAP Process Automation](https://github.com/krzysztof-ulman/sap-process-automation)

A separate case study covering three Power Automate Desktop workflows supporting SAP Fiori processing and backlog reduction.

The repository may remain private while its publication review is in progress.
## Additional Automations

### Daily Report Attachment Processing

**Problem:** A daily report attachment had to be saved manually before it could be used by Power Query.

**Solution:** The workflow saves the attachment from an incoming shared-mailbox email to SharePoint and moves the email to the appropriate folder.

**Scope:** Automates attachment storage and email organization. Automatic Power Query refresh is not claimed.

<img width="434" height="527" alt="image" src="https://github.com/user-attachments/assets/db3438f4-6cbe-4b55-b1e8-559098f92329" />


### File Handoff and Processing Count

**Problem:** Incoming files had to be moved manually to the folder used by an existing processing robot, and the transferred items had to be counted.

**Solution:** The workflow places files in the processing folder and records each item in an Excel table for automatic counting.

**Scope:** Automates file handoff and tracking, not the robot’s processing logic.

<img width="535" height="641" alt="image" src="https://github.com/user-attachments/assets/3e70f12d-af77-4f99-bb53-8871de3b1279" />

## Knowledge Sharing and Project Leadership

Since this year, I have led a 10-person Power Automate group within the Finance Lab initiative.

I run weekly sessions with finance colleagues, demonstrate workflows I have developed and help participants create automation solutions for their teams.
## Author

**Krzysztof Ulman**
