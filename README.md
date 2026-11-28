<img src="assets/portal-logo.png" alt="Barangay Soro Soro" width="84">

# Barangay Soro Soro Resident Portal

**Trimex Colleges · BSIT capstone**
Java 21 · Spring Boot · Spring Security · Thymeleaf · PostgreSQL

A resident applying for a clearance needs to know two things: **has the barangay approved it, and is it ready to collect?** The portal tracks those as separate steps. Residents submit requests online and follow them by reference number. Staff use a separate queue to review requests, mark documents ready for pickup, and record collection.

[Open the resident portal](https://sorosoroservices.com)

## Follow one clearance request

A resident needs a barangay clearance for a job application. They choose **Barangay Clearance**, enter the purpose and contact number, and receive a reference such as `DOC-000001`. Staff can search for that same reference when the resident follows up.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Pending : Resident submits
    Pending --> Cancelled : Resident cancels
    Pending --> Rejected : Staff decline
    Pending --> Approved : Staff approve
    Approved --> ReadyForPickup : Document prepared
    ReadyForPickup --> Claimed : Resident collects
```

Approval creates a notification tied to the same reference. When the resident signs back in, their history shows the current status. Staff can mark the document claimed only after it reaches **Ready for Pickup**.

## Engineering decisions behind the workflow

| Situation | How the backend handles it |
| --- | --- |
| A resident double-clicks Submit | Within one application instance, submissions from the same resident are serialized. A matching pending request with the same document type and purpose in the preceding 15 seconds is treated as a repeat. |
| Two staff members review the same request | The approval handler requires a pending request. A JPA version field detects a conflicting write if both staff members loaded the same version. |
| A resident returns after staff approve a request | The approval handler saves the status change and the resident’s notification in one PostgreSQL transaction. The history page loads requests for the signed-in username. |
| A resident submits another request while several are waiting | The backend checks the pending count before saving. Once the resident has five pending document requests, it asks them to wait or cancel one. |

## Services across the portal

| Service | Resident experience | Staff workspace |
| --- | --- | --- |
| Barangay documents | Request a certificate, clearance, or certificate of indigency and track pickup | Search requests, review them, and record collection |
| Barangay ID | Submit an application with a photo and follow its status | Review applications and track printing and collection |
| Community issues | Submit an issue report and follow its progress | Review reports and record a resolution or rejection |
| Education | View assistance announcements and submit scholarship documents | Manage announcements, review applications, and request resubmission |

## Deployment

The Spring Boot application serves the Thymeleaf pages and handles form submissions. Spring Security controls access to resident and admin areas. Spring Data JPA stores application records in PostgreSQL. The portal is deployed on Render with a custom domain.

<!-- After the private workflow passes, extract its four PNGs into screenshots/ and remove the comment markers around the gallery below.

## Document approval walkthrough

![Resident completes the certificate request form](screenshots/01-request.png)

![Admin reviews the pending certificate request](screenshots/02-review.png)

![Resident request history shows the approved request](screenshots/03-approved.png)

![Approval notification identifies the same document reference](screenshots/04-notification.png)

-->
