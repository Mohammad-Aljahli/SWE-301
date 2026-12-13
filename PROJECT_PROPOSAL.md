# 4.1 Team Information

**Project title:** Subscription & Storage Manager  
**Group letter:** GROUP E  
**Team members:** Saleh Alhajri, Mohammad Aljahli, Mohamed Alaaeldin Daoud  
**GitHub repository URL:** https://github.com/Mohammad-Aljahli/SWE-301

**One-sentence summary:** A web-based application that helps users manually track digital subscriptions, renewal dates, recurring costs, and cloud-storage usage in one place.

# 4.2 Problem and Users

People often subscribe to several digital services, such as entertainment platforms, productivity applications, and cloud-storage providers. Information about renewal dates, recurring charges, and available storage may be spread across separate provider accounts, emails, or personal notes. This makes it harder to review all subscriptions together, estimate monthly expenses, and identify approaching renewals.

The proposed project focuses on the inconvenience of tracking this information across different locations. It does not require access to real financial accounts or provider credentials.

The problem matters to individuals who manage multiple subscriptions and want a clearer view of their recurring commitments. A missed renewal date can result in an unexpected charge, while unclear storage information can make it difficult to plan usage.

The system will provide a single dashboard where users enter and maintain their own records. For the semester prototype, all entries will use simulated data, and storage usage will be recorded manually rather than fetched from external services.

The two main actors are:

- **User:** Manages subscription and storage records.
- **Administrator:** Maintains demonstration accounts and sample data for the planned prototype.

The administrator will not access real subscription credentials or payment information.

# 4.3 Existing Solutions

The following comparison considers common subscription-management practices and existing commercial solutions relevant to the proposed system.

| Existing process or solution | Useful features | Limitation for the proposed users | Source |
|---|---|---|---|
| Manual tracking through provider pages, emails, or personal spreadsheets | Users can manually record dates and costs without providing third-party account access. | Information may be fragmented across multiple locations, requiring manual review and calculations. | Illustrative current-process scenario; direct user validation remains pending. |
| Rocket Money | Subscription and spending-management features. | Its broader financial-management approach may exceed the requirements of a lightweight classroom prototype focused on manually entered records. | https://www.rocketmoney.com/ |
| Google One | Google-account storage management and storage-plan information. | Primarily focuses on storage within Google's ecosystem rather than a manually maintained overview of subscriptions across multiple providers. | https://one.google.com/ |

## Current-Process Analysis

A typical manual subscription-management workflow involves checking individual service accounts for renewal dates and prices, reviewing confirmation emails, and separately checking cloud-storage usage.

When information is maintained across different locations, users may need additional time to consolidate records and estimate recurring expenses.

This analysis represents an illustrative workflow used to motivate the proposed system. It is not presented as a completed formal interview, survey, or independently verified user study. Direct user feedback would provide additional validation of these assumptions.

**Comparison findings:** The proposed system focuses on a small combined dashboard for manually entered subscription costs, renewal dates, and storage figures. It is not intended to replace the complete capabilities of established financial-management or cloud-storage products.

The external product comparisons are preliminary and should be confirmed against the official product information.

# 4.4 Proposed Solution and Justification

The Subscription & Storage Manager will be a small web application in which a user can create and maintain subscription records, including service name, price, billing interval, and next renewal date.

It will display upcoming renewals and calculate an estimated monthly total from saved subscription records. Users can also record a cloud-storage service's total capacity and used capacity, then view the resulting usage percentage.

All information will be entered manually using simulated data.

The proposed dashboard addresses the inconvenience of reviewing multiple sources by presenting these records together. Its deliberately narrow scope avoids bank connections, automated billing, provider-account access, and live storage synchronization.

A three-student team can build a small prototype using standard web-development tools and reusable interface components.

The initial Sprint 1 implementation uses browser-based local storage. A server-side database and additional system capabilities remain part of the planned future architecture.

# 4.5 Scope and Workflows

## Project Scope

| In scope | Out of scope |
|---|---|
| Create, view, edit, and delete manually entered subscription records | Bank or payment-card connections |
| Display upcoming renewal dates | Automated subscription cancellation or payment processing |
| Calculate an estimated monthly subscription total | Direct login to third-party subscription accounts |
| Record storage capacity and used storage for cloud services | Live cloud-storage synchronization or file access |
| Display storage usage percentages | Mobile-native application or AI-based recommendations |
| Use simulated accounts and demonstration data | Real confidential, financial, or personal datasets |

## Main Workflows

| Workflow | Main actor and goal | Expected outcome |
|---|---|---|
| 1. Manage a subscription | User enters a service name, price, billing interval, and renewal date, then saves or updates the record. | The subscription record is stored and shown in the user's list. |
| 2. Review renewals and costs | User opens the dashboard to see upcoming renewal dates and an estimated monthly subscription total. | The dashboard shows the recorded renewal schedule and calculated cost. |
| 3. Track cloud-storage usage | User enters or updates used and total capacity for a cloud-storage service and opens the storage overview. | The storage record is saved and its usage percentage is displayed. |

# 4.6 Initial Requirements

## Functional Requirements

| ID | Functional requirement | Priority |
|---|---|---|
| FR-01 | The system shall allow a user to create a subscription record containing a service name, price, billing interval, and next renewal date. | Must |
| FR-02 | The system shall allow a user to view their saved subscription records. | Must |
| FR-03 | The system shall allow a user to edit an existing subscription record. | Must |
| FR-04 | The system shall allow a user to delete an existing subscription record. | Must |
| FR-05 | The system shall display saved subscriptions in ascending order of next renewal date. | Must |
| FR-06 | The system shall calculate and display an estimated monthly total by converting saved subscription prices to monthly equivalents. | Must |
| FR-07 | The system shall allow a user to create or update a storage record containing service name, used capacity, and total capacity. | Must |
| FR-08 | The system shall calculate and display the storage usage percentage for each saved storage record. | Must |

## Non-Functional Requirements

| ID | Category | Measurable requirement |
|---|---|---|
| NFR-01 | Performance | With a demonstration dataset of 50 subscriptions and 20 storage records, the dashboard shall load within 2 seconds in at least 9 of 10 local test runs on the agreed test device. |
| NFR-02 | Usability | At least 4 of 5 test participants shall successfully add a subscription and find its renewal date without assistance within 3 minutes. |
| NFR-03 | Data integrity | The system shall reject all 10 predefined invalid storage inputs in the agreed test set, including negative capacities, zero total capacity, and used capacity greater than total capacity. |

These requirements define the intended system capabilities and measurable acceptance targets. Requirements outside the current Sprint 1 scope remain subject to implementation and testing in future increments.

# 4.7 Development Approach

The team will use **incremental development**.

The initial requirements define a manageable core, but user feedback may reveal changes needed in the dashboard layout and record-entry forms.

Developing the system in small increments allows the team to test essential functions early and refine later features without waiting until the entire prototype is complete.

The planned development increments are:

1. **Increment 1:** Subscription data structure, input validation, subscription entry form, and display of saved subscription records.
2. **Increment 2:** Subscription editing and deletion, renewal ordering, and monthly-cost calculations.
3. **Increment 3:** Cloud-storage records, storage validation, and usage percentages.

Each increment should be reviewed and tested before subsequent functionality is added.

The main risks are limited semester time, unclear user expectations, and incorrect date or capacity calculations. Early reviews and focused tests will help address these risks.

## Sprint 1

**Planned sprint dates:** November 15, 2026 to November 28, 2026.

The initial increment focuses on establishing the subscription-record workflow through four selected GitHub issues.

| Issue | Description | Assigned member |
|---|---|---|
| #1 | Subscription Data Structure | Mohammad Aljahli |
| #2 | Input Validation | Mohammad Aljahli |
| #3 | Add Subscription Form | Mohamed Alaaeldin Daoud |
| #4 | Display Subscriptions | Saleh Alhajri |

Issues #1 through #4 are recorded as Done in the current Sprint 1 documentation. Issues #5 through #10 remain in the Product Backlog for future development.

The sprint dates represent the planned sprint period. Actual repository contributions and subsequent refinements are recorded separately through GitHub commit history.

The team uses GitHub to organize project documentation, source code, task assignments, and development history.

- [Sprint 1 Plan](SPRINT_1_PLAN.md)
- [GitHub Issues](https://github.com/Mohammad-Aljahli/SWE-301/issues)
- [GitHub Project Board](https://github.com/users/Mohammad-Aljahli/projects/2/views/1)

# 4.8 Team Plan and Risks

## Coordinator Roles

| Role | Team member | Responsibility |
|---|---|---|
| Process and Project Coordinator | Saleh Alhajri | Coordinate schedule, task tracking, and repository progress. |
| Requirements and Design Coordinator | Mohammad Aljahli | Coordinate requirement reviews, workflows, and interface planning. |
| Implementation and Quality Coordinator | Mohamed Alaaeldin Daoud | Coordinate implementation, integration, and testing. |

The coordinator roles organize responsibilities rather than isolate individual work. Team members may contribute to multiple project activities, including documentation, planning, design, implementation, and review.

## Milestones

| Milestone | Main planned output | Coordinator |
|---|---|---|
| 1. Proposal | Project proposal and initial requirements | Saleh Alhajri |
| 2. Requirements and models | Refined requirements and system models | Mohammad Aljahli |
| 3. Design and initial prototype | Initial design and working subscription-record prototype | Mohamed Alaaeldin Daoud |
| 4. Final prototype, testing, and presentation | Integrated prototype, test evidence, and presentation | Mohamed Alaaeldin Daoud |

## Risks

| Risk | Impact | Planned response |
|---|---|---|
| Requirements change after development begins | High | Review the three workflows with potential users and prioritize Must requirements. |
| Incorrect renewal or monthly-cost calculations | High | Define billing-interval rules and test monthly and annual subscriptions with known expected results. |
| Inaccurate or sensitive data entered into the prototype | Medium | Use only simulated data, validate numerical inputs, and avoid collecting provider credentials or payment details. |

# 4.9 Sources, AI Use, and Contributions

## Sources

- SWE301 Assignment 1: *Project Proposal and Initial Requirements*, instructor-provided assignment document.
- Rocket Money official website: https://www.rocketmoney.com/
- Google One official website: https://one.google.com/
- Illustrative current-process analysis described in Section 4.3.
- Project repository and GitHub commit history.
- Project documentation and Sprint 1 source code.

## Generative AI Use

ChatGPT was used to assist with drafting, organizing, and refining project documentation, as well as supporting prototype development.

The team remains responsible for reviewing the generated material, validating requirements, understanding the implementation, testing functionality, and ensuring that the submitted work accurately reflects the project and complies with the course policy.

AI assistance serves as a supporting resource within the development process and does not replace the team's responsibility for understanding and evaluating the submitted work.

## Team Contributions

All three team members contributed to the project through different development and documentation activities.

The following records provide representative examples of their documented GitHub contributions. They are not intended to provide an exhaustive account of every activity performed by each member.

| Member | Actual contribution and GitHub evidence |
|---|---|
| Saleh Alhajri | Project proposal development, documentation updates, and Sprint 1 implementation contributions. [Proposal update](https://github.com/Mohammad-Aljahli/SWE-301/commit/5a13d40), [Sprint 1 implementation](https://github.com/Mohammad-Aljahli/SWE-301/commit/e86998d). |
| Mohammad Aljahli | Repository setup, Sprint 1 planning, mobile interface improvements, and project documentation updates. [Repository initialization](https://github.com/Mohammad-Aljahli/SWE-301/commit/a6f509e), [Sprint planning](https://github.com/Mohammad-Aljahli/SWE-301/commit/7bef80e), [Mobile layout](https://github.com/Mohammad-Aljahli/SWE-301/commit/5e9fe1a), [Sprint plan update](https://github.com/Mohammad-Aljahli/SWE-301/commit/4d807f4). |
| Mohamed Alaaeldin Daoud | Project proposal contributions, system modeling, architecture documentation, and README updates. [Proposal update](https://github.com/Mohammad-Aljahli/SWE-301/commit/14b1ac6), [System architecture](https://github.com/Mohammad-Aljahli/SWE-301/commit/3cff0e6), [Documentation update](https://github.com/Mohammad-Aljahli/SWE-301/commit/ba457a0). |

Additional contributions are documented in the [GitHub commit history](https://github.com/Mohammad-Aljahli/SWE-301/commits/main/).

## Project Resources

- [GitHub Repository](https://github.com/Mohammad-Aljahli/SWE-301)
- [GitHub Project Board](https://github.com/users/Mohammad-Aljahli/projects/2/views/1)
- [Sprint 1 Plan](SPRINT_1_PLAN.md)
- [System Models and Architecture](SYSTEM_MODELS_AND_ARCHITECTURE.md)
- [Presentation Guide](PRESENTATION.md)
- [Live Website](https://mohammad-aljahli.github.io/SWE-301/)

## Project Status

The current Sprint 1 increment focuses on subscription-record creation, input validation, local storage, and displaying saved subscription records.

The live demonstration provides access to the initial prototype through GitHub Pages.

Additional functionality, including subscription editing and deletion, renewal ordering, monthly-cost calculations, cloud-storage management, and server-side architecture, remains planned for future increments.

The project documentation distinguishes between the current implementation and the intended full system scope.

Final verification includes reviewing external references, obtaining direct user evidence where required, confirming prototype functionality, reviewing team contributions, and ensuring that the instructor has access to the repository.
