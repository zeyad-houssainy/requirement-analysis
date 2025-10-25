# Requirement Analysis in Software Development.

The objective of this project is to enhance a professional developer’s ability to:

    Master the principles and methodologies of Requirement Analysis in the software development lifecycle (SDLC).
    Efficiently translate project needs into structured documentation.
    Identify and categorize functional and non-functional requirements for scalable systems.
    Leverage tools like Draw.io for visual representation of system requirements.
    Establish clear acceptance criteria to ensure alignment with business and user goals.
    Apply best practices to produce industry-standard documentation and diagrams.

## What is Requirement Analysis?
Requirement Analysis is the disciplined process of discovering, analyzing, documenting, validating, and managing the needs and expectations for a software system. It translates business goals and user problems into clear, testable, and prioritized requirements that guide design, implementation, and testing.

## Why is Requirement Analysis Important?

- Alignment and shared understanding: Ensures stakeholders agree on scope, outcomes, terminology, and constraints, reducing ambiguity and preventing misinterpretation.
- Reduced rework and risk: Early clarity on needs and constraints surfaces conflicts and feasibility issues sooner, cutting costly rework and late-cycle surprises.
- Better planning and estimation: Well-scoped, prioritized requirements improve backlog quality, enable more accurate estimates, and support incremental delivery.
- Quality and testability: Clear, testable acceptance criteria guide development and QA, improving coverage and making “done” measurable.
- Traceability and accountability: Maintains links from business goals to features, design, tests, and releases—supporting audits, compliance, and progressive refinement.

Where it fits in the lifecycle:

- Initiation/Discovery: early elicitation and scoping to assess feasibility.
- Before and during Design/Implementation: refine, decompose, and validate requirements; keep them current as understanding evolves.
- Throughout Testing/Validation: acceptance criteria and traceability ensure coverage and correctness.

## Key Activities in Requirement Analysis

- Requirement Gathering
    - Collect high-level information about the problem space, business objectives, user segments, and constraints from existing sources (business plans, regulations, legacy docs, analytics, market research).
    - Identify stakeholders and define project boundaries (in-scope/out-of-scope), assumptions, and initial risks.
    - Outcomes: scope outline, stakeholder map, preliminary risk/assumption list.

- Requirement Elicitation
    - Engage stakeholders to uncover explicit and tacit needs via interviews, workshops, observation/shadowing, surveys, brainstorming, prototyping, and document analysis.
    - Ask clarifying questions to surface edge cases, constraints, and success metrics; capture conflicts and dependencies for resolution.
    - Outcomes: raw requirement statements, constraints, and candidate acceptance criteria.

- Requirement Documentation
    - Convert elicited information into clear, structured artifacts: SRS, user stories/use cases, acceptance criteria, glossary, and visuals (context/use-case/sequence/activity diagrams, data models, wireframes).
    - Ensure requirements are clear, unambiguous, testable, and versioned; record rationale, assumptions, and decisions.
    - Outcomes: baselined/living documentation ready for design, development, and testing.

- Requirement Analysis and Modeling
    - Normalize, de-duplicate, and prioritize; resolve conflicts; check feasibility and compliance with constraints/non-functionals.
    - Model behaviors, interactions, and data using use cases, workflows, state/sequence diagrams, and ER/data models; explore alternatives and trade-offs.
    - Outcomes: refined, prioritized, and modeled requirements aligned with business value and technical feasibility.

- Requirement Validation
    - Review requirements with stakeholders; run walkthroughs/prototypes to confirm shared understanding and fitness-for-purpose.
    - Verify that acceptance criteria are objective and map to test cases; establish traceability links to design and tests; manage feedback and changes.
    - Outcomes: agreed, testable requirements with sign-off/readiness for implementation.

## Types of Requirements

### Functional Requirements
Functional requirements define what the system must do—the concrete capabilities and behaviors visible to users and other systems.

Examples for the booking management project:

- Search and discovery: Users can search and browse hotels by location, dates, price, rating, and amenities; results are paginated and sortable, backed by Elasticsearch.
- Availability and inventory hold: The system checks real-time room availability and places a short-lived hold when a user proceeds to booking to prevent double-booking; holds expire automatically if payment isn’t completed.
- Booking flow: Collect guest details, select room type and quantity, compute total price (rates, taxes, fees, discounts), confirm booking, and generate a unique booking ID.
- Payments: Integrate with a third‑party payment gateway for authorization, capture, refunds, and chargebacks; ensure idempotent operations to avoid duplicate charges on retries.
- Hotel management (manager portal): Hotel owners can create/update hotel profiles, rooms, rates, photos, policies; updates propagate via the messaging queue to CDN/Elasticsearch for faster customer searches.
- Notifications: On booking creation/cancellation or new offers, send notifications to customers/managers via the notification consumer (e.g., Kafka).
- View bookings: Customers and managers can view current and historical bookings; recent data served via Redis cache, older records via Cassandra.
- Cancellations and modifications: Users can cancel or modify bookings according to policy; inventory is released or adjusted and refunds processed when applicable.
- Auditing: Record significant events and changes (booking lifecycle, payment status transitions, rate updates) for compliance and troubleshooting.

### Non-functional Requirements
Non-functional requirements describe how the system should be—its quality attributes and operational constraints.

Examples for the booking management project:

- Performance and responsiveness: Search API median < 150 ms and P95 ≤ 300 ms from edge; booking API P95 ≤ 500 ms under normal load; cache hit rate ≥ 80% for frequently accessed data.
- Availability and fault tolerance: Customer-facing services achieve ≥ 99.9% monthly uptime; no single point of failure; clusters (services, Elasticsearch, Redis) scale horizontally.
- Scalability: Handle seasonal traffic spikes with autoscaling; search service and CDN absorb read-heavy loads; booking service scales to sustain peak concurrent checkouts.
- Consistency model: Strong consistency for booking inventory and payments; eventual consistency acceptable for search/CDN updates (e.g., propagation within minutes).
- Security and compliance: TLS in transit, encryption at rest for sensitive data; RBAC and least privilege; PCI DSS controls for payment data; GDPR/CCPA-aligned data handling and user consent.
- Resilience and reliability: Retries with exponential backoff, circuit breakers for third-party gateways, idempotency keys for booking/payment endpoints, dead-letter queues in messaging.
- Observability: Centralized structured logs, metrics, and traces for all services; dashboards and alerts on SLOs (latency, error rate, saturation) with on-call procedures.
- Data retention and archival: Recent bookings stay in OLTP/Redis for fast access; older data offloaded to Cassandra/Hadoop for analytics and historical queries with documented retrieval SLAs.
- Accessibility and usability: Web/mobile clients meet WCAG 2.1 AA guidelines and provide localized content where applicable.
- Maintainability and deployability: Versioned APIs, backward-compatible changes, infrastructure-as-code, blue/green or canary deployments, and automated rollbacks.

## Use Case Diagrams
Use Case Diagrams are a UML technique for describing a system’s functional scope from the external user’s perspective. They show who interacts with the system (actors), what goals they achieve (use cases), and where the system boundary lies—focusing on what the system must do, not how it is implemented.

Key elements:

- Actors: External roles that interact with the system (e.g., customer, hotel manager, payment provider). Actors can be people, systems, or devices; primary actors initiate use cases, secondary actors provide supporting services.
- Use cases: Goal-oriented interactions that deliver value to an actor (e.g., Search Hotels, Make Booking, Take Payment, Manage Listings, View Bookings).
- System boundary: A box that defines what is inside the system versus external environment/integrations.
- Relationships:
    - Association: Links an actor to a use case they participate in.
    - Include: A use case that is always invoked by another (shared sub-flow, like Authenticate User).
    - Extend: An optional/conditional behavior that augments a base use case (e.g., Apply Discount extends Make Booking).
    - Generalization: Actor or use case specialization (e.g., Manager is a specialized Actor of User).

Benefits:

- Shared understanding: Simple, visual communication tool for business, product, and engineering to align on functional scope.
- Clear scope and boundaries: Makes it obvious what’s inside the system and which interactions rely on external services.
- Requirement discovery and validation: Surfaces missing scenarios, edge cases, and integrations early; clarifies terminology and goals.
- Test case derivation: Provides a foundation for deriving end-to-end scenarios and acceptance criteria per use case.
- Prioritization and release planning: Helps identify MVP versus optional extensions and dependencies across use cases.
- Traceability: Links high-level goals (use cases) to detailed requirements, designs, and test suites.

## Acceptance Criteria
Acceptance Criteria (AC) are precise, testable statements that define the boundaries of a requirement and the conditions under which it is considered satisfied. They turn abstract goals into observable outcomes, enabling consistent understanding across product, design, engineering, and QA.

Why AC matter:

- Clarity and alignment: Remove ambiguity by describing expected behavior and constraints in concrete terms.
- Testability and quality: Provide an objective basis for functional tests, UAT, and automation; make “done” measurable.
- Scope control: Define inclusion/exclusion rules and edge cases, reducing scope creep and rework.
- Traceability: Link requirements to tests and releases, supporting audits and change management.

Example: Checkout feature (booking management system)

User story: As a guest, I want to securely pay and confirm my booking so I can reserve my room(s).

Acceptance Criteria:

- Preconditions
    - A valid room selection, stay dates, and guest details are present.
    - An inventory hold exists for the selected room(s) and has not expired.
    - The price breakdown (base rate, taxes, fees, discounts) and total are displayed before payment.

- Payment and confirmation
    - The system processes payment via the third‑party gateway and receives a definitive success/failure outcome.
    - On success: a booking record is created with a unique booking ID; payment status is Captured (or Authorized when configured), and booking status is Confirmed; a confirmation page is shown with summary details.
    - On failure/decline: the user sees a clear error message without exposing sensitive details; no booking is created; the inventory hold remains until its TTL expires or is explicitly released.

- Idempotency and retries
    - If the user retries submission due to network error or reloads the page, the same idempotency key prevents duplicate charges and duplicate bookings; at most one booking is created per key.
    - Partial failures (e.g., payment success but booking write timeout) are reconciled automatically or flagged for manual resolution; the user receives a consistent outcome.

- Pricing and availability integrity
    - If pricing changes between selection and payment, the user is prompted to accept the updated price before proceeding.
    - If the inventory hold expires during checkout, the user is notified and must reselect availability; no charge is attempted.

- Notifications and records
    - On successful confirmation, a confirmation email/SMS is queued to the customer and a notification is sent to the hotel manager.
    - All key events (attempted payment, success/failure, booking creation, notifications) are logged for audit.

- Non-functional aspects
    - P95 end-to-end checkout latency ≤ 5 seconds under normal load.
    - Payment forms do not store raw card data; PCI-compliant tokenization is used; all traffic is over TLS.

Core deliverables:

- SRS or living documentation (e.g., in a wiki/backlog) with clear scope and definitions.
- User stories and acceptance criteria (e.g., in Gherkin or structured bullet points).
- Visual artifacts: context diagrams, use-case diagrams, sequence/activity diagrams, data models, and prototypes/wireframes.
- Traceability matrix linking requirements to tests and releases.

Quality criteria for good requirements (INVEST-like and beyond):

- Clear and unambiguous, consistent, and singular in purpose.
- Testable/verifiable with objective acceptance criteria.
- Feasible and appropriately prioritized (must/should/could/won’t).
- Traceable to business value and linked to tests.

Common risks when analysis is weak:

- Scope creep, hidden constraints, ambiguous acceptance criteria, and rework late in the cycle.
- Misaligned expectations across business, product, engineering, and QA.
- Gaps in test coverage and unverifiable outcomes.

Bottom line:

Effective Requirement Analysis creates a shared understanding of "what" and "why," enabling teams to build the right product, build it right, and prove it works—efficiently and predictably across the SDLC.