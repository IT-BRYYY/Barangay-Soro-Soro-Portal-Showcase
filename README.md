<img src="assets/portal-logo.png" alt="Barangay Soro Soro seal" width="76">

# Barangay Soro Soro Resident Portal

**A resident services and staff review portal for Barangay Soro Soro in Biñan City, Laguna.**  
BSIT capstone at Trimex Colleges · Java 21 · Spring Boot · Thymeleaf · PostgreSQL

A resident applying for a barangay clearance has two different questions: *Was my request approved?* and *Can I pick it up today?* The portal tracks those steps separately. A resident can check what to bring, submit an eligible request online, ask staff a question, and follow the same reference number through collection at the barangay hall.

[Open the live portal](https://sorosoroservices.com) · [Follow a clearance request](#follow-a-clearance-request) · [Request lifecycle](#document-request-lifecycle) · [Backend design](#backend-design) · [Testing](#testing)

<!-- When the public capstone walkthrough is ready, add its video link beside the live portal link. -->

![Resident dashboard with service shortcuts and the progress of a document request](screenshots/01-resident-dashboard.png)

## The problem behind the project

A list of online forms only covers the first part of a barangay transaction. Someone applying for a clearance needs to know which originals to bring. A scholarship applicant may need to replace one unreadable document. At the counter, staff need to know whether an ID is still pending, already printed, or already collected.

This capstone connects those decisions across two workspaces. Residents see their own requests, instructions, and notifications. Barangay staff review supporting records, record decisions, and prepare reports. The hall remains responsible for in-person identity checks, original-document verification, and physical release.

## User roles and shared records

| Role | Account access | Day-to-day work |
| --- | --- | --- |
| Resident | Registers against an existing entry in the barangay resident master list and gives privacy consent. | Starts applications, supplies evidence, reads staff replies, and tracks personal requests by reference. |
| Barangay administrator | Signs in through the admin entrance with a provisioned staff account. | Maintains the master list and service catalogue, reviews applications, records verification and release, and generates reports. |

Both sides work from the same application record. When a reviewer requests a replacement report card, the resident sees the correction against their existing scholarship application. The reference stays useful throughout the exchange.

## Main application modules

| Module | What it handles |
| --- | --- |
| Resident accounts and master list | Staff maintain resident records. Registration matches an applicant to a record and links the new account to it. |
| Document catalogue and intake | Staff define services, online or hall-based instructions, required copies, and originals. The resident’s selection determines the form. |
| Document review and release | Staff resolve individual checklist items, request replacements, record holds, approve eligible requests, and confirm collection. |
| Resident support | Residents can ask a general document question or discuss an item within a particular application. |
| Barangay ID | Photo-based applications move through staff review, printing, and collection. |
| Scholarships and assistance | Applicants supply school records for review. Staff can request corrections, verify originals, and publish distribution announcements. |
| Community issue reporting | Residents submit a category, description, and location. Staff can mark work in progress, record a resolution, or reject a report. |
| Notifications and reporting | Residents receive updates tied to their requests. Staff can inspect transaction references behind service totals and export a selected period. |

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

### Document Request Lifecycle

```mermaid
stateDiagram-v2
    direction TB
    PENDING --> APPROVED: Staff approve after checklist review
    APPROVED --> READY_FOR_PICKUP: Staff mark document ready
    READY_FOR_PICKUP --> CLAIMED: Staff confirm collection
    PENDING --> REJECTED: Staff reject request
    PENDING --> CANCELLED: Resident cancels request
```

A request can stay **Pending** while staff wait for an original or a replacement copy. A hold records why review stopped. Resolving the issue lets staff resume work on the same application. At collection, staff confirm the recipient and the system records who released the document and when.

### 5. Ask staff when instructions are unclear

A resident can ask what to bring before making a trip. In this example, the resident asks about pickup and barangay staff reply in the same conversation.

![Resident question about pickup with the staff reply in the document help conversation](screenshots/07-staff-conversation.png)

## How staff maintain document services

Staff manage the document catalogue from the admin workspace. Each entry can have its own application mode, requirements, and instructions. A request keeps the checklist created for it, so a reviewer can still see what the resident was asked to provide when they applied.

![Admin catalogue of document types, including online and hall-based services](screenshots/08-document-catalog.png)

### How different requirements work

| Situation | Resident experience | Staff decision |
| --- | --- | --- |
| A business clearance is a renewal | Selecting renewal can reveal a requirement for the previous clearance. | Review the renewal evidence on that request’s checklist. |
| More than one document is acceptable | A configured group can let the resident choose one of several supporting documents. | Check the supplied alternative against the applicable rule. |
| A resident lacks a required copy | The resident can explain the missing item and send a note for review. | Request a replacement or record the reason for accepting an alternative. |
| A service starts at the hall | The catalogue can list the originals, purpose, and visit instructions before the resident travels. | Verify identity, records, and eligibility in person. |

Fees, processing times, and required evidence belong to each catalogue entry. When a fee or time has not been entered, the page directs the resident to confirm it with staff. The catalogue shown here contains demonstration settings.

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

### A draft, a submitted request, and a later catalogue edit

Consider a resident halfway through an application when the connection drops. The draft stores the selected service, purpose, contact details, and requirement notes. A revision check prevents a stale browser tab from silently overwriting a newer draft. Local files may need to be selected again after a reload.

At submission, the server evaluates the rules for that service and creates checklist items tied to the request. This distinction matters when staff later change a requirement: a reviewer opening an older request still sees its original checklist. A retry carrying the same resident’s completed submission token can resolve to the existing reference.

### Evidence review and accountability

Reviewing an uploaded copy and checking an original at the counter are separate actions. Staff can ask for one file again and explain what the resident needs to correct. The checklist records the reviewer or verifier, while the request records who approved it and who released it. A resident can follow the decision through their own history and notifications.

Document evidence downloads check the signed-in account’s access to the request. When the hall configures a retention period, the system can retain eligible file versions and schedule their expiry after closure. The actual duration is a deployment setting based on the hall’s written policy.

## Account security and recovery

- **Registration.** The portal checks the submitted name, birth date, and address against the resident master list. A successful registration links the account to an unclaimed record.
- **Sign-in.** Spring Security handles session-based authentication, BCrypt password hashes, role checks, and CSRF protection on forms. Repeated failed login attempts can temporarily lock further attempts.
- **Recovery.** The recovery flow checks the resident record, its linked username, and the contact number supplied at registration. After verification, the resident receives a short-lived, single-use reset token in the browser.
- **Password changes.** A signed-in resident can change their password using the current one. The reset workflow saves the replacement password and consumes the recovery token in one transaction.

## Frontend experience

The two workspaces use server-rendered Thymeleaf pages. On the resident side, selecting a document updates its requirements in place. The form shows which originals to bring and which copies to upload. Residents can choose a file or use the photo option on supported devices, then follow progress through a reference and status label.

On the admin side, status tabs separate pending work from completed transactions. Staff can narrow the document queue by type, unread updates, or missing requirements, then open the checklist from the matching row. The report screen has a paginated view for browsing and a complete register for printing.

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

### Continuous integration

The private project includes a GitHub Actions browser workflow that starts the application with a disposable PostgreSQL service and fictional accounts. It excludes the resident CSV from the test application. A browser signs in as a resident, submits through the actual form, and then signs in as an admin to review the saved request. A fresh resident session checks the resulting status and notification.

The recorded Maven results and route sweep above come from local verification. The route sweep also sent incomplete forms and requested absent records to check how the application handled those cases.

## Service modes and project scope

**Online intake.** Residents can start eligible applications, submit the requested copies, and follow up through the portal. Staff determine whether the checklist is complete enough to approve.

**Hall-based verification and release.** Services such as the first-time jobseeker certification can direct the resident to the hall. For configurable certificate issuance, staff supply approved wording, signatory details, and the hall’s numbering format. Physical signatures, seals, and handover remain part of the hall’s procedures.

**Deployment.** This capstone serves one barangay. Its catalogue, resident master list, staff decisions, and reports belong to that operation. Another hall would need its own resident data, service rules, and issuance settings.

## About this showcase

This public repository contains the project overview, portal logo, and screenshots captured from a local demonstration with fictional resident records. Application source code, resident records, and uploaded documents are kept private.

```text
README.md
assets/portal-logo.png
screenshots/
```

---

## 🎯 Project Purpose

The Barangay Soro Soro Resident Portal was developed as a BSIT capstone at Trimex Colleges to make local services easier to access for residents of Barangay Soro-Soro in Biñan City, Laguna. The study identified a practical problem: residents often had to visit the hall just to start a request or ask for an update, while staff spent time filing and searching for records. The portal aims to reduce those follow-up trips and give barangay officials a single place to review applications, respond to concerns, and report on the services they provide.

The research set four objectives:

1. **Document requests and Barangay IDs.** Let residents request eligible documents, apply for a Barangay ID, and check when to bring originals or collect the finished document.
2. **Scholarships and educational assistance.** Give students a way to submit scholarship requirements, follow their application status, and check assistance distribution announcements.
3. **GPS-based community issue reporting.** Let residents send a concern directly to barangay officials and pinpoint where it happened. For a broken streetlight, for example, the resident can mark the affected location on the map.
4. **Service and assistance reports.** Help staff review barangay transactions by day, week, month, year, or a custom date range, with individual records behind the totals.

### Engineering skills applied

The project gave me practical experience in ten areas:

1. Building resident and admin workflows with Java, Spring Boot MVC, and Thymeleaf.
2. Separating form handling, business rules, and PostgreSQL queries across controllers, services, and repositories.
3. Using Spring Security to enforce role permissions and checking ownership before serving a resident’s checklist or supporting file.
4. Modeling document-specific requirements, including originals to bring, copies to upload, and acceptable alternatives.
5. Saving a document approval and its resident notification together in one database transaction.
6. Using submission tokens to recognize retried requests and revision checks to detect stale edits.
7. Tracking review decisions, corrections, and collection against a stable reference number.
8. Building account registration against the resident master list and password recovery with expiring, single-use tokens.
9. Generating paginated transaction reports, full printable registers, and CSV exports from the same selected period.
10. Testing complete workflows with disposable PostgreSQL databases and separate browser sessions for residents and administrators.

The most useful test followed a single clearance from both sides of the counter: a resident submitted it, an administrator checked the originals and approved it, and the resident signed back in to find the decision and notification under the same reference.

---

## 👨‍💻 Developer

**Bryan — Aspiring Java Backend Developer**

Mark Bryan Prieto · BS Information Technology, Trimex Colleges

GitHub: [@IT-BRYYY](https://github.com/IT-BRYYY)

**Primary Technologies:** Java 21 · Spring Boot · Spring Security · Thymeleaf · Spring Data JPA · PostgreSQL

---

*Barangay Soro Soro Resident Portal — From a resident’s first request to verified pickup at the barangay hall.*
