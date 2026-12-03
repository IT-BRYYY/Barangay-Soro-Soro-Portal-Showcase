<img src="assets/portal-logo.png" alt="Barangay Soro Soro seal" width="76">

# Barangay Soro Soro Resident Portal

**A resident services and staff review portal for Barangay Soro Soro in Biñan City, Laguna.**  
BSIT capstone at Trimex Colleges · Java 21 · Spring Boot · Thymeleaf · PostgreSQL

A resident applying for a barangay clearance has two different questions: *Was my request approved?* and *Can I pick it up today?* The portal tracks those steps separately. A resident can check what to bring, submit an eligible request online, ask staff a question, and follow the same reference number through collection at the barangay hall.

[Open the live portal](https://sorosoroservices.com) · [Follow a clearance request](#follow-a-clearance-request) · [Backend design](#backend-design) · [Testing](#testing)

<!-- When the public capstone walkthrough is ready, add its video link beside the live portal link. -->

![Resident dashboard with service shortcuts and the progress of a document request](screenshots/01-resident-dashboard.png)

## The problem behind the project

A list of online forms only covers the first part of a barangay transaction. Someone applying for a clearance needs to know which originals to bring. A scholarship applicant may need to replace one unreadable document. At the counter, staff need to know whether an ID is still pending, already printed, or already collected.

This capstone connects those decisions across two workspaces. Residents see their own requests, instructions, and notifications. Barangay staff review supporting records, record decisions, and prepare reports. The hall remains responsible for in-person identity checks, original-document verification, and physical release.

## Follow a clearance request

### 1. Choose the document and see its requirements

The resident selects **Barangay Clearance** from the dropdown. The page shows the originals to bring, whether the request can start online, and any document-specific guidance. Other selections can show upload requirements, direct the resident to a dedicated application, or explain how to apply at the hall.

![Barangay Clearance selected, with its requirements beside the resident guide](screenshots/02-clearance-requirements.png)

### 2. Find the pending request in the admin queue

Submitting the form creates a reference such as `DOC-000001`. Staff can use it to find the same application when a resident follows up. The queue shows the document, purpose, status, and actions available at that stage.

![Admin review queue with the pending clearance request and its checklist action](screenshots/03-admin-queue.png)

### 3. Verify the checklist

The checklist belongs to the individual request. Staff can see which originals require an in-person check, record what they verified, and place a review on hold when a question remains. Approval also requires the reviewer to confirm the applicant’s identity and authority to receive the document.

![Request-specific clearance checklist showing the original-document review items](screenshots/04-review-checklist.png)

### 4. See the decision after signing back in

The resident’s history shows the saved decision beside the original reference. **Approved** means staff completed their review. **Ready for Pickup** is a later update, followed by **Claimed** when staff record collection.

![Approved clearance in the resident's request history with pickup and collection still ahead](screenshots/05-approved-history.png)

The approval also creates a resident notification. The message identifies the request and explains that a separate update will announce pickup.

![Resident notification with the approval message and matching document reference](screenshots/06-notifications.png)

### 5. Ask staff when instructions are unclear

A resident can ask what to bring before making a trip. In this example, the resident asks about pickup and barangay staff reply in the same conversation.

![Resident question about pickup with the staff reply in the document help conversation](screenshots/07-staff-conversation.png)

## How staff maintain document services

Staff manage the document catalogue from the admin workspace. Each entry can have its own application mode, requirements, and instructions. A request keeps the checklist created for it, so a reviewer can still see what the resident was asked to provide when they applied.

![Admin catalogue of document types, including online and hall-based services](screenshots/08-document-catalog.png)

## Other services in the portal

| Service | What the resident can do | What staff can do |
| --- | --- | --- |
| Barangay ID | Apply with a photo and track progress | Review the application and record approval, printing, and collection |
| Scholarships | Submit school documents and replace a requested file | Review the application, request a correction, and verify originals at the hall |
| Educational assistance | Read distribution notices and scholarship updates | Publish and revise announcement details |
| Community issues | Report a problem with a description, location, and optional photo | Review reports and track work through resolution or rejection |

### Barangay ID collection

Printing and collection are separate staff actions. The **Claimed** record below answers a practical counter question: has someone already collected this ID?

![Admin Barangay ID queue with a completed collection](screenshots/09-id-collection.png)

### Scholarship verification

In the demonstrated workflow, staff asked for a replacement report card. The resident submitted the replacement, the application returned to review, and staff verified the originals after online approval. The resulting **Verified** status is also used in the scholarship recipients report.

![Admin scholarship queue showing a verified application and its supporting document types](screenshots/10-scholarship-verification.png)

### Educational assistance and community issues

Residents can revisit a distribution notice and read scholarship updates from their education page.

![Resident education page with a sample school supply distribution announcement](screenshots/13-educational-assistance.png)

A streetlight report enters a different queue. The reviewer sees the issue category, description, and current status before deciding how to handle it.

![Staff issue-report queue with a fictional broken streetlight report](screenshots/14-issue-review.png)

## Staff dashboard and transaction reports

The admin dashboard brings work from the service queues into one place. Staff can see recent activity and open the corresponding module to review the underlying record.

![Admin dashboard summarizing recent service activity](screenshots/11-admin-dashboard.png)

**Generate Reports** combines service totals with the individual transactions behind them. Staff can filter by period and service, open the full printable register, or export CSV for further review.

![Report period and service filters above the transaction summary and register](screenshots/12-report.png)

For scholarships, the report lists the recipients verified during the selected period, including their reference, school, course or year level, and verification date.

![Verified scholarship recipient in the printable report with a fictional college and reference](screenshots/15-verified-recipients.png)

## Backend design

| Decision | Implementation |
| --- | --- |
| Keep approval and notification together | The Spring approval handler updates the request and saves the resident notification within one database transaction. Both use the same request reference. |
| Handle a repeated submission | The document intake flow checks the resident’s submission token for an existing request. Retrying a completed submission can return the existing record. |
| Detect competing edits | Document requests carry a JPA version field. When two actions operate on the same version, a conflicting save can be detected. |
| Preserve document-specific requirements | The catalogue defines the current rules. Intake creates checklist records for the selected service and application details. |
| Limit access to supporting files | Evidence requests go through application handlers that check the signed-in user’s access. Document checklist downloads use short-lived signed links. |
| Keep reports useful as the register grows | The on-screen register uses pages of 50 transactions. Staff can open the complete printable report or export the selected period to CSV. |

## Architecture and deployment

| Layer | Technology and responsibility |
| --- | --- |
| Web interface | Thymeleaf templates, CSS, and JavaScript render separate resident and admin workspaces. |
| Application | Java 21 and Spring Boot handle form submissions, service rules, and request transitions. |
| Access control | Spring Security manages sign-in, role-based routes, and CSRF protection for forms. |
| Persistence | PostgreSQL stores requests, checklist items, notifications, and review records. Spring Data JPA and parameterized SQL support transactional work and reporting. |
| Deployment | The application is packaged with Docker and deployed on Render with a custom domain. |

## Testing

The private project was exercised with fictional accounts and disposable PostgreSQL databases. Verification included both the browser actions and the records visible after a fresh sign-in.

| Check | Recorded result |
| --- | --- |
| Maven suite | 22 tests passed with zero skipped, including application startup against PostgreSQL. |
| Controller route sweep | 101 routes exercised: 49 GET and 52 POST. The sweep included missing fields and absent records. No HTTP 5xx responses were observed. |
| Cross-role browser workflows | Resident clearance submission, admin approval, and resident sign-in with the saved status and notification. Separate checks covered ID collection and scholarship correction through final verification. |
| Report consistency | A fixture with 125 historical transactions produced pages of 50, 50, and 25. The full printable register and CSV contained the same set of references. |

## About this showcase

This public repository contains the project overview, portal logo, and screenshots captured from a local demonstration with fictional resident records. Application source code, resident records, and uploaded documents are kept private.

```text
README.md
assets/portal-logo.png
screenshots/
```

## Developer

**Mark Bryan Prieto** · BS Information Technology, Trimex Colleges  
Java backend development · Spring Boot · PostgreSQL

[GitHub profile](https://github.com/IT-BRYYY)
