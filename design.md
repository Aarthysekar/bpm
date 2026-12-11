# BPM – Technical Solution Design

**Version:** 2.0 – Consolidated Design Draft  
**Initial Business Use Case:** Deal Closing  
**Platform Scope:** Multiple investment-related business processes  
**Document Type:** Technical Solution Design

---

# 1. Introduction

## 1.1 Purpose

This document describes the technical solution design for a reusable Business Process Management (BPM) platform.

The platform will orchestrate and manage business processes associated with investments. Deal Closing is the initial business use case, but the architecture must support additional business processes without requiring a separate BPM implementation for each one.

The solution must provide:

- Investment-level visibility across all associated business processes.
- Business-process-level orchestration and lifecycle management.
- Component-level execution and independent lifecycle management.
- Activity-level workflow execution.
- Support for single-investment and multiple-investment processes.
- Support for bulk processing.
- Integration with upstream systems and external providers.
- Clarification, exception, amendment, document and work-item management.
- Central field and document catalogues.
- Configurable process definitions and rules.
- Operational dashboards, audit history and reporting.

The technical design separates reusable platform capabilities from business-use-case-specific configuration.

## 1.2 Architectural direction

The platform follows a layered business model:

1. **Investment:** The business entity around which investment-related activities and processes may be organised.
2. **Business Process:** A defined business operation associated with one or more investments.
3. **Component:** A meaningful sub-process or independently executable business capability within a parent business process.
4. **Activity:** An individual step within a business process or component.
5. **Work Item:** An actionable assignment created when a person or team must perform an action.

These are different conceptual levels. A component is not simply another name for a business process, and an activity is not a work item.

The architecture must also support standalone components that can be initiated independently and subsequently linked to a parent business process.

---

# 2. Overall Business and Technical Model

## 2.1 Investment as a business-level grouping

An investment is an important business reference for the BPM platform.

An investment may have multiple business processes over its lifecycle. For example, an investment may be involved in:

- Deal Closing
- Instrument Creation
- Bank Account Creation
- NAV-related processing
- Valuation or VM amendments
- Other investment-related operational processes

Not every investment will have every type of process. Applicability depends on the business use case and the investment's attributes.

The platform must therefore support an investment-level view that brings together all relevant business processes associated with that investment.

Importantly, the investment is not itself a business process. It is a business entity and grouping reference.

The current design does not introduce an investment lifecycle status. Whether an investment-level progress indicator should be displayed is an open design decision.

## 2.2 Business process relationship with investments

The relationship between investments and business processes must support both single-investment and multi-investment scenarios.

### Scenario A – One investment, multiple business processes

An investment may have several independent business processes.

Example:

- Investment INV-1001
  - Deal Closing DC-2001
  - Instrument Creation process BP-3001
  - Bank Account Creation process BP-3002
  - NAV Processing process BP-3003

Each business process has its own lifecycle, components, activities, work items, exceptions and audit history.

The processes may have dependencies where the use case requires them, but they should not be forced into a single lifecycle merely because they relate to the same investment.

### Scenario B – One business process, multiple investments

A business process may apply to multiple investments.

Example: Bulk NAV Processing.

- Business Process BP-5001
  - Investment INV-1001
  - Investment INV-1002
  - Investment INV-1003
  - Investment INV-1004

The business process can contain shared activities and investment-specific activities.

For example:

- One common validation activity may validate the entire batch.
- Separate investment-level validation activities may validate each investment.
- One submission activity may submit the entire batch.
- Separate result-handling activities may process the result for each investment.

The actual execution pattern depends on the use case configuration.

### Scenario C – A bulk operation as a separate business process or component

A bulk operation does not have to be modelled in only one way.

For example, bulk NAV processing or VM amendments may be:

- A standalone business process when it has its own initiation, lifecycle, ownership and completion criteria.
- A component within another business process when it is a meaningful part of that parent process.
- A combination of shared and investment-specific activities within either model.

The business-use-case design determines the correct modelling approach.

The BPM platform must not hardcode bulk processing as a component or as a business process.

## 2.3 Logical hierarchy

The recommended logical model is:

```text
Investment
    |
    | 1 : Many
    |
Business Processes
    |
    | 1 : Many
    |
Components
    |
    | 1 : Many
    |
Activities
    |
    | May create
    |
Work Items
```

This is a logical navigation model, not a restriction on all relationships.

A business process can relate to multiple investments. A component can be initiated independently and later linked to a parent. Activities can operate at different scopes, including shared batch scope and investment-specific scope.

Therefore, the underlying data model must support many-to-many investment-to-business-process relationships where required.

## 2.4 Investment-level visibility

The BPM user interface must provide an Investment Details view.

This view should display all business processes associated with the selected investment, regardless of process type.

For example:

```text
Investment: INV-1001

Business Processes
------------------------------------------------
Deal Closing                 DC-2001   In Progress
Instrument Creation          BP-3001   Completed
Bank Account Creation        BP-3002   Awaiting Action
NAV Processing               BP-5001   In Progress
VM Amendment                 BP-6001   Exception
------------------------------------------------
```

The statuses above are illustrative.

The investment-level view should provide:

- Business process name and identifier.
- Business process type.
- Business process lifecycle status.
- Initiation date and last updated date.
- Related components, where relevant.
- Open work items and clarifications.
- Exceptions requiring attention.
- Relevant amendments.
- Navigation to the individual business process.

For a multi-investment business process, the investment view must show that the same business process is associated with the selected investment, without creating a duplicate business process record.

The investment view is an aggregation of related process information. It must not create a separate investment status or independently control the lifecycle of the business processes.

An investment-level progress indicator may be considered later. Its calculation and meaning are not yet agreed.

---

# 3. Solution Architecture

## 3.1 Architecture principles

The solution follows these principles:

1. Separate business identity from workflow execution.
2. Keep investment, business process, component and activity as distinct entities.
3. Support single-investment and multi-investment process execution.
4. Make business process definitions configurable.
5. Keep workflow execution separate from business rules.
6. Preserve process and component identity throughout retries, amendments and recovery.
7. Support asynchronous integration with external providers.
8. Maintain central field and document catalogues.
9. Maintain complete audit and execution history.
10. Provide native operational dashboards.
11. Use YAML as the primary configuration format.
12. Avoid hardcoding Deal Closing-specific behaviour into common platform services.

## 3.2 Logical architecture

The proposed architecture consists of the following logical domains.

```text
                    User Interface
                          |
                    API / BFF Layer
                          |
        -----------------------------------------
        |                 |                     |
 Investment View    Process Management     Work Management
        |                 |                     |
        -----------------------------------------
                          |
                 BPM Orchestration Layer
                          |
        -----------------------------------------
        |                 |                     |
 Workflow Engine    Rules Evaluation      Lifecycle Manager
        |                 |                     |
        -----------------------------------------
                          |
        -----------------------------------------
        |                 |                     |
 Amendment          Clarification          Exception
 Management         Management             Management
        |                 |                     |
        -----------------------------------------
                          |
        -----------------------------------------
        |                 |                     |
 Integration       Document Management     Audit / Events
 Management
        |                 |                     |
        -----------------------------------------
                          |
                Messaging / Event Broker
                          |
        -----------------------------------------
        |                 |                     |
 Upstream Systems    External Providers    Internal Systems
```

Reporting and dashboards consume business and technical events from the platform through a reporting data store.

This is a logical architecture. It does not require every box to be deployed as a separate microservice.

## 3.3 Platform domains

### A. Investment Association Management

Responsibilities:

- Maintain or reference investment identifiers.
- Associate investments with business processes.
- Support one process linked to multiple investments.
- Support investment-level process aggregation.
- Handle investment reference updates where the investment source changes.
- Maintain the source and history of investment associations.

The investment master data may be maintained inside BPM or obtained from an upstream or another authoritative system. This is configurable by use case and remains an open design decision.

BPM must not assume that it owns the investment master record.

### B. Process Management

Responsibilities:

- Initiate business processes.
- Maintain business process identity.
- Associate one or more investments.
- Create and manage components.
- Maintain business data versions.
- Manage parent-component relationships.
- Evaluate applicability.
- Maintain process-level lifecycle state.
- Expose process information to the user interface.

### C. Workflow Orchestration

Responsibilities:

- Execute configured activities.
- Evaluate dependencies.
- Manage sequential and parallel execution.
- Handle waits, timers and external responses.
- Resume execution after interruptions.
- Support retry and controlled rerun.
- Preserve workflow execution history.

The workflow engine must not become the owner of business process identity or business data.

### D. Case Management

Responsibilities:

- Manage clarifications.
- Manage exceptions.
- Manage operational work items.
- Manage assignment and escalation.
- Support investigation and resolution.
- Present operational cases through central queues.

### E. Amendment Management

Responsibilities:

- Register accepted business amendments.
- Create business data versions.
- Assess downstream impact.
- Determine affected components and activities.
- Trigger selective revalidation or re-execution.
- Preserve previous versions and execution results.

### F. Integration Management

Responsibilities:

- Communicate with upstream systems.
- Communicate with external providers.
- Manage requests, acknowledgements and responses.
- Support asynchronous interactions.
- Maintain correlation identifiers.
- Handle duplicate, delayed and out-of-order responses.
- Support retry and reconciliation.

### G. Document Management

Responsibilities:

- Maintain document type definitions.
- Maintain document instances and versions.
- Associate documents with relevant business records.
- Validate documents.
- Manage document access and sharing.
- Maintain document history.

### H. Audit and Event Management

Responsibilities:

- Record business and technical events.
- Maintain immutable audit history.
- Provide process timelines.
- Support operational monitoring.
- Publish events for dashboards and downstream consumers.

---

# 4. Canonical Data Model

## 4.1 Core entities

The core entities should be independent of any specific workflow engine.

| Entity | Purpose |
|---|---|
| Investment Reference | Identifies an investment associated with a process |
| Business Process | Represents an instance of a business operation |
| Process-Investment Association | Links one or more investments to a business process |
| Component | Represents a sub-process or independently executable capability |
| Process-Component Link | Links a component to its parent business process |
| Activity Definition | Defines an executable business activity |
| Activity Instance | Represents an activity within an execution |
| Work Item | Represents an actionable assignment |
| Clarification | Represents a formal information request |
| Exception | Represents a business or technical issue |
| Amendment | Represents an accepted change to business data |
| Field Definition | Defines a canonical business field |
| Field Value | Stores or references a field value for a business record/version |
| Document Type | Defines a recognised document category |
| Document Instance | Represents a logical document |
| Document Version | Represents an immutable version of a document |
| Provider Interaction | Records an interaction with an external provider |
| Audit Event | Records a business or technical event |
| Process Definition Version | Identifies the configuration version used by a process |

## 4.2 Investment reference

Suggested attributes:

- Investment ID
- External investment reference
- Source system
- Investment name or display description, if available
- Relevant classification attributes
- Last synchronised date, if BPM maintains a local reference
- Reference data version, if supplied by the authoritative source

The exact investment attributes must be agreed with the upstream or authoritative data source.

BPM should avoid maintaining duplicate investment master data unless the use case requires it.

## 4.3 Business process

Suggested attributes:

- Process ID
- Process type
- Process definition ID
- Process definition version
- Business reference
- Initiation source
- Initiating user or system
- Current lifecycle status
- Business data version
- Created date
- Last updated date
- Completion date
- Owning team or business area
- Correlation reference
- Cancellation or termination details, where applicable

A business process has its own identity and lifecycle.

## 4.4 Process-investment association

This is an important entity because a process can relate to more than one investment.

Suggested attributes:

- Association ID
- Process ID
- Investment ID
- Association type, if required
- Association source
- Association date
- Associated by
- Effective date
- End date, where applicable
- Association status or validity, if required
- Audit reference

The association should be stored separately rather than embedding a single Investment ID directly into the business process as its only investment reference.

This supports:

- One investment associated with many business processes.
- One business process associated with many investments.
- Adding or correcting an association without changing the identity of the business process.
- Investment-level search and reporting.
- Bulk business operations.

The precise rules for removing or changing an association need to be defined by the relevant use case.

## 4.5 Component

Suggested attributes:

- Component ID
- Component definition ID
- Component definition version
- Component type
- Current lifecycle status
- Business data version
- Initiation source
- Created date
- Completion date
- Owning parent process reference, where linked
- Business reference or correlation key

A component can exist independently of a parent process.

## 4.6 Process-component relationship

The relationship must be represented separately from the component itself.

Suggested attributes:

- Link ID
- Parent process ID
- Component ID
- Relationship type
- Linked date
- Linked by
- Linking rationale
- Link status
- Unlinked date, if applicable

The component retains its original identity and history after linking.

The platform must not recreate a component simply to make it part of a parent process.

---

# 5. Multi-Investment and Bulk Process Architecture

## 5.1 Design requirement

The BPM platform must support processes that operate at different investment scopes.

A process may operate on:

- One investment.
- Multiple investments.
- A dynamically determined set of investments.
- A bulk request containing many investment-specific records.

The platform must not assume that one business process always equals one investment.

## 5.2 Execution scopes

The architecture should support the following execution scopes.

| Scope | Description | Example |
|---|---|---|
| Process scope | Shared execution for the entire business process | Bulk submission |
| Investment scope | Execution for one investment within a process | Validate investment details |
| Component scope | Execution of a component | Instrument Creation |
| Activity scope | A specific workflow step | Check mandatory fields |
| Batch scope | Shared execution across a group of records | Bulk NAV file validation |

The exact scopes used are determined by the process definition.

## 5.3 Shared and investment-specific activities

A multi-investment process may contain a mixture of shared and individual activities.

Example: Bulk NAV Processing.

```text
Business Process: BP-5001
Process Type: Bulk NAV Processing

Investments:
    INV-1001
    INV-1002
    INV-1003

Activities:
    1. Receive bulk NAV request             [Process scope]
    2. Validate batch structure             [Batch scope]
    3. Validate investment records          [Investment scope]
    4. Prepare provider submission          [Batch scope]
    5. Submit to external provider          [Batch scope]
    6. Process provider response            [Batch scope]
    7. Update investment-specific results  [Investment scope]
    8. Complete process                     [Process scope]
```

This is illustrative, not a fixed execution model.

For example, a use case may require each investment to be submitted independently. In that situation, submission would be configured at investment scope rather than batch scope.

## 5.4 Activity execution model

An activity definition should specify its execution scope.

Suggested attributes:

- Activity definition ID
- Activity name
- Execution scope
- Applicable process or component
- Input fields
- Output fields
- Required documents
- Dependency rules
- Integration operation, if applicable
- Retry policy
- Timeout policy
- Completion criteria
- Error-handling rules

The runtime should create activity instances at the appropriate scope.

For example:

- A batch-level validation creates one activity instance for the batch.
- An investment-level validation creates one activity instance per investment.
- A shared process-level approval creates one activity instance for the entire process, if that is how the use case is configured.

This allows the same platform to support different operating models.

## 5.5 Partial success and partial failure

Bulk processing must not assume that all investments succeed or fail together.

Example:

| Investment | Validation | Submission | Result |
|---|---|---|---|
| INV-1001 | Passed | Succeeded | Completed |
| INV-1002 | Passed | Succeeded | Completed |
| INV-1003 | Failed | Not submitted | Exception |

The platform should retain individual investment outcomes.

The parent business process completion rule determines whether the overall process can complete when some investment records fail.

Possible policies include:

- All investments must complete.
- A minimum number or percentage must complete.
- Failed investments may be excluded after authorised review.
- Partial completion is permitted and explicitly recorded.

These policies must be configured per use case, not hardcoded globally.

## 5.6 Bulk data and record identity

A bulk request should have its own process or batch identity, depending on the use case.

Each investment-specific record should also retain a stable identity within the bulk execution.

The design should support:

- Batch ID
- Process ID
- Investment ID
- Investment record or item ID
- Activity instance ID
- Provider interaction ID
- Correlation ID

This is necessary to trace a particular investment's result back to the originating bulk request.

## 5.7 Reconciliation

For bulk processes, reconciliation should compare:

- Investments expected in the request.
- Investments accepted for processing.
- Investments rejected during validation.
- Investments submitted externally.
- Investments with successful responses.
- Investments with failed or missing responses.
- Investments updated in downstream systems.

Reconciliation must identify missing, duplicate and inconsistent outcomes.

The exact reconciliation rules and whether they operate at batch or investment level depend on the use case.

---

# 6. Process Initiation and Intake

## 6.1 Initiation sources

A business process may be initiated by:

- An upstream system.
- An authorised BPM user.
- An internal application.
- An event or message.
- Another business process, where configured.

All initiation sources must use the same underlying validation and process-creation services.

## 6.2 Investment data received from upstream

The expected operating model is that BPM receives investment-related data from upstream systems, potentially as separate investment records.

The platform should support:

- Receiving investment references.
- Validating investment identifiers.
- Associating investments with a business process.
- Receiving business-process-specific data.
- Handling repeated investment references.
- Updating existing process data when new information arrives.

Whether BPM maintains a local investment reference store or retrieves investment data from an authoritative system remains open.

The design should therefore isolate investment data access behind an Investment Reference or Investment Data service. This prevents the process engine from depending directly on a particular investment master-data implementation.

## 6.3 Initiation validation

Validation should distinguish between:

- Minimum fields required to create the process.
- Fields required before a specific activity can execute.
- Optional fields.
- Conditionally mandatory fields.

An incomplete request may be accepted if the minimum initiation information is present.

Missing execution data should block only the activities that depend on it.

The platform should not automatically create a clarification for every missing field. The configured business rule should determine whether the missing information is obtained through an upstream update, internal lookup, user task, or external clarification.

## 6.4 Duplicate initiation

The platform must identify duplicate initiation requests using an agreed business key or idempotency key.

A duplicate request must not silently create a second business process when it represents the same business instruction.

The duplicate-handling policy must be configured by process type.

---

# 7. Component Management and Linking

## 7.1 Component initiation

Components may be:

- Created as part of a parent business process.
- Initiated independently.
- Created through another configured business process.
- Created through an authorised user action.

The initiation mechanism should use the same component creation and validation service.

## 7.2 Linking standalone components

A standalone component may later be linked to a parent business process.

The linking operation must:

1. Identify the existing component.
2. Identify the intended parent business process.
3. Validate the business reference or correlation key.
4. Check whether the component is eligible for linking.
5. Check for conflicting owning-parent relationships.
6. Validate compatibility with the parent process definition.
7. Create the relationship.
8. Record the linking action in the audit history.

Linking must not:

- Create a new component.
- Change the component ID.
- Delete or reset previous activity history.
- Replace previous provider interactions.
- Reset the component lifecycle.

If multiple candidate components match, the platform should not automatically select one. It should create a review requirement.

A component already linked to another owning parent must not be silently transferred. Any transfer must follow an authorised unlink-and-link process.

## 7.3 Parent and component lifecycle

The parent business process and its components maintain separate lifecycle states.

The parent lifecycle is determined by the configured business completion rules and the state of relevant components and activities.

A component's status must not automatically become the parent's status.

---

# 8. Workflow Orchestration and Dependency Management

## 8.1 Workflow engine responsibilities

The workflow engine manages execution, not business identity.

It must support:

- Sequential execution.
- Parallel execution.
- Conditional branches.
- External waits.
- Timers.
- User tasks.
- Approvals.
- Retry and recovery.
- Version-aware execution.
- Controlled cancellation.

## 8.2 Dependency model

Dependencies may exist between:

- Components.
- Activities.
- External events.
- Approvals.
- Business decisions.

The platform should support configurable AND/OR prerequisite logic where required.

A dependency determines whether an activity is eligible to execute. It does not necessarily mean the activity needs a new business data version.

## 8.3 Applicability rules

Applicability determines whether a component or activity is relevant to a particular business process.

Applicability is evaluated using configured business rules.

It may be evaluated:

- At process initiation.
- When relevant business data changes.
- During an amendment impact assessment.

A component that is not applicable at initiation should normally not be created.

If a component becomes not applicable after work has started, the platform should preserve its history and perform an impact assessment rather than deleting it.

## 8.4 Blocked activities

An activity may be blocked because:

- A mandatory field is missing.
- A required document is unavailable.
- A dependency has not completed.
- A required approval is pending.
- An exception requires resolution.
- A relevant external response is outstanding.

The platform should record the blocking reason and the condition required to unblock the activity.

When the condition is resolved, the dependency evaluator should reevaluate eligibility.

Independent activities should continue where possible.

## 8.5 Skipped activities

The platform must distinguish:

- Not Applicable: The configured rule determined that the activity or component does not apply.
- Skipped: The activity or component exists in the execution model but was intentionally not executed under a configured rule or authorised decision.
- Completed: The activity or component was executed and met its completion criteria.

Skipped is not equivalent to Completed.

The platform should retain the skip reason, rule or authorising decision, actor, timestamp and relevant context.

---

# 9. Lifecycle and Status Management

## 9.1 Business process statuses

Recommended parent process statuses:

| Status | Meaning | When to use |
|---|---|---|
| Initiated | Process created and accepted | Initial creation |
| In Progress | Work is actively progressing | One or more activities are executing |
| Awaiting Action | Progress depends on a response, approval or action | A meaningful wait exists |
| Exception | A business or operational issue requires handling | Normal progression is interrupted |
| Completed | Business completion criteria are satisfied | All required outcomes are achieved |
| Failed | The process cannot continue under its configured failure policy | Unrecoverable failure |
| Cancellation in Progress | Cancellation is being carried out | Cancellation has started but is not complete |
| Cancelled | Process cancellation is complete | No further normal execution |

The process status should be derived from configured lifecycle rules rather than manually changed without validation.

## 9.2 Component statuses

Recommended component statuses:

- Initiated
- In Progress
- Awaiting Information
- Awaiting External Action
- Awaiting User Action
- Exception
- Completed
- Failed
- Cancellation in Progress
- Cancelled

A component may be independently managed and may have its own exceptions and work items.

## 9.3 Activity statuses

Recommended activity statuses:

- Not Started
- Ready
- In Progress
- Waiting for External Response
- Waiting for User
- Blocked
- Completed
- Failed
- Cancelled
- Skipped

## 9.4 Status derivation

Parent process status should be determined using:

- Required components.
- Required activities.
- Dependency conditions.
- Open exceptions.
- Outstanding approvals.
- External interactions.
- Configured partial-completion policy.

For example, an optional component in Exception should not necessarily prevent the parent process from completing.

A mandatory component in Exception may prevent completion.

The platform must not use a simplistic rule such as "all components must be Completed".

## 9.5 Failure and exception distinction

Provider business rejection is an Exception, not a technical Failed status.

Examples:

- External provider rejects an instruction because of invalid business information: Business Exception.
- API request fails due to a temporary network outage: Technical Failure or retryable integration exception.
- Technical retries are exhausted: Activity Failed, with support handling where required.

A failed component does not automatically fail the parent. The parent may remain open while the component is recovered, waived through an authorised decision, or handled under the configured termination policy.

---

# 10. Work Item Management

## 10.1 Activity versus work item

An activity represents a workflow step.

A work item represents an actionable assignment.

One activity may create multiple work items, depending on the use case.

For example, an activity may require:

- An operations review.
- A checker approval.
- A business support investigation.

These should not be modelled as one generic activity status.

## 10.2 Work item lifecycle

Recommended states:

- Created
- Available
- Assigned
- In Progress
- Completed
- Reassigned
- Suspended
- Cancelled
- Rejected
- Expired

The work item lifecycle is independent of the activity lifecycle.

An approval rejection is a business outcome, not a technical work item failure.

## 10.3 Assignment

Support:

- Individual assignment.
- Team assignment.
- Rule-based assignment.
- Manual assignment.
- Claiming.
- Reassignment.
- Delegation.
- Escalation.

Assignment rules may consider process type, component, activity, product, region, role and workload.

The platform should enforce permissions and segregation of duties.

## 10.4 Central work queue

The user interface should provide:

- My Tasks
- Team Tasks
- Unassigned
- Approvals
- Clarifications
- Exceptions
- Overdue
- High Priority

A user should be able to navigate from a work item to its activity, component, business process and associated investment or investments.

---

# 11. Clarification Management

## 11.1 Clarification model

A clarification is a first-class business record, not merely a comment or an activity status.

It should record:

- Clarification ID.
- Parent process ID.
- Component ID.
- Activity ID.
- Related investment reference, where applicable.
- Requester.
- Recipient.
- Internal owner.
- Category.
- Question or information required.
- Affected fields.
- Blocking scope.
- Priority.
- SLA and due date.
- Status.
- Response and resolution details.
- Version and timestamps.

## 11.2 Clarification sources

Clarifications may originate from:

- External providers.
- Upstream systems.
- Internal users.
- Business rules.

Multiple clarifications may exist for one component or investment.

## 11.3 Clarification blocking

A clarification should block only the affected activities unless the business rule requires a wider block.

For a multi-investment process, one investment's clarification should not automatically block unrelated investment records.

The process definition determines whether the clarification applies at process, batch, component or investment scope.

## 11.4 Clarification lifecycle

The response and resolution stages must be distinct.

Receiving a response does not necessarily mean that the clarification is resolved. The response may require validation or review.

Response SLA and resolution SLA should be separately measurable.

---

# 12. Exception Management

## 12.1 Exception categories

Support:

- Business
- Data
- Technical
- Integration
- Workflow
- Operational

## 12.2 Exception record

Suggested attributes:

- Exception ID.
- Parent process ID.
- Component ID.
- Activity ID.
- Investment ID, where applicable.
- Exception category.
- Reason code.
- Severity.
- Description.
- Timestamp.
- Owner and responsible team.
- Retry eligibility.
- Retry count.
- Resolution details.
- Related clarification or amendment.

## 12.3 Exception lifecycle

```text
Detected
   |
Classified
   |
   +---- Retry / Automatic Recovery
   |
   +---- Manual Investigation
   |
   +---- Clarification / Business Correction
   |
Resolved
   |
Closed
```

A technical exception may resolve automatically without creating a human work item.

Exception records and work items must remain separate.

The exception owner may change as the issue moves between technical support, business support and operations.

## 12.4 Investment-level exception visibility

Where an exception relates to a particular investment, the investment-level view should display it.

For batch-level exceptions, the platform should identify whether the issue affects the whole batch or only selected investments.

---

# 13. Amendment Management and Versioning

## 13.1 Amendment model

An amendment represents an accepted change to business data.

Every accepted amendment creates a new business data version.

Only affected components should receive new component versions. Unaffected components retain their existing versions and history.

## 13.2 Amendment impact assessment

The platform should assess:

- Changed fields.
- Changed documents.
- Affected activities.
- Affected components.
- Downstream dependencies.
- Completed activity validity.
- Newly applicable components.
- Components that are no longer applicable.

Impact categories:

1. No impact.
2. Affected but not started.
3. Affected and in progress.
4. Affected and completed.
5. No longer applicable.
6. Newly applicable.
7. Downstream impact.

## 13.3 Selective revalidation

An amendment should not automatically restart the entire business process.

The platform should:

1. Identify changed business data.
2. Identify affected fields and documents.
3. Identify activities that use or validate them.
4. Determine whether completed results remain valid.
5. Revalidate or re-execute only affected activities.
6. Preserve unaffected results.

For a multi-investment process, an amendment may affect one investment, several investments or the entire batch.

The impact assessment must operate at the correct scope.

## 13.4 Version dimensions

Maintain separate version references for:

- Business data.
- Component data.
- Process definition.
- Workflow execution and attempt.
- Document version.

A technical retry does not automatically create a new business data version.

## 13.5 Process definition versioning

Every published configuration change creates a new immutable definition version.

New processes use the latest active published version.

Existing processes remain pinned to their original version unless a controlled migration is authorised.

Migration requires impact assessment, approval and audit.

---

# 14. Integration Management

## 14.1 Integration principles

External provider interactions should be asynchronous where practical.

BPM should not hold long-running API requests open while waiting for provider processing.

The integration layer manages transport, while BPM owns business correlation, process state and workflow progression.

## 14.2 Provider interaction record

Suggested attributes:

- Interaction ID.
- Provider ID.
- Operation type.
- Process ID.
- Component ID.
- Activity ID.
- Investment ID or batch reference, where applicable.
- Workflow execution ID.
- Correlation ID.
- Idempotency key.
- Request version.
- Request and response timestamps.
- Interaction status.
- Error details.

## 14.3 Interaction lifecycle

Recommended statuses:

- Prepared
- Submitted
- Acknowledged
- Awaiting Response
- Response Received
- Processing
- Succeeded
- Rejected
- Timed Out
- Failed
- Cancelled
- Superseded

Acknowledgement and final response are different events.

## 14.4 Duplicate and late responses

The platform must:

- Detect duplicate callbacks.
- Process a provider response only once.
- Validate correlation identifiers.
- Validate the applicable business data version.
- Retain raw request and response messages.
- Quarantine unknown correlations.
- Preserve late or out-of-order responses.
- Avoid overwriting current business data with stale results.

Fuzzy matching should not be used to associate an unknown provider response with a business process.

## 14.5 Timeout and unknown outcome

A timeout does not always mean the provider did not execute the instruction.

Before resubmitting, the platform should perform a status enquiry or reconciliation where supported.

This prevents duplicate business transactions.

## 14.6 Retry policies

Retry policies should be configurable by provider and operation.

They should support:

- Maximum attempts.
- Backoff.
- Retryable error categories.
- Timeout.
- Circuit breaker where appropriate.
- Escalation after retry exhaustion.

Business rejections must not be blindly retried.

## 14.7 Bulk integration

For bulk submissions, the integration layer must support the provider's actual request and response model.

Possible models include:

- One request containing multiple investments.
- One request per investment.
- A batch request followed by investment-level responses.
- Asynchronous file exchange.

The platform should represent the request and individual investment outcomes without losing their relationship to the original batch.

---

# 15. Document Management

## 15.1 Document catalogue

Maintain a central document type catalogue.

A document type should include:

- Document type ID.
- Name and description.
- Purpose.
- Applicable level.
- Applicable component.
- Related activities.
- Direction: received, generated, submitted or returned.
- Source.
- Mandatory classification.
- Conditional rules.
- Validation rules.
- Retention policy.
- Access permissions.
- External sharing eligibility.

## 15.2 Document entities

Separate:

- Document Type.
- Document Instance.
- Document Version.

One logical document may have multiple immutable versions.

Multiple distinct document instances may exist for the same document type.

Unknown documents should be accepted as unclassified or pending classification rather than rejected solely because the type is unknown.

## 15.3 Document relationships

A document may be associated with multiple relevant records:

- Business process.
- Component.
- Activity.
- Work item.
- Clarification.
- Amendment.
- Provider interaction.
- Investment, where relevant.

The document retains one logical identity and version history.

## 15.4 Storage

Document binaries should be stored in a dedicated document management system or object storage.

BPM stores document metadata, references, relationships, validation outcomes and version history.

Sensitive documents must be protected by access controls, encryption and download restrictions.

---

# 16. Business Field Catalogue

## 16.1 Central catalogue

The platform must maintain a central canonical field catalogue.

Field definitions must not be duplicated separately for every activity.

A field definition should include:

- Field ID and name.
- Description and business meaning.
- Data type.
- Scope: parent, component or system.
- Applicable component.
- Mandatory classification.
- Conditional mandatory rules.
- Source.
- Authoritative owner.
- Editable roles.
- Validation rules.
- Activities that capture, read/use, validate, update or produce it.
- Versioning behaviour.
- Sensitivity and masking classification.

## 16.2 Field usage by activities

Activities reference central field definitions and specify their usage.

Supported actions:

- Captured.
- Read/Used.
- Validated.
- Updated.
- Produced.

The relationship is many-to-many.

One field can be used by several activities, and one activity can use many fields.

## 16.3 Field ownership

A field may be owned at:

- Parent business process level.
- Component level.
- System level.

A component may reference a parent-level field without creating a duplicate copy.

The component-level field view should show inherited fields as contextual or read-only where appropriate.

## 16.4 Field completeness

The platform should calculate completeness based on mandatory and conditional rules.

Missing execution fields should block only the activities that depend on them.

For multiple-investment processes, completeness should be available at the relevant batch, process and investment scope.

## 16.5 Field traceability

The platform should answer:

- Which activity captured a field?
- Which activities read or used it?
- Which activity validated it?
- Which activity updated it?
- Which external provider received it?
- Which amendment changed it?
- Which source supplied the current value?

Field value history must identify source, actor, timestamp, version and relevant activity.

---

# 17. Comments and Collaboration

Comments are for collaboration and context. They do not replace formal Clarifications, Work Items, Exceptions or audit events.

Comments may be associated with:

- Business processes.
- Investments.
- Components.
- Activities.
- Fields.
- Documents.
- Clarifications.
- Amendments.
- Exceptions.

Support:

- Threaded replies.
- Author and timestamp.
- Internal visibility.
- @mentions.
- Individual or team assignment.
- Open, Resolved and Reopened states.
- Edit history and audit.
- Notifications.

Assigning a comment should not automatically create a work item unless action tracking is required.

External comments, if required, should be introduced through a separately authorised collaboration model.

---

# 18. Cancellation, Termination and Compensation

## 18.1 Definitions

- Cancellation: Stop work because it is no longer required.
- Termination: End the process because it cannot or should not continue.
- Compensation: Perform a corrective action to address an already completed business effect.

These are distinct operations.

## 18.2 Parent cancellation

The platform should assess all components.

It should:

- Stop activities that have not started.
- Request cancellation of in-flight provider interactions where supported.
- Preserve completed activity results.
- Determine whether completed effects require compensation.
- Maintain Cancellation in Progress until required actions are handled.

## 18.3 Component cancellation

A component may be cancelled independently.

Cancelling a component must not automatically cancel sibling components or the parent.

The parent completion rules determine the impact.

## 18.4 Compensation

Compensation must be tracked as a separate execution with its own:

- Identifier.
- Activities.
- Provider interactions.
- Status.
- Retry and exception handling.
- Work items.
- Audit history.

The original completed activity remains Completed.

A business process may be terminated while compensation remains outstanding. Business outcome and compensation outcome must be tracked separately.

---

# 19. Security and Access Control

## 19.1 Security model

Use a combination of:

- Role-Based Access Control (RBAC).
- Team-based access.
- Attribute-Based Access Control (ABAC).

Permissions should be separable by:

- Investment.
- Business process.
- Component.
- Activity.
- Field.
- Document.
- Action.

## 19.2 Actions

Examples of controlled actions:

- View.
- Initiate.
- Update.
- Submit.
- Approve.
- Reject.
- Cancel.
- Retry.
- Resume.
- Resolve.
- Reassign.
- Override.
- Link or unlink components.

## 19.3 Segregation of duties

Illustrative roles:

- Operations Maker.
- Operations Checker.
- Operations Supervisor.
- Integration Support.
- Business Support.
- BPM Administrator.
- Auditor.

The platform should prevent prohibited combinations, such as a maker approving their own work where maker-checker controls apply.

Configuration administration should be separate from business execution permissions.

## 19.4 Data security

Support:

- Encryption in transit and at rest.
- Secrets management.
- Field-level masking.
- Document-level permissions.
- Provider data minimisation.
- Access logging.
- Export and download controls.
- Least-privilege access.

For multi-investment processes, access must be evaluated at the relevant investment and process scope.

---

# 20. Configuration Management

## 20.1 YAML as the authoritative configuration

YAML is the primary and authoritative configuration format.

A configuration UI is a future convenience, not a prerequisite for the initial implementation.

The configuration structure should be modular.

```text
bpm-config/
|
|-- business-processes/
|   |-- deal-closing/
|   |   |-- process.yaml
|   |
|   |-- bulk-nav-processing/
|       |-- process.yaml
|
|-- components/
|   |-- instrument-creation/
|   |-- bank-account-creation/
|
|-- activities/
|
|-- fields/
|
|-- document-types/
|
|-- rules/
|
|-- integrations/
|
|-- policies/
|
|-- schemas/
```

## 20.2 Configuration responsibilities

Business-use-case configuration should define:

- Business process structure.
- Components.
- Activities.
- Investment applicability.
- Execution scope.
- Dependencies.
- Mandatory fields and documents.
- Validation rules.
- Amendment impact rules.
- Integration operations.
- Completion criteria.
- Assignment rules.
- Retry and timeout policies.

Common platform services should provide reusable runtime capabilities.

## 20.3 Illustrative activity configuration

```yaml
activity:
  id: validate-investment-records
  name: Validate Investment Records

  execution:
    scope: investment
    parallel: true

  inputs:
    fields:
      - investment-id
      - nav-date
      - nav-value

  dependencies:
    all:
      - receive-bulk-request

  completion:
    criteria:
      - mandatory-fields-valid

  onFailure:
    category: business-exception
    createException: true
```

This is illustrative. The actual schema must be formally defined and validated.

## 20.4 Configuration lifecycle

Recommended lifecycle:

Draft → Validated → Under Review → Approved → Published → Retired

Published configuration must be immutable.

A new published version is created for changes.

## 20.5 Configuration governance

Use:

- Git source control.
- Pull requests.
- Automated schema validation.
- Automated rule validation.
- Environment promotion.
- Approval workflow.
- Rollback to an earlier published version.
- Runtime registry of immutable published configuration.

Secrets must not be stored in YAML.

Arbitrary executable code should not be allowed in configuration expressions.

A future configuration UI must generate and manage the same YAML schema and publishing lifecycle.

---

# 21. Audit and Event Management

## 21.1 Audit events

The platform should capture events for:

- Process initiation.
- Investment association changes.
- Component creation and linking.
- Activity state changes.
- Work item assignment and completion.
- Clarification creation and resolution.
- Exception creation and resolution.
- Amendment acceptance and impact assessment.
- Field value changes.
- Document upload and replacement.
- Provider request and response.
- Retry and recovery.
- Cancellation and compensation.
- Configuration publication.

## 21.2 Event attributes

Suggested fields:

- Event ID.
- Event type.
- Event timestamp.
- Actor or source.
- Process ID.
- Investment ID, where relevant.
- Component ID.
- Activity ID.
- Correlation ID.
- Previous and new values, where applicable.
- Business data version.
- Definition version.
- Reason or rationale.

## 21.3 Investment-level timeline

The platform should support an aggregated investment-level timeline.

It should show events from all business processes associated with the investment.

The timeline should preserve the source process and record references so that users can navigate to the original business process or activity.

For a process associated with multiple investments, an event should appear in an investment timeline only when the event is relevant to that investment.

---

# 22. Reporting and Native Dashboards

The BPM platform must provide its own dashboards.

Advanced BI integration may be added, but should not replace native operational monitoring.

## 22.1 Investment view

Display:

- All associated business processes.
- Process types and statuses.
- Recent activity.
- Open exceptions.
- Open clarifications.
- Outstanding work items.
- Relevant amendments.
- Process-level links.

An investment progress indicator remains an open design decision.

## 22.2 Business process dashboard

Display:

- Process counts by type and status.
- Initiation and completion trends.
- Ageing.
- Turnaround time.
- Outstanding processes.
- Partial completion where relevant.

## 22.3 Operations dashboard

Display:

- My Tasks.
- Team Tasks.
- Unassigned Work.
- Overdue Work.
- Open Clarifications.
- Open Exceptions.
- SLA breaches.
- Workload by team.

## 22.4 Management dashboard

Display:

- Completion rates.
- Turnaround time.
- Rework.
- Exception trends.
- Clarification trends.
- Provider performance.
- Process bottlenecks.

## 22.5 Technical and integration dashboard

Display:

- API success and failure.
- Latency.
- Retry counts.
- Callback delays.
- Duplicate messages.
- Dead-letter queues.
- Reconciliation mismatches.
- Integration backlog.

## 22.6 Bulk-process reporting

Bulk processing requires both batch and investment-level reporting.

Users should be able to see:

- Overall batch progress.
- Number of investments received.
- Number validated.
- Number submitted.
- Number completed.
- Number failed or awaiting action.
- Individual investment outcomes.

The batch-level result must not hide individual investment outcomes.

## 22.7 Reporting architecture

Use an analytical reporting store separated from the transactional database.

Business and technical events should feed reporting through durable event processing.

KPI definitions must centrally define start time, end time, treatment of external waiting, cancellations, failures and business calendars.

---

# 23. Technical Architecture and Infrastructure

## 23.1 Application architecture

Start with a modular architecture.

Do not create a microservice for every logical domain without a clear operational reason.

Modules may be independently deployed later when scale, ownership or availability requirements justify it.

## 23.2 Workflow engine

Use a durable workflow engine that supports:

- Long-running workflows.
- Parallel execution.
- Conditional branches.
- Timers.
- External waits.
- Retry and recovery.
- Version-aware execution.
- Controlled migration.

The business platform should abstract the workflow engine so that business logic is not tightly coupled to a specific vendor.

## 23.3 Messaging and event broker

Use durable asynchronous messaging for:

- Upstream events.
- Provider callbacks.
- Workflow events.
- Notifications.
- Reporting events.

Support:

- Schema versioning.
- Dead-letter queues.
- Controlled replay.
- Idempotent consumers.
- Ordering where required.

## 23.4 Transaction consistency

Use:

- Transactional outbox.
- Inbox or deduplication records.
- Idempotency keys.
- Short database transactions.
- Durable event processing.

Avoid distributed database transactions across independent services.

Event sourcing is not mandatory. An auditable state model with durable business events is sufficient unless later requirements justify full event sourcing.

## 23.5 Scalability

Support horizontal scaling of stateless services and workers.

Long-running workflow state must be durable.

Bulk processing should use controlled parallelism, configurable concurrency and backpressure.

The platform should not allow one large batch to exhaust resources required by normal operational processes.

## 23.6 Availability and recovery

Support:

- High availability.
- Retry and backoff.
- Circuit breakers.
- Bulkheads.
- Graceful degradation.
- Backup and restore.
- Disaster recovery testing.
- Reconciliation after recovery.

RPO and RTO targets must be agreed.

## 23.7 Observability

Use structured logs, metrics and distributed traces.

Correlation IDs should connect:

- Upstream requests.
- Business processes.
- Investments.
- Components.
- Activities.
- Provider interactions.
- Workflow executions.

Sensitive business payloads must not be written into unrestricted logs.

## 23.8 Performance

Performance targets should be agreed for:

- Process initiation.
- Investment-level search.
- Business-process search.
- Work queue retrieval.
- Workflow execution.
- Provider request processing.
- Callback processing.
- Dashboard refresh.
- Bulk batch throughput.

Use pagination, indexing, caching and asynchronous processing as appropriate.

## 23.9 Deployment and release management

Use:

- CI/CD.
- Immutable deployment artifacts.
- Automated tests.
- Environment promotion.
- Blue-green or canary deployment where appropriate.
- Database migration controls.
- Configuration compatibility checks.
- Rollback procedures.

---

# 24. End-to-End Technical Scenarios

## 24.1 Scenario A – One investment with multiple business processes

Investment INV-1001 is received from an upstream system.

The platform receives a Deal Closing initiation request and creates process DC-2001.

Later, an Instrument Creation process and a Bank Account Creation process are initiated.

The platform creates separate business process records and associates all three with INV-1001.

The Investment Details page displays all three processes.

Each process maintains its own lifecycle and execution history.

A failure in Bank Account Creation does not automatically change the lifecycle of Deal Closing or Instrument Creation.

## 24.2 Scenario B – Bulk NAV processing

An upstream system sends a bulk NAV processing request containing multiple investments.

BPM creates a bulk business process and records its investment associations.

The process executes a batch-level structural validation.

It then creates investment-level validation activity instances.

Some investment records pass and one fails.

The successful records continue to provider submission according to the configured execution model.

The failed investment is placed into exception handling.

The process dashboard displays both the batch outcome and individual investment outcomes.

The Investment Details page for each investment displays the shared business process and its relevant investment-specific outcome.

## 24.3 Scenario C – Shared approval across investments

A use case requires one approval for a group of investments.

BPM creates one process-scope approval activity and one work item.

The approver sees the investment group and relevant information.

The approval result applies according to the configured business rule.

If separate approvals are required for individual investments, the activity configuration instead creates investment-scope activity instances.

## 24.4 Scenario D – One investment amendment in a bulk process

A bulk process contains five investments.

An amendment is received for one investment.

The amendment service identifies the changed investment and affected fields.

The platform determines which activities depend on those fields.

Only the affected investment-specific activities are revalidated or re-executed.

Shared batch-level activities are reassessed only if the changed information affects their outputs or validity.

The remaining investments retain their existing valid results.

## 24.5 Scenario E – Standalone component linked to Deal Closing

A standalone Instrument Creation component is initiated.

It completes independently.

Later, Deal Closing is initiated for the same business reference.

The linking service identifies the existing component and validates eligibility.

The component is linked to Deal Closing.

The component ID, completed activity results, provider interactions and audit history remain unchanged.

The Deal Closing view now displays the linked component.

## 24.6 Scenario F – Provider timeout

BPM submits an instruction to an external provider.

The provider does not return a response within the configured timeout.

BPM records the interaction as timed out and evaluates the recovery policy.

Before resubmission, the integration service checks the provider's transaction status where supported.

If the provider confirms success, BPM processes the successful result.

If the provider confirms that no transaction exists, BPM may resubmit using the configured idempotency policy.

If the outcome remains unknown, the process enters the appropriate exception or reconciliation path.

## 24.7 Scenario G – Provider business rejection

An external provider rejects an instruction because a business field is invalid.

BPM records a business exception.

The platform does not blindly retry the request.

An appropriate clarification or work item is created.

After the business data is corrected and validated, the workflow resumes according to the configured recovery policy.

## 24.8 Scenario H – Amendment after completion

A completed component receives an amendment affecting a field used by a completed activity.

BPM creates a new business data version.

The impact assessment determines whether the completed activity result remains valid.

If it is no longer valid, BPM revalidates or re-executes the affected activity.

Unaffected completed activities remain completed.

The original execution and data version remain available for audit.

---

# 25. Implementation Roadmap

## 25.1 Phase 1 – Core BPM foundation

Implement:

- Investment reference and association model.
- Business process management.
- Single-investment and multi-investment associations.
- Component management.
- Standalone component initiation and linking.
- Activity execution.
- Lifecycle and status management.
- Basic dependency evaluation.
- YAML configuration.
- Audit history.
- Basic integration framework.
- Native process and investment-level views.

Deal Closing should be the first fully configured business use case.

The platform data model should not be restricted to Deal Closing.

## 25.2 Phase 2 – Operational management

Implement:

- Work item management.
- Clarification management.
- Exception management.
- Assignment and escalation.
- Document management.
- Central field catalogue.
- Central document type catalogue.
- Comments and collaboration.
- Operational dashboards.
- Integration retry and reconciliation.

## 25.3 Phase 3 – Advanced process capabilities

Implement:

- Amendment impact assessment.
- Selective revalidation and re-execution.
- Advanced bulk execution.
- Batch and investment-level reconciliation.
- Compensation workflows.
- Advanced reporting.
- Controlled running-process migration.
- Advanced configuration tooling, if required.

## 25.4 Design-for-scalability principles

Even if a capability is not implemented in the first release, the underlying model should not prevent it.

Examples:

- Store process-investment relationships separately.
- Support execution scope in activity definitions.
- Preserve individual investment outcomes in bulk processes.
- Keep field and document definitions central.
- Keep process definitions versioned.
- Keep workflow execution independent of business identity.
- Maintain stable IDs and correlation references.

---

# 26. Agreed Design Decisions

The following decisions have been established through the design discussion.

1. BPM is a reusable platform, initially implemented for Deal Closing.
2. Deal Closing is a parent business process.
3. Instrument Creation and Bank Account Creation are components of Deal Closing in the agreed initial example.
4. Components and business processes are different conceptual levels.
5. Components can be initiated independently and later linked to a parent.
6. Linking preserves the component's identity and execution history.
7. An investment can have multiple business processes.
8. The platform must provide an investment-level view showing all business processes associated with that investment.
9. A business process may relate to multiple investments.
10. Bulk operations must be supported.
11. A bulk operation may be modelled as a business process or a component, depending on the use case.
12. Activities may operate across all investments or separately for each investment, depending on the use case.
13. The platform must support both shared and investment-specific activity execution.
14. The platform must preserve individual investment outcomes within bulk processing.
15. No investment lifecycle status is required at this stage.
16. An investment-level progress indicator is not yet decided.
17. The investment master-data ownership model is not yet decided.
18. YAML is the primary and authoritative configuration format.
19. A configuration UI is a future convenience, not a prerequisite.
20. BPM must provide native dashboards.
21. Business process and component lifecycles remain separate.
22. Provider business rejection is an exception, not a technical failure.
23. Technical recovery must preserve successful activity results.
24. Amendments require impact assessment and selective re-execution.
25. Central field and document catalogues are required.
26. Comments, clarifications, exceptions, work items and audit events are separate concepts.

---

# 27. Assumptions Requiring Validation

1. Upstream systems will supply stable investment identifiers.
2. Investment associations can be established using agreed identifiers and business references.
3. Business process initiation will generally be investment-related, although exceptions may exist.
4. Bulk processes may receive a batch containing multiple investment records.
5. Some activities may operate once for the entire batch while others operate separately for each investment.
6. The upstream or another authoritative system may remain the owner of investment master data.
7. External providers may support different request and response patterns.
8. The exact business fields, document types and validation rules will be established with business SMEs and system owners.

---

# 28. Open Design Decisions

The following matters require further discussion and should not be treated as settled.

| Topic | Open question |
|---|---|
| Investment data ownership | Will BPM maintain a local investment reference store, retrieve investment data on demand, or use a hybrid model? |
| Investment progress | Should the investment view display an overall progress indicator? If yes, how should it be calculated? |
| Investment association changes | What rules govern removing, correcting or ending an investment-to-process association? |
| Non-investment processes | Should BPM support business processes that do not relate to an investment? |
| Bulk completion | What completion policies should be supported: all-success, partial-success, threshold-based or use-case-specific? |
| Bulk failure | How should the platform handle a shared activity failure that affects every investment in a batch? |
| Bulk splitting | Should a batch be split into smaller execution groups for operational or provider constraints? |
| Shared approvals | Which use cases require one approval across a batch versus one approval per investment? |
| Investment data updates | How should BPM handle upstream investment data changes while processes are running? |
| Cross-process dependencies | Should one business process be allowed to depend on the completion or outcome of another process for the same investment? |
| Process migration | Can selected new rules be applied to running processes without migrating the complete process definition? |
| Partial completion | How should a business process represent accepted partial completion? |
| Mandatory component failure | What are the permitted business outcomes when a mandatory component cannot be completed? |
| Compensation | Which business operations require compensation, and how should compensation failures be handled? |
| SLA calendars | What calendars, time zones, pause/resume and escalation rules should apply? |
| Work-item controls | What locking, claiming, delegation and reopening rules are required? |
| Integration reconciliation | Which providers support transaction-status enquiries and which require manual reconciliation? |
| Investment-level timeline | Which process and activity events should appear in the aggregated investment timeline? |

---

# 29. Key Technical Design Principles

The BPM platform should be designed around the following principles:

- **Investment-centric visibility, not investment-centric orchestration:** The investment view aggregates processes, while each business process retains its own identity and lifecycle.
- **Flexible process-investment relationships:** One investment can have many business processes, and one business process can involve many investments.
- **Configurable execution scope:** Activities can run at process, batch, investment, component or activity scope as appropriate.
- **Independent business process lifecycle:** Processes associated with the same investment should not be forced to progress or complete together.
- **Reusable components:** Components can be independently initiated and linked without losing identity or history.
- **No unnecessary duplication:** Central field, document and process definitions should be reused.
- **Selective recovery:** Retry and amendment handling should preserve unaffected completed work.
- **Business and technical separation:** Business exceptions, technical failures and operational tasks must be represented distinctly.
- **Durable integration:** Asynchronous requests, correlation, idempotency and reconciliation are essential.
- **Configuration-driven behaviour:** Use YAML to define business-use-case behaviour while keeping common platform capabilities reusable.
- **Traceability:** Users should be able to navigate from investment to business process, component, activity, work item, exception, clarification, document and audit event.
- **Scalable foundations:** The architecture must support future business processes without requiring the platform to be redesigned around each new use case.

---

# 30. Conclusion

The BPM solution should be implemented as a reusable business process platform rather than a Deal Closing-specific workflow application.

Deal Closing is the initial use case, but the platform must support multiple business processes associated with investments.

The most important architectural requirement is flexibility across the investment, business process and execution levels:

- One investment can have multiple business processes.
- One business process can involve multiple investments.
- A bulk operation can be a business process or a component depending on the use case.
- Activities can execute once across a group or separately for each investment.
- Investment-level views aggregate all associated processes without taking ownership of their lifecycle.
- Components can exist independently and later be linked to a parent process.

The platform should establish these reusable foundations first, implement Deal Closing as the initial configured process, and then introduce further business processes such as bulk NAV processing and VM amendments through configuration and additional use-case-specific implementation where necessary.

This approach provides a common orchestration, case-management, integration, audit and operational platform while preserving the flexibility required by different investment operations.