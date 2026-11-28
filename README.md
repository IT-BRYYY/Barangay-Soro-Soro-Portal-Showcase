# Barangay Soro Soro Resident Portal

A BSIT capstone for requesting barangay services online. A resident can submit a document request, keep its reference number, and return to check when the document is ready for pickup. Barangay staff review requests from a separate admin workspace.

## A document request from submission to pickup

| Step | What the portal does |
| --- | --- |
| Submit | A signed-in resident chooses a certificate, clearance, or certificate of indigency and enters the purpose and contact number. The portal assigns a reference such as `DOC-000001`. |
| Review | An admin can search the queue by reference, open a pending request, and approve or reject it. |
| Notify | Approval saves the new status and a resident notification in the same database transaction. The message includes the document type and reference number. |
| Collect | Staff mark an approved document ready for pickup, then mark it claimed after collection. Residents can follow the status in their request history. |

## Backend implementation

- Java 21 and Spring Boot serve role-specific Thymeleaf pages. Spring Security handles sign-in and role-based access to the resident and admin areas.
- Spring Data JPA persists requests and notifications in PostgreSQL. The request history query uses the signed-in resident’s username.
- Document requests use optimistic locking to detect competing updates. The approval handler checks that the current status is pending before changing it.
- Submission validation checks the contact number and purpose length. A short duplicate-submission window handles accidental double-clicks, and each resident can have up to five pending document requests.

## Other portal services

Residents can apply for a barangay ID, report community issues, view educational assistance announcements, and submit scholarship applications. The admin workspace includes resident records, application review, issue follow-up, and reports.

## Example

A fictional resident requests a Barangay Certificate for school requirements. After staff approve request `DOC-000001`, the resident sees **Approved** beside that same reference. A separate **Ready for Pickup** update tells the resident when to visit the barangay hall.

<!-- After the private workflow passes, extract its four PNGs into screenshots/ and remove the comment markers around the gallery below.

## Document approval walkthrough

![Resident completes the certificate request form](screenshots/01-request.png)

![Admin reviews the pending certificate request](screenshots/02-review.png)

![Resident request history shows the approved request](screenshots/03-approved.png)

![Approval notification identifies the same document reference](screenshots/04-notification.png)

-->
