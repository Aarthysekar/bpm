# BPM – Business Product Specification

**Document type:** Business Product Specification  
**Product:** Business Process Management (BPM) Platform  
**Initial business use case:** Deal Closing  
**Document status:** Consolidated design specification – subject to business validation

---

# 1. Executive Summary

## 1.1 Purpose

The purpose of this document is to define the business requirements and functional capabilities of a reusable Business Process Management (BPM) platform.

The BPM platform will manage business processes across investment-related operations. Deal Closing is the initial business use case, but the platform must support multiple business processes, each with its own business rules, components, activities, data, documents, dependencies and lifecycle.

The platform must not be designed as a solution exclusively for Deal Closing. It must provide common capabilities that can be configured and reused across different business processes.

Examples of potential business processes include:

- Deal Closing
- Investment Setup
- Investment Onboarding
- NAV Processing
- Variation Margin (VM) Amendments
- Investor Setup
- Reporting Setup
- Other investment-related operational processes

These are illustrative examples. The actual business-process catalogue will be established through business requirements and use-case analysis.

## 1.2 Business vision

The BPM platform should provide:

1. A common platform for managing multiple business processes.
2. Investment-level visibility across all associated business processes.
3. Configurable process structures supporting individual and bulk processing.
4. Parent business processes and their associated components.
5. Configurable workflow orchestration and dependencies.
6. Business data and document management.
7. Clarification, exception, amendment and work-item management.
8. Integration and external provider interaction management.
9. Comprehensive auditability and operational monitoring.
10. Native operational dashboards and reporting.
11. A configurable foundation that can support additional business processes without redesigning the platform.

## 1.3 Core product principles

| Principle | Explanation |
|---|---|
| Business-process agnostic | Common BPM capabilities must work across different business processes. |
| Investment-centric visibility | Users must be able to see all BPM activity associated with an investment. |
| Configurable execution | Each business use case determines its process and execution structure. |
| Reusable capabilities | Common capabilities should not be recreated for each process. |
| Independent lifecycle | Each business process and component retains its own identity and lifecycle. |
| Selective execution | Only affected components and activities should be re-executed when appropriate. |
| Complete traceability | Business data, documents, decisions, interactions and execution history must be traceable. |
| Controlled flexibility | Business rules and configuration must be governed and auditable. |
| Extensible foundation | The MVP should establish capabilities that can be extended without fundamental redesign. |

## 1.4 What this document covers

This specification defines the business and functional requirements for:

- Investment and business-process relationships
- Business-process and component management
- Process initiation
- Individual and bulk execution
- Applicability and dependencies
- Lifecycle and status management
- Business fields and data management
- Document management
- Clarifications
- Exceptions
- Amendments
- Work items and assignments
- Comments and collaboration
- External provider interactions
- Reconciliation
- Cancellation, termination and compensation
- Security and permissions
- Dashboards and reporting
- Configuration and administration
- Simulations and operational scenarios

Detailed technical architecture, database design, API contracts, event structures, deployment architecture and technology selection belong in the separate Technical Solution Design.

---

# 2. Product Scope

## 2.1 In scope

The BPM platform will provide:

- Management of multiple business-process definitions.
- Creation and tracking of business-process instances.
- Investment association and investment-level visibility.
- Component creation, linking and execution.
- Configurable activities and workflow orchestration.
- Business-data capture, validation and versioning.
- Document classification, storage references and versioning.
- Formal clarification management.
- Exception identification and resolution.
- Amendment impact assessment.
- Work-item assignment and tracking.
- Integration interaction tracking.
- Audit and event history.
- Operational dashboards and reporting.
- Role-based and attribute-based access control.
- Simulation of business-process scenarios.

## 2.2 Out of scope for the initial product

The following should not be assumed as MVP requirements:

- Replacing upstream investment master-data systems.
- Replacing external provider systems.
- Replacing enterprise document-management capabilities.
- Implementing a full business intelligence platform.
- Supporting arbitrary user-written executable code in configuration.
- Automatically determining business decisions without configured rules.
- Making every business process use the same bulk-processing model.
- Creating a separate BPM application for every business process.

Where integration with existing enterprise systems is required, BPM should interact with those systems through controlled interfaces.

## 2.3 Initial implementation approach

Deal Closing will be the first configured business process.

The implementation should demonstrate that the common platform can support:

- A parent business process.
- Multiple components.
- Independent component execution.
- Component linking.
- Dependencies.
- Provider interactions.
- Clarifications and exceptions.
- Amendments.
- Business fields and documents.
- Operational work queues.
- Audit and reporting.

The implementation must avoid hardcoding Deal Closing-specific behaviour into common platform capabilities.

---

# 3. Core Business Concepts

Understanding the distinction between investment, business process, component, activity and work item is essential.

## 3.1 Investment

An investment is a business entity that provides context for investment-related business processes.

An investment may be associated with several business processes.

For example, Investment A may be associated with:

- Deal Closing
- Investment Onboarding
- NAV Processing
- VM Amendment
- Investor Setup

The investment is not automatically a BPM process or a parent workflow.

It provides a business context through which users can view all associated BPM activity.

### Investment principles

- Most business processes are expected to be initiated for one or more investments.
- A business process may relate to one investment or multiple investments.
- An investment may have multiple associated business processes.
- Investment association is optional at the platform level, although it is expected to be the normal business pattern.
- Investment tagging does not automatically create execution dependencies.
- The investment itself does not acquire a BPM lifecycle merely because it is associated with processes.
- Investment-level status and overall progress calculation remain open design topics.

Investment information may be received through a dedicated Investment Setup or similar business process. It has not yet been decided whether BPM will maintain the authoritative investment record or retrieve it from another system.

The platform must therefore support investment context and association without assuming that BPM owns investment master data.

## 3.2 Business Process

A business process represents a defined business journey.

Examples:

- Deal Closing
- NAV Processing
- VM Amendment
- Investment Setup

Each business-process instance has:

- A unique business-process identifier.
- A process definition and definition version.
- Business reference information.
- An optional association with one or more investments.
- Its own lifecycle and status.
- Its components and activities.
- Associated business data and documents.
- Clarifications, exceptions, amendments and work items.
- Complete execution and audit history.

A business process must retain its own identity even when it is associated with multiple investments.

## 3.3 Parent business process

A parent business process is a business process that groups and coordinates related components.

For Deal Closing:

- Deal Closing is the parent business process.
- Instrument Creation is a component.
- Bank Account Creation is a component.

The parent process coordinates the overall business journey and determines when the business outcome can be considered complete.

The parent and components are different conceptual levels. They must not be treated as equivalent process types.

## 3.4 Component

A component is a functional part of a parent business process.

A component may:

- Execute independently.
- Have its own activities and lifecycle.
- Have its own fields and documents.
- Interact with external providers.
- Have its own clarifications and exceptions.
- Be subject to dependencies.
- Be completed independently of other components.

A component may also be initiated independently and subsequently linked to a parent business process.

A component can represent a business capability that operates across multiple investments or a capability executed separately for each investment. The appropriate execution structure depends on the use case.

## 3.5 Activity

An activity represents a defined step in the execution of a business process or component.

Examples:

- Validate investment information.
- Review application documents.
- Submit a request to an external provider.
- Wait for an external response.
- Review provider rejection.
- Obtain internal approval.
- Confirm completion.

An activity may be automated, system-driven, provider-driven or user-driven.

Activities may execute sequentially, in parallel or conditionally.

An activity can operate on one investment or multiple investments, depending on its configured execution scope.

## 3.6 Work Item

A work item represents an actionable task assigned to a user or team.

Examples:

- Review a provider rejection.
- Approve an amendment.
- Resolve a missing-information issue.
- Investigate a technical failure.

An activity and a work item are not the same thing.

One activity may create multiple work items, and a work item may cover a group of investments when the use case requires it.

## 3.7 Clarification

A clarification is a formal request for missing or additional information.

It has its own identity, owner, recipient, status, response history and SLA.

A clarification is not merely a comment.

## 3.8 Exception

An exception represents a business, data, technical, integration, workflow or operational condition that prevents normal execution or requires special handling.

A provider business rejection is an exception, not automatically a technical failure.

## 3.9 Amendment

An amendment represents an accepted change to business information or a business instruction after process initiation.

An amendment may affect one investment, multiple investments, one component or the broader business process.

It must trigger an impact assessment rather than automatically restarting the entire process.

---

# 4. Investment Association and Investment-Level Visibility

This is a common platform capability and must not be implemented only within Deal Closing.

## 4.1 Investment-to-business-process relationship

The BPM platform must support a many-to-many relationship between investments and business processes.

The relationship is:

- One investment may be associated with many business processes.
- One business process may be associated with many investments.
- A business process may have no investment association where the use case requires it.

For example:

| Investment | Associated business processes |
|---|---|
| Investment A | Deal Closing, NAV Processing, VM Amendment |
| Investment B | Deal Closing, Investor Setup |
| Investment C | NAV Processing, Reporting Setup |

A bulk Deal Closing process may be associated with both Investment A and Investment B.

Investment association is a business-context relationship. It does not make the investment a parent process.

## 4.2 Investment association levels

Investment associations must be supported at:

1. Business-process level.
2. Component level.

Activities inherit their investment context from their component by default.

Independent activity-level investment association is not required in the initial design. It may be considered if a genuine business use case requires it.

A component's investment association must be consistent with the parent process context. A component must not silently introduce an unrelated investment that is not associated with the parent process. If an additional investment is required, the parent association must be updated or an explicit business rule must govern the relationship.

## 4.3 Investment association information

The relationship must be traceable and auditable.

The following information should be maintained:

- Association identifier.
- Business-process identifier.
- Investment identifier.
- Association type, if required.
- Association source.
- Date and time of association.
- User or system responsible.
- Effective dates, if required.
- Association status.
- Reason for association or removal, where applicable.

The exact association types, such as Primary, Included or Impacted, remain open for further design.

## 4.4 Sources of investment associations

The agreed sources are:

**Upstream system**

The upstream system can provide one or more investment references when initiating a business process.

**BPM configuration and rules**

BPM can derive or determine investment associations based on the configured business use case, including bulk-processing rules.

Manual creation or removal of associations through the UI remains an open design decision. It is not assumed as an MVP capability.

## 4.5 Investment reference validation

Investment references must be validated according to the configured business use case.

The validation behaviour may differ:

- Some use cases may reject process initiation when an investment reference is invalid.
- Others may accept the process but flag the invalid association for resolution.
- Some may allow initiation with incomplete investment information but block selected activities.

BPM must not silently discard an invalid reference or associate a process with an incorrect investment.

The authoritative investment-data source and ownership model remain open.

## 4.6 Investment association changes

The platform should be capable of supporting investment association changes after process initiation.

Authorised association changes, if enabled, must:

- Preserve the original process identity.
- Preserve execution history.
- Record who made the change, when and why.
- Avoid silently changing process status.
- Avoid automatically restarting or cancelling execution.
- Trigger impact assessment if the change affects business execution.

Whether users can perform these changes through the UI and which roles may do so remain open decisions.

## 4.7 Investment-level workspace

The BPM platform must provide an investment-level view that consolidates all associated business processes.

This is a mandatory capability.

When a user opens an investment, they must be able to see all associated processes, not only the process that initiated the investment association.

The investment workspace should include:

### Associated business processes

- Process name and reference.
- Process type.
- Process status.
- Initiation date.
- Last updated date.
- Associated components.
- Relevant investment-specific execution context.
- Ability to drill down into the business process.

### Component and activity visibility

The user should be able to identify which components and activities relate to the investment.

This is particularly important when one bulk process handles multiple investments.

### Work and attention

Show relevant:

- Work items.
- Clarifications.
- Exceptions.
- Pending approvals.
- Overdue actions.
- External provider interactions requiring attention.

### Business information and documents

Show relevant investment-level and process-level information, subject to access permissions:

- Business fields.
- Field completeness.
- Validation status.
- Relevant documents.
- Document versions.
- Amendment history.

### Consolidated history

Provide a chronological view of relevant events across all associated business processes.

For example:

- Process initiated.
- Component linked.
- Provider request submitted.
- Information received.
- Approval completed.
- Amendment raised.
- Exception resolved.
- Process completed.

### Reporting

Investment-level reporting should aggregate information across all associated business processes.

Possible measures include:

- Number of associated business processes.
- Number of completed and in-progress processes.
- Outstanding activities and work items.
- Open clarifications and exceptions.
- Recent amendments.
- Processing history.

No overall investment lifecycle status is required at this stage.

A progress bar or percentage representing investment-level completion may be considered later. Its calculation and business meaning remain open.

## 4.8 Investment-level search

Users must be able to search for an investment using its configured reference or other permitted identifiers.

Search results should provide:

- Investment reference and identifying information.
- All associated business processes.
- Process status and type.
- Relevant components or execution contexts.
- Outstanding actions and exceptions.
- Navigation into the relevant process.

A bulk process should appear in the investment search results for every investment associated with it, without duplicating the underlying process record.

---

# 5. Individual and Bulk Business Process Execution

## 5.1 Requirement

The BPM platform must support different execution structures depending on the business use case.

Bulk processing must not be restricted to one fixed model.

The following patterns must be supported.

## 5.2 Pattern A – Separate business process per investment

Example: A bulk request contains 100 investments that each require Deal Closing.

BPM may create 100 independent Deal Closing process instances.

Each process has:

- Its own process identifier.
- Its own investment association.
- Its own components.
- Its own activities.
- Its own status and lifecycle.
- Its own clarifications and exceptions.
- Its own audit history.

The bulk request may group the 100 processes for monitoring and reporting.

A problem with one investment should not automatically block the other process instances.

## 5.3 Pattern B – One business process for multiple investments

Example: One bulk NAV process handles NAV processing for 100 investments.

One process instance may be associated with all 100 investments.

The process may manage:

- Shared batch information.
- Investment-specific data.
- Investment-specific processing outcomes.
- Collective activities.
- Investment-specific activities.
- Partial completion.
- Investment-specific exceptions.

The process must make it possible to determine the outcome for each investment even when the overall process is still in progress.

## 5.4 Pattern C – Multiple components within one business process

Example: One parent business process contains multiple components, each representing a separate investment or a group of investments.

Components may execute independently or according to configured dependencies.

The number and scope of components depend on the use case.

## 5.5 Pattern D – Combination of execution models

A business process may combine:

- Shared process-level activities.
- Components that process groups of investments.
- Components that process investments individually.
- Activities that operate across all investments.
- Activities that operate on selected investments.

The use-case configuration determines the execution structure.

## 5.6 Illustrative use cases

| Use case | Possible execution structure |
|---|---|
| Deal Closing | Separate process per investment or a bulk request grouping multiple processes |
| Bulk NAV Processing | One bulk process with investment-specific execution contexts, or separate processes |
| VM Amendments | One parent process with multiple components or another configured structure |

These are examples, not fixed rules.

## 5.7 Investment-level outcome tracking

Regardless of the chosen execution structure, users must be able to view what happened for each investment.

For example, a bulk process may have:

- 95 investments completed.
- 3 investments awaiting information.
- 2 investments with provider rejections.

The user opening one investment must see its own outcome, relevant activities, documents, exceptions and history.

The user must not see another investment's exception as their own merely because both are associated with the same bulk process.

---

# 6. Process Initiation and Intake

## 6.1 Purpose

Process initiation establishes a business-process instance and creates the initial business context required for execution.

The platform must accept process initiation from configured upstream systems and authorised users where supported.

## 6.2 Initiation requirements

The initiation request should support:

- Business-process type.
- Business reference or correlation information.
- One or more investment references, where applicable.
- Required initiation attributes.
- Initial business data.
- Initial documents or document references.
- Requested execution context.
- Source-system information.
- Idempotency or duplicate-detection information.

The exact fields vary by business process.

## 6.3 Minimum initiation information

Not every field required for full execution must be available at initiation.

The process should be allowed to start when the minimum initiation requirements are met.

For example:

A Deal Closing request may contain the investment reference and initial transaction information, while certain instrument or bank-account details are still outstanding.

BPM should not reject the entire request simply because every downstream execution field is not yet available.

## 6.4 Missing information

When information is missing:

1. Identify which fields are missing.
2. Determine which activities require those fields.
3. Identify whether the information can be retrieved internally.
4. Determine whether it is expected from an upstream update.
5. Determine whether an external provider must be contacted.
6. Create a clarification or work item only when required.
7. Keep unaffected activities eligible for execution.

Missing information must not automatically result in a clarification for every missing field.

## 6.5 Initiation validation

Validation should cover:

- Business-process type.
- Required initiation attributes.
- Investment reference validation, where applicable.
- Duplicate request detection.
- Applicable business rules.
- Initial component applicability.
- Required association rules.

Validation failures must be reported clearly, with enough information for the source system or user to correct the request.

## 6.6 Initiation outcomes

Possible outcomes include:

- Accepted and initiated.
- Rejected due to invalid initiation information.
- Accepted with outstanding information.
- Accepted with investment association requiring resolution.
- Duplicate request identified.

The specific outcome and handling rules are configurable by business use case.

---

# 7. Component Management and Linking

## 7.1 Purpose

Components represent functional parts of a parent business process.

They allow the business journey to be broken into independently manageable units.

For Deal Closing:

- Instrument Creation.
- Bank Account Creation.

These are components of Deal Closing, not equivalent parent business processes.

## 7.2 Component requirements

Each component must have:

- A unique identifier.
- Component definition and version.
- Parent business-process reference, where linked.
- Investment association or inherited investment context.
- Its own lifecycle and status.
- Activities.
- Relevant business fields and documents.
- Dependencies.
- Clarifications and exceptions.
- Audit history.

## 7.3 Independent component initiation

A component may be initiated independently where the use case allows it.

For example, Instrument Creation may begin before the Deal Closing parent process exists.

The component retains its own identity and history.

## 7.4 Linking standalone components

When a suitable parent process is later identified, the standalone component may be linked to it.

Linking must preserve:

- Component ID.
- Existing activity history.
- Completed activity results.
- Existing field values and versions.
- Documents and document versions.
- Clarifications and exceptions.
- Existing audit history.
- Current lifecycle and status.

Linking must not recreate the component or reset its execution.

## 7.5 Linking validation

Before linking, BPM should validate:

- Business reference or correlation information.
- Component type and compatibility.
- Parent process eligibility.
- Investment association consistency.
- Existing owning-parent relationship.
- Applicable business rules.

If multiple possible parent processes match, BPM must not automatically select one. The relationship must be resolved through a controlled process.

A component already linked to another parent must not be silently transferred. Any transfer must follow an authorised unlink-and-link process with audit history.

## 7.6 Parent and component relationships

The parent-child grouping relationship and execution dependency are separate.

A component can belong to a parent without being required to wait for every other component.

Dependencies must be configured separately.

## 7.7 Component completion

A component may complete independently.

The parent process becomes complete only when its configured business completion conditions are satisfied.

A completed component does not automatically mean the parent process is complete.

---

# 8. Applicability and Dependency Management

Applicability and dependency are related but different concepts.

## 8.1 Component applicability

Applicability determines whether a component should exist for a particular business process or investment context.

Example:

A Deal Closing process may require Instrument Creation but may not require Bank Account Creation for every investment.

The applicability rule determines whether Bank Account Creation is required.

Applicability rules are configured for the business use case. BPM evaluates them using the available business data.

## 8.2 Applicability timing

Applicability is initially evaluated during process initiation.

It may be reevaluated when relevant business information changes through an amendment or accepted update.

If a component is no longer applicable after it has started or completed, BPM must not silently delete it. The change requires impact assessment and an appropriate business outcome.

## 8.3 Applicability outcomes

| Outcome | Meaning |
|---|---|
| Applicable | The component is required and should be created or retained. |
| Not Applicable | The component is not required under the evaluated business rules. |
| Pending Evaluation | Required information is not yet available to determine applicability. |

Not Applicable is not the same as Skipped.

Not Applicable means the component was determined not to be required.

Skipped means the component or activity was considered but was deliberately not executed under a runtime rule or authorised decision.

## 8.4 Dependencies

Dependencies determine when an activity or component may execute.

Examples:

- Instrument Creation must complete before Provider Submission.
- Bank Account Creation must complete before a dependent settlement activity.
- An approval must be completed before a request is submitted.
- An external event must be received before processing continues.
- NAV Processing may depend on another business process reaching a specified outcome.

## 8.5 Dependency scope

BPM should support dependencies between:

- Activities.
- Components.
- Business processes.
- Selected investment contexts or execution contexts.

Dependencies may be conditional and may use AND/OR prerequisite logic where required by the use case.

## 8.6 Dependency behaviour

If a prerequisite is not satisfied:

- Dependent activities remain Blocked.
- Independent activities may continue.
- The parent process remains open where required.
- BPM reevaluates the dependency when relevant information or events arrive.

A failure in one component should not automatically block unrelated components.

## 8.7 Cross-process dependencies

BPM must support explicitly configured dependencies between business processes.

For example:

- NAV Processing may depend on Deal Closing.
- Another process may be allowed to start before Investment Setup is complete.
- A particular process may require specific investment information before execution.

Investment association alone must never create an execution dependency.

Whether a process can start before Investment Setup is complete depends on its configured business rules.

---

# 9. Lifecycle and Status Management

Lifecycle management provides a consistent view of where a business process, component or activity stands.

The platform must distinguish business outcomes, waiting conditions, execution failures and successful completion.

## 9.1 Parent business-process statuses

### Initiated

**Meaning:** The business process has been successfully created and accepted by BPM.

**When to use:**

- The initiation request passed the required validation.
- The process instance exists.
- Execution has not meaningfully started.

**Example:** A Deal Closing request is accepted, and its components are created.

**Next possible states:** In Progress, Awaiting Action, Exception, Cancellation in Progress, Cancelled.

### In Progress

**Meaning:** The process is actively progressing through its configured activities and components.

**When to use:**

- One or more activities are executing.
- Components are progressing.
- The process is not waiting exclusively for an external or human action.

**Example:** Instrument Creation is progressing while Bank Account Creation is also being processed.

**Next possible states:** Awaiting Action, Exception, Completed, Failed, Cancellation in Progress.

### Awaiting Action

**Meaning:** The process cannot make meaningful further progress until an expected action or event occurs.

**When to use:**

- Required information is outstanding.
- An approval is pending.
- An external provider response is awaited.
- A user or operational action is required.

The detailed reason should be visible. The parent status must not conceal whether it is awaiting internal action, external response or information.

**Next possible states:** In Progress, Exception, Completed, Cancellation in Progress.

### Exception

**Meaning:** The process has encountered a business or operational issue requiring resolution.

**When to use:**

- An external provider rejects a request.
- Business data is invalid.
- A required business decision is unresolved.
- A business rule prevents normal progression.

A provider rejection should normally be represented as an exception, not as a technical Failed status.

**Next possible states:** In Progress, Awaiting Action, Completed, Failed, Cancellation in Progress.

### Completed

**Meaning:** All mandatory business outcomes and configured completion conditions have been satisfied.

**When to use:**

- Mandatory components have completed or received authorised dispositions.
- Required approvals and validations are complete.
- No mandatory execution remains outstanding.

Completed does not necessarily mean that every optional component or optional activity was executed.

Completed is a terminal business-process state unless an authorised reopening or amendment mechanism is explicitly provided.

### Failed

**Meaning:** The process cannot continue through normal execution because a technical or operational failure has made the process unsuccessful under the configured failure policy.

**When to use:**

- A mandatory technical operation has failed and recovery is exhausted.
- The process has been determined to be unrecoverable through normal execution.
- An authorised decision determines that the process must be recorded as failed.

A provider business rejection should not automatically make the parent process Failed.

The process may remain in Exception while business resolution is possible.

### Cancellation in Progress

**Meaning:** A cancellation request has been accepted, but outstanding cancellation actions have not yet been completed.

**When to use:**

- Activities must be stopped.
- External requests may require cancellation.
- In-flight work must be assessed.
- Completed actions may require compensation assessment.

### Cancelled

**Meaning:** The business process has been cancelled and its required cancellation handling has completed.

Cancellation does not mean that all previously completed external effects have been reversed.

Compensation may still be separately tracked if required.

## 9.2 Component statuses

Components use a more detailed lifecycle because they can wait for different types of action independently.

| Status | Meaning and when to use |
|---|---|
| Initiated | Component has been created and accepted. |
| In Progress | Activities are executing. |
| Awaiting Information | Required business information is outstanding. |
| Awaiting External Action | An external provider or system action/response is outstanding. |
| Awaiting User Action | An internal user or team must act. |
| Exception | A business or operational issue requires resolution. |
| Completed | Configured component completion conditions are satisfied. |
| Failed | Component execution cannot continue under normal recovery policy. |
| Cancellation in Progress | Cancellation actions are being performed. |
| Cancelled | Component cancellation is complete. |

A component should not become Failed merely because an external provider rejected a business request.

## 9.3 Activity statuses

| Status | Meaning | Typical use |
|---|---|---|
| Not Started | Activity has not been made eligible for execution. | A later step in a sequence. |
| Ready | All prerequisites are satisfied and the activity can start. | Waiting in the execution queue. |
| In Progress | Activity execution has started. | Validation or provider submission. |
| Waiting for External Response | An external response is outstanding. | Provider request submitted. |
| Waiting for User | Internal action is required. | Approval or manual review. |
| Blocked | A prerequisite or required condition is not satisfied. | Dependency not complete. |
| Completed | Activity outcome is successfully recorded. | Validation passed or provider confirmed. |
| Failed | Technical or execution failure occurred under the activity failure policy. | Technical failure after permitted recovery. |
| Cancelled | Activity was cancelled. | Process cancellation. |
| Skipped | Activity was considered but deliberately not executed. | Runtime rule or authorised decision. |

### Skipped versus Completed

Skipped must not be treated as Completed.

For a skipped activity, BPM must record:

- Reason.
- Rule or decision that caused the skip.
- Actor or system responsible.
- Timestamp.
- Relevant investment or execution context.

### Not Applicable versus Skipped

Not Applicable means the component or activity was not required under the evaluated applicability rules.

Skipped means it was within the process scope but was deliberately not executed.

These outcomes must remain distinguishable.

## 9.4 Parent status derivation

The parent status should reflect the overall business outcome of its components and mandatory activities.

The parent status must not be a simple copy of one component's status.

For example:

- One component Completed and another In Progress: parent remains In Progress.
- One component awaiting provider response while another continues: parent may be Awaiting Action or In Progress depending on the configured process-level status policy.
- One component has a business exception: parent reflects Exception or Awaiting Action according to the business rules.
- An optional component is Skipped: this does not necessarily prevent parent completion.
- A mandatory component has Failed: parent cannot complete unless an authorised recovery, waiver or alternative outcome is accepted.

For bulk processes, the parent may remain in progress while individual investments have completed.

The business process must support partial outcomes where the use case requires them.

## 9.5 Lifecycle transition governance

Every status transition must have:

- Permitted source status.
- Permitted target status.
- Trigger or event.
- Authorised actor or system.
- Required validation.
- Timestamp.
- Reason or outcome where relevant.

Invalid status transitions must be prevented.

Status overrides must be controlled, authorised and audited.

---

# 10. Clarification Management

## 10.1 Purpose

Clarifications manage formal requests for missing, incorrect or additional information.

They provide a structured alternative to managing questions entirely through email or informal comments.

## 10.2 Clarification triggers

Clarifications may arise from:

- External provider requests.
- Upstream data gaps.
- Internal operational review.
- Business-rule validation.
- Amendment assessment.
- Inconsistent or incomplete documents.

Not every missing field must create a clarification. BPM should first determine whether the information can be obtained through another configured mechanism.

## 10.3 Clarification scope

A clarification may relate to:

- Business process.
- Component.
- Activity.
- One investment.
- Multiple investments.
- A specific field.
- A document.
- An amendment.

A clarification in a bulk process must identify the affected investment or investments where applicable.

## 10.4 Clarification ownership

The platform must distinguish:

- Requester.
- Recipient or response provider.
- Internal clarification owner.
- Resolution authority.

These roles may be different.

For example, an external provider may supply information, while an internal operations user reviews and accepts the response.

## 10.5 Clarification lifecycle

Suggested statuses:

| Status | Meaning |
|---|---|
| Draft | Clarification is being prepared. |
| Open | Request has been issued and is awaiting response. |
| Response Received | A response has arrived but has not yet been validated or accepted. |
| Under Review | An authorised user or system is reviewing the response. |
| Resolved | The clarification has been accepted and the issue is resolved. |
| Rejected | The response is insufficient or unacceptable. |
| Cancelled | The clarification is no longer required. |
| Closed | Administrative closure after resolution or cancellation. |

A response received must not automatically mean the clarification is resolved.

The response may need validation or business review.

## 10.6 Clarification data

A clarification should capture:

- Clarification ID.
- Business-process reference.
- Component and activity reference.
- Investment context.
- Requester and recipient.
- Internal owner.
- Category.
- Question or information required.
- Affected fields and documents.
- Priority.
- Due date.
- Response SLA.
- Resolution SLA.
- Blocking scope.
- Current status.
- Version and response history.
- Creation, response and resolution timestamps.

## 10.7 Blocking behaviour

A clarification should block only the activities that depend on the missing information.

For example, a missing bank-account field should not automatically block unrelated Instrument Creation work.

For a bulk process, an investment-specific clarification should not unnecessarily block other investments.

A shared process-level clarification may block the entire process or selected activities when the configured dependency requires it.

## 10.8 SLA management

Response SLA and resolution SLA must be distinct.

- Response SLA measures how long the recipient has to provide information.
- Resolution SLA measures how long the internal process takes to review and resolve the clarification.

Business calendars, time zones, pause/resume behaviour and escalation rules require further detailed policy definition.

## 10.9 MVP and scalability

**MVP**

- Create and track clarifications.
- Link to process, component, activity and investment context.
- Assign an internal owner.
- Record requests and responses.
- Support basic status transitions.
- Track due dates and overdue items.

**Scalable foundation**

- Separate response and resolution SLAs.
- Multiple communication channels.
- Multiple clarifications per component or investment.
- Escalations and business calendars.
- Advanced ownership and routing.
- Integration with external communication channels.

---

# 11. Exception Management

## 11.1 Purpose

Exception management provides controlled handling of conditions that prevent normal process execution or require investigation.

An exception is a business record, not merely an error message.

## 11.2 Exception categories

| Category | Description | Example |
|---|---|---|
| Business | Business outcome prevents normal progression. | Provider rejection. |
| Data | Business data is missing, invalid or inconsistent. | Invalid investment information. |
| Technical | Technical execution problem. | API timeout. |
| Integration | Communication or message-processing problem. | Invalid callback correlation. |
| Workflow | Workflow execution problem. | Unexpected workflow transition. |
| Operational | Human or operational intervention is required. | Manual investigation. |

## 11.3 Provider rejection versus technical failure

This distinction is important.

**Provider business rejection**

A provider may reject a request because of business information or a business decision.

This should normally be treated as an Exception.

The appropriate response may be:

- Review the rejection.
- Request clarification.
- Correct business data.
- Submit a new business request where appropriate.
- Obtain an authorised decision.

It should not trigger blind technical retries.

**Technical failure**

An API timeout, network issue or service outage may be eligible for automatic retry.

If the permitted retry policy is exhausted, the activity may become Failed and require support intervention.

## 11.4 Exception scope

Exceptions must support:

- Process-level exceptions.
- Component-level exceptions.
- Activity-level exceptions.
- Investment-specific exceptions.
- Shared multi-investment exceptions.

For example, a bulk NAV process may have a shared technical issue affecting the entire batch and separate data exceptions affecting only individual investments.

## 11.5 Exception lifecycle

Suggested lifecycle:

1. Detected.
2. Classified.
3. Assigned or automatically handled.
4. Under investigation or recovery.
5. Resolved.
6. Closed.

Some technical exceptions may be resolved automatically without creating a human work item.

## 11.6 Exception ownership

Exception ownership must be dynamic.

It should not be permanently determined only by exception category.

The responsible team may depend on:

- Business process.
- Component.
- Activity.
- Investment.
- Exception reason.
- Provider.
- Operational responsibility.
- Required permissions.

Execution responsibility, retry eligibility, assignment and exception coordination should remain separate concepts.

## 11.7 Exception information

An exception should record:

- Exception ID.
- Process, component and activity.
- Investment or investment group where applicable.
- Category and reason.
- Severity.
- Details.
- Timestamp.
- Owner and team.
- Retry eligibility and count.
- Resolution information.
- Related clarification or amendment.
- Status and history.

## 11.8 Exception visibility

Exceptions must be visible from:

- Central Work Queue.
- Business Process Details.
- Component Details.
- Activity Details.
- Investment workspace.
- Operational dashboards.

Users must be able to navigate to the exact context in which the exception occurred.

## 11.9 MVP and scalability

**MVP**

- Exception creation and classification.
- Basic assignment and ownership.
- Manual resolution.
- Retry eligibility.
- Audit history.
- Visibility in process and component views.

**Scalable foundation**

- Automated classification.
- Dynamic routing.
- Advanced severity and priority policies.
- Automated recovery.
- SLA and escalation management.
- Investment-level exception analytics.

---

# 12. Amendment Management and Business Data Versioning

## 12.1 Purpose

Business information may change after a process has started or after some activities have completed.

The BPM platform must manage these changes without unnecessarily restarting the entire business process.

## 12.2 Amendment principles

- Every accepted amendment creates a new business-data version.
- An amendment may contain multiple related field or document changes.
- Only affected components should receive new component versions where appropriate.
- Unaffected components retain their existing versions and history.
- The parent process maintains a reference to the current relevant component versions.
- Impact assessment determines which activities must be revalidated or re-executed.
- Completed activities should be preserved when their results remain valid.

## 12.3 Amendment scope

An amendment may affect:

- One investment.
- Multiple investments.
- A component.
- Multiple components.
- Shared process-level data.
- An entire business process.

The scope must be explicit.

## 12.4 Amendment impact categories

| Impact | Meaning | Expected handling |
|---|---|---|
| No impact | Change does not affect execution. | Preserve existing activities. |
| Affected – Not Started | A future activity depends on the changed information. | Use the new information when activity starts. |
| Affected – In Progress | Running activity may be using old information. | Assess whether it must be stopped or restarted. |
| Affected – Completed | Completed result may no longer be valid. | Revalidate or re-execute selectively. |
| No Longer Applicable | A component or activity is no longer required. | Assess and apply an authorised disposition. |
| Newly Applicable | New information makes a component or activity necessary. | Create or activate the required work. |
| Downstream Impact | Other dependent activities are affected. | Assess transitive impact. |

## 12.5 Selective impact assessment

Example:

A bulk NAV process contains 100 investments.

An amendment changes information for Investment A only.

BPM should:

1. Identify the changed fields.
2. Identify activities and components using those fields.
3. Identify the affected investment context.
4. Assess dependent activities.
5. Identify completed results that may no longer be valid.
6. Create a new business-data version.
7. Revalidate or re-execute only affected work.
8. Preserve the other 99 investments' valid results.

If shared process-level data changes, the impact assessment must cover all affected investments.

## 12.6 Amendment lifecycle

Suggested lifecycle:

- Draft.
- Submitted.
- Under Impact Assessment.
- Awaiting Approval.
- Approved.
- Rejected.
- Applied.
- Completed.
- Cancelled.

An amendment must not be applied before required approvals and impact assessment are complete.

## 12.7 Amendment versus technical recovery

These are different operations.

**Amendment**

Changes business information and may create a new business-data or component version.

**Retry or recovery**

Attempts to complete an unsuccessful technical execution without necessarily changing business data.

A technical retry must not automatically create a new business amendment.

## 12.8 Version dimensions

The platform must distinguish:

- Business-data version.
- Component version.
- Business-process definition version.
- Workflow execution and attempt history.
- Document version.

These versions serve different purposes and must not be treated as one common version number.

## 12.9 MVP and scalability

**MVP**

- Record amendments.
- Capture changed information.
- Assess affected activities.
- Support selective revalidation and re-execution.
- Preserve previous versions.
- Audit decisions.

**Scalable foundation**

- Transitive impact analysis.
- Automated field-to-activity impact detection.
- Multi-investment amendment handling.
- Advanced approval rules.
- Selective application of updated business rules to running instances, subject to migration governance.

---

# 13. Business Field Catalogue and Data Management

## 13.1 Purpose

BPM must provide a central catalogue of business fields used throughout the business process lifecycle.

The catalogue must cover information that is:

- Received from upstream systems.
- Captured by users.
- Retrieved from other systems.
- Validated by activities.
- Used by external provider interactions.
- Updated through amendments.
- Produced by BPM or internal systems.

It must not be limited to the fields used in one activity.

## 13.2 Central field definitions

Each field should have one canonical definition.

The same field may be used by several components and activities without creating duplicate field definitions.

For example, Investment Currency may be used by:

- Investment Setup.
- Instrument Validation.
- Provider Submission.
- NAV Processing.
- Reporting Setup.

Each activity references the same canonical field definition.

## 13.3 Field ownership and scope

The platform must distinguish:

**Process-level fields**

Information shared across the business process.

Example: common processing date.

**Investment-level fields**

Information specific to an investment.

Example: investment currency or investment-specific NAV value.

**Component-level fields**

Information owned or maintained by a component.

A component may reference process-level or investment-level fields without duplicating their definitions.

The exact field ownership and scope depend on the business use case.

## 13.4 Field metadata

The central catalogue should capture:

- Field ID.
- Field name.
- Business description.
- Data type.
- Business meaning.
- Scope: process, investment or component.
- Applicable component, where relevant.
- Mandatory classification.
- Conditional mandatory rules.
- Source.
- Authoritative owner.
- Editable actors or roles.
- Validation rules.
- Activities that capture the field.
- Activities that read or use the field.
- Activities that validate the field.
- Activities or systems that update the field.
- Activities that produce the field.
- Versioning behaviour.
- Sensitivity and masking classification.

## 13.5 Mandatory classifications

Fields should support:

- Initiation mandatory.
- Execution mandatory.
- Optional.
- Conditional mandatory.

A field may be optional at initiation but mandatory before a specific activity can execute.

## 13.6 Activity-to-field relationships

Activities should declare how they interact with canonical fields.

Recommended relationships:

- Captured by.
- Read/Used by.
- Validated by.
- Updated through.
- Produced by.

For example:

**Business Field: Instrument Currency**

- Captured by: Upstream Initiation.
- Validated by: Instrument Validation.
- Read/Used by: Provider Submission.
- Read/Used by: Internal Instrument Creation.
- Updated through: Amendment.

Validation rules should be centrally defined or referenced through business rule definitions. Activities identify which fields they validate.

## 13.7 Component-level field summary

Users must be able to view relevant business fields from the component details page.

The summary should show:

- Field name.
- Current value.
- Mandatory classification.
- Completeness.
- Source.
- Last updated.
- Validation status.
- Version.
- Activities that use or update the field.

The component summary may include inherited or shared parent-level fields as read-only contextual information.

It must not create a duplicate field catalogue.

## 13.8 Field completeness

Field completeness must be assessed independently from document completeness.

For example, a component may have all mandatory fields populated but still be missing a required document.

BPM must show these as separate conditions.

## 13.9 Field authority and conflict handling

The platform must define which source is authoritative when multiple systems or users can update the same field.

A change must not silently overwrite a newer or authoritative value.

The exact source precedence rules are use-case dependent and require business validation.

## 13.10 MVP and scalability

**MVP**

- Central field catalogue.
- Field ownership and scope.
- Mandatory classifications.
- Source and validation metadata.
- Activity-field relationships.
- Field completeness.
- Component-level field summary.

**Scalable foundation**

- Advanced field lineage.
- Automated impact analysis.
- Source precedence and conflict resolution.
- Field-level permissions.
- Advanced version comparison.
- Configurable data-quality rules.

---

# 14. Document Catalogue and Document Management

## 14.1 Purpose

BPM must manage documents received, generated, reviewed and submitted during business-process execution.

The platform must provide visibility into document requirements and completeness.

Document association rules depend on the business use case.

## 14.2 Document scope and association

Documents may be associated with:

- Business process.
- Investment.
- Component.
- Activity or task.
- Clarification.
- Amendment.
- External provider interaction.

A document may relate to multiple records while retaining one logical document identity and version history.

The use case determines which association patterns are applicable.

## 14.3 Document catalogue

The central Document Type Catalogue should define:

- Document type ID.
- Document name.
- Description.
- Business purpose.
- Applicable scope.
- Applicable component.
- Activity or task where required.
- Direction: received, generated, submitted or returned.
- Source.
- Mandatory classification.
- Conditional requirements.
- Validation rules.
- Versioning behaviour.
- Retention requirements.
- Access permissions.
- External sharing eligibility.

## 14.4 Document instance and version

The platform must distinguish:

**Document Type**

Defines the category of document.

**Document Instance**

Represents a specific logical document.

**Document Version**

Represents an immutable version of that document.

A document may have multiple versions.

The latest valid version is considered current, while previous versions remain available for history and audit.

Replacing a document must not destroy its previous version.

## 14.5 Multiple instances

The platform must allow multiple distinct documents of the same document type.

For example, an investment may have multiple supporting documents of the same category.

## 14.6 Unclassified documents

Users or systems must be able to upload a document even when its document type is not yet known.

The document may be marked:

- Unclassified.
- Pending Classification.

It must not be rejected solely because its type is unknown.

An authorised user can classify it later.

## 14.7 Document validation

Validation may include:

- File type.
- File size.
- Malware checks.
- Metadata validation.
- Duplicate detection.
- Document type validation.
- Business-specific content requirements.

Unsafe documents should be quarantined according to the organisation's security policies.

## 14.8 Document completeness

Document completeness must be assessed separately from field completeness.

A business process may be:

- Field complete but document incomplete.
- Document complete but field incomplete.
- Both complete.
- Neither complete.

The UI must show these distinctions.

## 14.9 Document access

Access permissions must distinguish:

- View.
- Upload.
- Download.
- Replace.
- Share.
- Delete.

External sharing must require explicit authorisation.

## 14.10 Document versioning and amendments

When a document changes through an amendment:

- Create a new document version.
- Preserve the previous version.
- Link the new version to the relevant amendment and business-data version.
- Assess whether completed activities relying on the previous version remain valid.

## 14.11 MVP and scalability

**MVP**

- Document catalogue.
- Upload and classification.
- Document instances and versions.
- Mandatory and optional document rules.
- Document completeness.
- Access permissions.
- Linking documents to relevant business records.

**Scalable foundation**

- Advanced classification.
- Automated content validation.
- Duplicate detection.
- External sharing workflows.
- Advanced retention and archive policies.
- Automated document-to-amendment impact analysis.

---

# 15. Cross-Task Field and Document Traceability

## 15.1 Purpose

The platform must provide end-to-end traceability between business data, documents and the activities that interact with them.

It must be possible to answer:

- Which activity captured a field?
- Which activities read or use it?
- Which activity validated it?
- Which external provider received it?
- Which activity updated it?
- Which task generated a document?
- Which documents are mandatory before an activity can proceed?
- Which documents are linked to an amendment?
- Which completed activities are affected by a field or document change?

## 15.2 Many-to-many relationships

Fields and documents may be associated with multiple activities.

An activity may also use multiple fields and documents.

The platform must support these relationships without duplicating canonical field or document definitions.

## 15.3 Example

**Business Field: Instrument Currency**

- Captured by: Upstream Initiation.
- Validated by: Instrument Validation.
- Read/Used by: Provider Submission.
- Read/Used by: Internal Instrument Creation.
- Updated through: Amendment.

**Document: Instrument Application**

- Received during: Process Initiation.
- Validated by: Document Validation.
- Reviewed by: Operations Review.
- Submitted through: Provider Submission.

## 15.4 UI requirements

Users should be able to navigate:

- From a field to the activities that use it.
- From an activity to its input and output fields.
- From a document to the activities that require or produce it.
- From an amendment to affected fields, documents and activities.
- From a provider interaction to the submitted fields and documents.

---

# 16. Work Item Management

## 16.1 Purpose

Work Item Management provides a common mechanism for assigning and tracking human actions across all business processes.

The Work Queue must not be limited to Deal Closing.

## 16.2 Work item triggers

A work item may be created for:

- Approval.
- Missing information review.
- External clarification.
- Provider rejection investigation.
- Technical failure investigation.
- Amendment impact review.
- Compensation.
- Manual operational intervention.

## 16.3 Activity versus work item

An activity represents a workflow step.

A work item represents an actionable assignment.

One activity may generate multiple work items.

For example, a review activity may require separate approval from two authorised users.

## 16.4 Work item lifecycle

| Status | Meaning |
|---|---|
| Created | Work item has been created. |
| Available | Work item is available for assignment or claiming. |
| Assigned | Assigned to a user or team. |
| In Progress | User has started work. |
| Completed | Required action is completed. |
| Reassigned | Ownership has changed. |
| Suspended | Work is temporarily paused. |
| Cancelled | Work is no longer required. |
| Rejected | Work item outcome has been rejected, where applicable. |
| Expired | Work item has passed its permitted validity or due condition. |

Approval rejection is a business outcome, not automatically a work-item failure.

## 16.5 Assignment

The platform should support:

- Individual assignment.
- Team assignment.
- Rule-based assignment.
- Manual assignment.
- Claiming.
- Reassignment.
- Delegation.
- Escalation.

Assignment criteria may include:

- Business process.
- Component.
- Activity.
- Product or investment type.
- Region.
- Role.
- Workload.
- Availability.

## 16.6 Bulk and investment context

A work item may cover:

- One investment.
- Multiple investments.
- A whole process.
- A shared batch activity.

Alternatively, the use case may create separate work items for each investment.

Both patterns must be supported.

The Work Queue must display the relevant investment context, including all affected investments when a work item covers multiple investments.

The activity-to-work-item relationship and execution scope are configurable.

## 16.7 Central Work Queue

The platform should provide:

- My Tasks.
- Team Tasks.
- Unassigned Tasks.
- Approvals.
- Clarifications.
- Exceptions.
- Overdue Tasks.
- High Priority Tasks.

Users should be able to filter by:

- Investment.
- Business process.
- Process type.
- Component.
- Activity.
- Status.
- Assigned user or team.
- Priority.
- Due date.

## 16.8 Completion and reassignment

Completed work items must not be silently reassigned.

If completed work needs to be reviewed again, the platform should create a new work item or use an authorised reopen mechanism.

## 16.9 Segregation of duties

The platform must support separation of responsibilities.

For example, a user who initiates an action may not be permitted to approve the same action where maker-checker controls apply.

## 16.10 SLAs and notifications

Work-item SLAs are separate from clarification SLAs.

Notifications may be sent through:

- In-app notifications.
- Email.
- Enterprise messaging.
- Configured APIs.

Mandatory alerts must not be suppressed by ordinary user preferences.

## 16.11 MVP and scalability

**MVP**

- Central work queue.
- Individual and team assignment.
- Basic claiming and reassignment.
- Due dates and priorities.
- Completion and audit.
- Investment and process context.

**Scalable foundation**

- Advanced workload balancing.
- Delegation.
- Escalation.
- Business calendars.
- Advanced routing.
- Concurrency controls.
- Notification preferences and rules.

---

# 17. Comments and Collaboration

## 17.1 Purpose

Comments provide contextual collaboration among users working on business processes.

They must not replace formal BPM records such as clarifications, work items, exceptions or audit events.

## 17.2 Comment scope

Comments should be supported on:

- Business process.
- Component.
- Activity or task.
- Field.
- Document.
- Clarification.
- Amendment.
- Exception.
- External provider interaction, where appropriate.

## 17.3 Comment functionality

The platform should support:

- Add comments.
- Reply to comments.
- Threaded discussions.
- @mentions.
- Assign comments to individuals or teams.
- Resolve and reopen comments.
- View author and timestamp.
- Maintain edit history.
- Control visibility.

Assignment of a comment should create or associate a work item only when an actionable task needs to be tracked.

Not every comment should become a work item.

## 17.4 Comment statuses

| Status | Meaning |
|---|---|
| Open | Discussion or follow-up remains active. |
| Resolved | Discussion or issue has been addressed. |
| Reopened | Previously resolved discussion requires further attention. |

Assignment status should be maintained separately.

## 17.5 Comments versus other BPM records

| Record | Purpose |
|---|---|
| Comment | Collaboration and contextual discussion. |
| Clarification | Formal request for information and response. |
| Work Item | Assigned action that must be completed. |
| Exception | Business or operational problem. |
| Audit Event | Immutable record of what happened. |

## 17.6 Benefits

- Keeps discussions with the relevant business record.
- Reduces reliance on disconnected email conversations.
- Preserves operational context.
- Improves handoffs.
- Provides accountability.
- Makes decisions and rationale easier to review.

## 17.7 MVP and scalability

**MVP**

- Comments on process, component and activity.
- Replies.
- Author and timestamp.
- Basic @mentions.
- Assignment.
- Internal visibility.
- Resolve and reopen.
- Notifications.

**Scalable foundation**

- Comments on fields, documents, clarifications, amendments and exceptions.
- Advanced permissions.
- Teams and configurable notification rules.
- Full edit history.
- Attachments and links.
- External participant comments, if required.

---

# 18. External Provider and Integration Interaction Management

## 18.1 Purpose

BPM must coordinate business-process interactions with external providers and other enterprise systems.

External interactions must be traceable and must not rely on a synchronous request remaining open for the entire business journey.

## 18.2 Interaction requirements

Each external interaction should be associated with:

- Business process.
- Component.
- Activity.
- Relevant investment or investments.
- Request identifier.
- Correlation identifier.
- External provider.
- Request type.
- Business-data version.
- Request and response timestamps.
- Current interaction status.

## 18.3 Asynchronous interaction

A typical interaction is:

1. BPM prepares a request.
2. BPM submits the request.
3. External provider acknowledges receipt.
4. BPM waits for the final response.
5. Provider sends the final response or BPM performs a status enquiry.
6. BPM validates and processes the response.
7. Workflow execution progresses according to the business outcome.

Acknowledgement and final business response are different events.

An acknowledgement must not be treated as successful business completion.

## 18.4 Interaction statuses

| Status | Meaning |
|---|---|
| Prepared | Request is prepared but not submitted. |
| Submitted | Request has been sent. |
| Acknowledged | Provider confirms receipt. |
| Awaiting Response | Final response is outstanding. |
| Response Received | Response has arrived. |
| Processing | BPM is validating and processing the response. |
| Succeeded | Interaction completed successfully. |
| Rejected | Provider returned a business rejection. |
| Timed Out | Expected response did not arrive within the permitted period. |
| Failed | Technical interaction failure occurred. |
| Cancelled | Interaction was cancelled. |
| Superseded | A newer interaction or request has replaced it. |

## 18.5 Duplicate prevention

BPM must prevent duplicate business transactions caused by repeated messages, retries or callbacks.

Before resubmitting an interaction with an uncertain outcome, BPM should determine whether the original request was accepted or processed.

## 18.6 Late and out-of-order responses

A late response must be checked against:

- Original request.
- Correlation identifier.
- Active process/component version.
- Relevant business-data version.
- Current interaction status.

A late response must not silently overwrite newer business information or cause an invalid workflow transition.

The original response must remain traceable.

## 18.7 Retry behaviour

Retry policies should be configurable by provider and operation.

Technical failures may be eligible for retry.

Business rejections should not be blindly retried.

Where the outcome is unknown, status enquiry or reconciliation should occur before resubmission when supported.

## 18.8 Investment context

An external interaction may concern:

- The entire process.
- One investment.
- Multiple investments.
- A specific component or execution context.

The use case determines the scope.

The investment-level workspace must display relevant provider interactions and outcomes.

---

# 19. Reconciliation and Process Consistency

## 19.1 Purpose

Reconciliation ensures BPM execution records remain consistent with upstream systems, external providers and other participating systems.

## 19.2 Reconciliation scenarios

Examples:

- Request submitted but no callback received.
- Provider processed the request but BPM did not receive the response.
- Duplicate callback received.
- Provider status differs from BPM status.
- Investment reference cannot be matched.
- External interaction remains unresolved.
- Business process and provider outcomes are inconsistent.

## 19.3 Reconciliation requirements

BPM should support:

- Identification of unresolved interactions.
- Status enquiries where supported.
- Matching using reliable identifiers.
- Quarantine of unknown or unmatched messages.
- Controlled replay.
- Resolution tracking.
- Audit history.

Unknown correlations must not be resolved using fuzzy matching without controlled review.

## 19.4 Bulk reconciliation

Bulk processing must support both:

- Batch-level reconciliation.
- Investment-level reconciliation.

For example, a batch may have completed for 95 investments while five investment-level outcomes remain unresolved.

The platform must show these outcomes separately.

---

# 20. Cancellation, Termination and Compensation

## 20.1 Definitions

**Cancellation**

Stopping a business process because it is no longer required.

**Termination**

Ending a business process because it cannot or should not continue.

**Compensation**

A corrective action to address the effect of an already completed business activity.

These are different business outcomes.

## 20.2 Parent cancellation

When a parent process is cancelled:

1. Identify all components and activities.
2. Stop activities that have not started.
3. Assess in-progress activities.
4. Request external cancellation where supported.
5. Assess completed actions for compensation.
6. Complete required cancellation handling.
7. Mark the process Cancelled when appropriate.

## 20.3 Component cancellation

A component may be cancelled independently where permitted.

Cancelling a component must not automatically cancel sibling components or the parent process.

The parent completion rules determine whether the process can still complete.

## 20.4 Activity cancellation

Activity cancellation depends on its current state.

- Not Started: may be cancelled.
- Ready: may be cancelled.
- In Progress: requires controlled stopping or recovery.
- Waiting for External Response: cancellation may require external interaction.
- Completed: cannot simply be cancelled; compensation may be required.

## 20.5 Compensation

Compensation must be tracked separately from the original completed activity.

The original activity remains Completed.

Compensation has its own:

- Identifier.
- Status.
- Execution history.
- Provider interactions.
- Retry policy.
- Exceptions.
- Work items.
- Audit events.

A business process may be terminated while compensation remains outstanding.

The business outcome and compensation outcome must be distinguishable.

## 20.6 Open business decisions

Further decisions are required for:

- Which operations are reversible.
- Which external providers support cancellation.
- What happens when cancellation is not supported.
- What happens when compensation fails.
- Whether authorised waivers are permitted.

---

# 21. User Roles, Security and Permissions

## 21.1 Purpose

The platform must ensure that users can access and perform only the actions permitted by their responsibilities.

Security must cover business-process access, investment context, components, data, documents and operational actions.

## 21.2 Access-control approach

The product should support:

- Role-based access control (RBAC).
- Team-based access.
- Attribute-based access control (ABAC).

Permissions may depend on:

- Business process.
- Investment.
- Component.
- Activity.
- Product or region.
- Data sensitivity.
- User role.
- Team membership.

## 21.3 Logical roles

Illustrative roles include:

- Operations Maker.
- Operations Checker.
- Operations Supervisor.
- Integration Support.
- Business Support.
- BPM Administrator.
- Auditor.

These are logical roles, not a final organisation-specific role catalogue.

## 21.4 Action-level permissions

Permissions must distinguish:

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

Permission to view a process must not automatically grant permission to perform all actions on it.

## 21.5 Segregation of duties

Examples:

- A maker may not approve their own action where maker-checker control applies.
- A user changing business data may not approve the same change where prohibited.
- Technical support may retry a technical operation but must not approve a business exception.
- A BPM administrator may manage configuration but must not automatically receive business approval permissions.

## 21.6 Investment-level security

Investment-level visibility must respect the user's access rights.

A user must not gain access to restricted investment information merely because an investment is associated with a process they can view.

Where a process contains multiple investments, the platform must support appropriate visibility restrictions for the relevant investment contexts.

## 21.7 Data and document security

The platform must support:

- Sensitive-field masking.
- Document permissions.
- Data minimisation for external providers.
- Encryption.
- Secret protection.
- Export and download controls.
- Access logging.

## 21.8 Configuration governance

Configuration administration must be separated from business execution.

Material configuration changes should use maker-checker approval and controlled publishing.

---

# 22. Audit Trail and Business Events

## 22.1 Purpose

BPM must maintain a comprehensive history of business-process activity.

Users must be able to understand what happened, when it happened, who or what caused it and why.

## 22.2 Audit events

Examples include:

- Process initiated.
- Investment associated.
- Investment association changed.
- Component created.
- Component linked.
- Activity started.
- Activity completed.
- Activity skipped.
- Provider request submitted.
- Provider response received.
- Clarification created.
- Clarification resolved.
- Exception raised.
- Exception resolved.
- Amendment approved.
- Business data updated.
- Document uploaded.
- Document replaced.
- Work item assigned.
- Approval completed.
- Process cancelled.
- Compensation initiated.

## 22.3 Audit information

Each audit event should capture:

- Event ID.
- Event type.
- Business-process reference.
- Component and activity reference.
- Investment context, where applicable.
- Actor or system.
- Timestamp.
- Previous and new values where relevant.
- Reason or rationale.
- Related record references.

## 22.4 Investment-level history

The investment workspace must provide a consolidated history of relevant events across all associated business processes.

It should not create duplicate events or lose the identity of the original business record.

## 22.5 Audit immutability

Audit events must not be silently modified or deleted.

Corrections should be represented through additional events.

---

# 23. Notifications and Communication

## 23.1 Purpose

Notifications inform users and teams when action is required or when important business events occur.

## 23.2 Notification triggers

Examples:

- New work item assigned.
- Work item approaching due date.
- Clarification response received.
- Clarification overdue.
- Exception raised.
- Exception assigned.
- Amendment awaiting approval.
- Provider response received.
- Process completed.
- Process requires intervention.

## 23.3 Channels

Potential channels:

- In-app.
- Email.
- Enterprise messaging.
- Configured APIs.

The actual channel availability depends on enterprise integration requirements.

## 23.4 Notification principles

- Notifications should be event-driven.
- Mandatory alerts must not be suppressed.
- Avoid duplicate and excessive notifications.
- Users should be able to navigate to the relevant business record.
- Sensitive information must not be exposed through notification content.

---

# 24. Configuration and Administration

## 24.1 Purpose

The BPM platform must allow different business processes to be defined without hardcoding every process into the application.

Configuration should determine how a business process behaves.

## 24.2 Configuration areas

Business-process configuration should cover:

- Process definitions.
- Component definitions.
- Activity definitions.
- Business fields.
- Document types.
- Applicability rules.
- Dependency rules.
- Lifecycle and status transitions.
- Assignment rules.
- Clarification policies.
- Exception policies.
- Amendment impact rules.
- Integration definitions.
- Validation rules.
- Completion criteria.
- Business calendars and SLAs.

## 24.3 YAML as authoritative configuration

The agreed direction is to use YAML as the primary and authoritative configuration format.

A possible organisation is:

    bpm-config/
      business-processes/
        deal-closing/
          process.yaml
      components/
        instrument-creation/
          component.yaml
        bank-account-creation/
          component.yaml
      activities/
      fields/
      document-types/
      rules/
      integrations/
      policies/
      schemas/

The UI may be introduced later as a configuration authoring experience, but it must use the same underlying configuration model and publishing controls.

## 24.4 Configuration lifecycle

Suggested lifecycle:

1. Draft.
2. Validated.
3. Under Review.
4. Approved.
5. Published.
6. Retired.

Published configuration must be immutable.

A change to a published definition creates a new version.

## 24.5 Running process behaviour

New process instances use the active published definition.

Existing running instances remain associated with the definition version under which they were initiated, unless an authorised migration mechanism is introduced.

Migration of running processes requires impact assessment, approval and audit.

## 24.6 Configuration governance

The configuration process should support:

- Source control.
- Review and approval.
- Automated validation.
- Environment promotion.
- Version comparison.
- Rollback.
- Audit history.

Secrets must not be stored in YAML configuration.

## 24.7 Use-case configuration versus common platform capabilities

| Capability | Common platform | Use-case configuration |
|---|---|---|
| Process lifecycle | Lifecycle framework | Permitted statuses and transitions |
| Components | Component management | Component definitions |
| Activities | Workflow execution | Activity definitions |
| Investment association | Association management | Required investment rules and derivation |
| Bulk execution | Execution framework | Bulk execution structure |
| Fields | Central catalogue | Field definitions and rules |
| Documents | Document management | Document types and requirements |
| Clarifications | Clarification management | Categories and routing |
| Exceptions | Exception management | Business-specific policies |
| Dependencies | Dependency evaluation | Dependency rules |
| Amendments | Amendment management | Impact categories and rules |
| Work items | Work Queue | Assignment and role rules |
| Reporting | Dashboard framework | Business KPIs and filters |

---

# 25. Dashboards, Reporting and Operational Monitoring

## 25.1 Purpose

BPM must provide native dashboards and operational reporting.

Dashboards are a core BPM capability, not merely an optional integration with an external reporting platform.

## 25.2 Dashboard perspectives

### Business Process Dashboard

Shows:

- Total process instances.
- Processes by status.
- Process completion trends.
- Turnaround time.
- Processes awaiting action.
- Processes with exceptions.
- Process volumes by type.

### Investment Workspace and Reporting

Shows:

- All business processes associated with an investment.
- Process status and history.
- Outstanding work.
- Open clarifications and exceptions.
- Amendments.
- Relevant components and investment-level execution.

No overall investment status or progress calculation is assumed at this stage.

### Operations Dashboard

Shows:

- My work items.
- Team work items.
- Unassigned work.
- Overdue tasks.
- Clarifications awaiting response.
- Exceptions requiring action.
- SLA breaches.
- Operational backlog.

### Management Dashboard

Shows:

- Process volumes.
- Completion rates.
- Turnaround times.
- SLA performance.
- Rework.
- Exception trends.
- Provider performance.
- Operational workload.

### Technical and Integration Dashboard

Shows:

- API success and failure rates.
- Integration latency.
- Retry volumes.
- Callback backlog.
- Unresolved interactions.
- Duplicate messages.
- Reconciliation issues.
- Processing backlogs.

## 25.3 Drill-down

Every dashboard measure should support appropriate drill-down.

For example:

A user should be able to navigate from an overdue work-item count to the relevant work items, investment, business process, component and activity.

Access controls must apply to all drill-down views.

## 25.4 KPI definitions

The platform must define metrics consistently.

Examples:

- Process start time.
- Process completion time.
- Business turnaround time.
- Internal processing time.
- External waiting time.
- Clarification response time.
- Clarification resolution time.
- Work-item completion time.
- Exception resolution time.

The treatment of weekends, holidays, paused periods, cancellations and failed processes must be defined.

## 25.5 MVP and scalability

**MVP**

- Native operational dashboard.
- Process counts by status.
- Work Queue metrics.
- Clarification and exception metrics.
- Basic turnaround reporting.
- Search and drill-down.

**Scalable foundation**

- Management analytics.
- Provider performance.
- Advanced trend analysis.
- Investment-level aggregated reporting.
- Configurable KPI definitions.
- Advanced filters and exports.
- Integration with enterprise BI tools.

---

# 26. Simulation and Scenario Testing

## 26.1 Purpose

BPM should provide a simulation capability to validate business-process behaviour before and during implementation.

Simulation should not be hardcoded only for Deal Closing.

It should support different configured business processes and execution models.

## 26.2 Simulation inputs

A user should be able to select:

- Business-process definition.
- Process scenario.
- Initial business data.
- Investment context.
- One or multiple investments.
- Bulk execution structure.
- External provider responses.
- User actions.
- Exceptions and amendments.

## 26.3 Simulation outputs

The simulator should show:

- Process status.
- Component status.
- Activity status.
- Investment-specific outcomes.
- Blocked and ready activities.
- Work items.
- Clarifications.
- Exceptions.
- Provider interactions.
- Business-data changes.
- Document changes.
- Audit events.
- Dependency evaluation.

## 26.4 Initial scenarios

The first simulation set should include:

1. Provider technical timeout and recovery.
2. Provider business rejection.
3. Missing mandatory field.
4. Amendment after activity completion.
5. Standalone component linking.
6. Document replacement and versioning.
7. Multi-investment bulk processing with partial outcomes.
8. Investment-specific exception within a bulk process.
9. Process-level exception affecting multiple investments.
10. Cross-process dependency.
11. Investment association added or changed, where enabled.
12. Selective amendment affecting one investment in a bulk process.

## 26.5 Dynamic simulation

The longer-term goal is a dynamic simulator where users can change inputs and actions and see the BPM engine's resulting behaviour.

A simulation must distinguish between:

- Business-process status.
- Component and activity status.
- Investment-specific execution outcome.
- Work-item status.
- Exception status.
- Clarification status.

Simulation must not modify production business-process records.

---

# 27. Non-Functional Business Requirements

The product must meet the organisation's operational and control expectations.

Detailed measurable targets will be established through technical and operational requirements.

## 27.1 Performance

The platform must support:

- Efficient process initiation.
- Search across business processes and investments.
- Responsive Work Queue views.
- Timely status updates.
- Scalable bulk processing.
- Responsive operational dashboards.

## 27.2 Availability and resilience

The platform must support long-running processes and recover from service or integration interruptions without losing execution history.

## 27.3 Scalability

The platform must support increasing:

- Business-process types.
- Process volumes.
- Investments.
- Components.
- Activities.
- External provider interactions.
- Documents.
- Work items.
- Audit events.

## 27.4 Auditability

Business decisions, execution outcomes, data changes and operational actions must be traceable.

## 27.5 Security

Sensitive business data and documents must be protected through appropriate access controls, encryption and audit.

## 27.6 Maintainability and extensibility

New business processes should be introduced primarily through configuration and reusable capabilities, not by rebuilding the platform.

## 27.7 Operational support

The platform must support monitoring, exception handling, reconciliation, recovery and operational reporting.

---

# 28. End-to-End Business Scenarios

The following scenarios demonstrate how the proposed capabilities work together.

## Scenario 1 – Standard Deal Closing

### Business context

An upstream system initiates Deal Closing for Investment A.

### Execution

1. BPM receives the request.
2. BPM validates the initiation information.
3. BPM creates the Deal Closing process.
4. BPM associates Investment A with the process.
5. BPM evaluates component applicability.
6. Instrument Creation is created.
7. Bank Account Creation is created if applicable.
8. Dependencies are evaluated.
9. Eligible activities become Ready.
10. Activities execute according to their configuration.
11. External provider requests are submitted where required.
12. Responses are processed.
13. Components complete independently.
14. The parent process completes when its configured completion criteria are satisfied.

### Expected result

The user can open Investment A and view Deal Closing, its components, activities, fields, documents and history.

## Scenario 2 – Standalone component linked to Deal Closing

### Business context

Instrument Creation begins independently before Deal Closing is initiated.

### Execution

1. BPM receives a standalone Instrument Creation request.
2. BPM creates the component with its own identifier.
3. Activities execute.
4. Some activities complete.
5. Later, Deal Closing is initiated.
6. BPM identifies the eligible parent process.
7. Linking validation is performed.
8. The existing component is linked to Deal Closing.
9. The component ID, activity results and history are preserved.
10. The parent process recognises the existing component state.

### Expected result

No duplicate component is created, and completed work is not repeated unnecessarily.

## Scenario 3 – Bulk process with investment-specific outcomes

### Business context

A bulk NAV process handles 100 investments.

### Execution

1. BPM receives the bulk request.
2. BPM creates the configured bulk business-process structure.
3. The process is associated with all 100 investments.
4. Shared process-level data is recorded.
5. Investment-specific data is associated with each investment.
6. Activities execute according to the configured structure.
7. 95 investments complete successfully.
8. Three investments require additional information.
9. Two investments receive provider business rejections.
10. Clarifications and exceptions are recorded against the affected investments.
11. The remaining investments continue independently where dependencies permit.

### Expected result

The process remains traceable as one bulk process, while each investment has its own processing outcome.

Opening Investment A shows its outcome and history. Opening Investment B shows its own outcome and history.

## Scenario 4 – Bulk request creates separate process instances

### Business context

A request contains 100 investments requiring Deal Closing.

### Execution

1. BPM receives the bulk request.
2. The configured use case determines that each investment needs an independent Deal Closing process.
3. BPM creates 100 process instances.
4. Each process is associated with its respective investment.
5. Each process executes independently.
6. A bulk request grouping provides consolidated monitoring.

### Expected result

A failure in one Deal Closing process does not automatically affect the other 99.

## Scenario 5 – Investment-specific amendment in a bulk process

### Business context

A bulk process handles 100 investments. Information changes for Investment A only.

### Execution

1. An amendment is received.
2. BPM identifies the changed investment and fields.
3. The central field catalogue identifies relevant activities.
4. BPM assesses component and downstream impact.
5. A new business-data version is created.
6. Only affected activities for Investment A are revalidated or re-executed.
7. Other investments retain their existing valid results.
8. The amendment and its decisions are recorded.

### Expected result

The entire bulk process is not restarted unnecessarily.

## Scenario 6 – Shared process-level amendment

### Business context

A bulk process uses a common processing date. The date changes.

### Execution

1. An amendment changes the shared process-level field.
2. BPM identifies all activities using that field.
3. BPM identifies affected investment execution contexts.
4. Impact assessment determines which activities and outcomes require revalidation.
5. Only affected work is re-executed.

### Expected result

The impact is broader than a single-investment amendment, but BPM still avoids indiscriminate process restart.

## Scenario 7 – Provider technical timeout

### Business context

An external provider does not respond to a submitted request.

### Execution

1. BPM submits the request.
2. The interaction is marked Awaiting Response.
3. The response deadline is reached.
4. BPM identifies a timeout.
5. The configured technical retry policy is evaluated.
6. Before resubmission, BPM checks the original interaction's outcome where supported.
7. The request is retried according to policy.
8. If successful, BPM processes the response and resumes execution.
9. If retries are exhausted, the activity becomes Failed and support intervention is initiated.

### Expected result

The process does not create duplicate business transactions through blind retries.

## Scenario 8 – Provider business rejection

### Business context

An external provider rejects a request due to business information.

### Execution

1. BPM receives the provider response.
2. The response is classified as a business rejection.
3. An exception is created.
4. The relevant activity or component enters Exception.
5. A work item or clarification is created where necessary.
6. The information is reviewed or corrected.
7. An authorised action determines the next step.
8. BPM resumes execution when the required conditions are satisfied.

### Expected result

A business rejection is not treated as a technical retryable failure.

## Scenario 9 – Cross-process dependency

### Business context

NAV Processing requires Deal Closing to reach a specified outcome.

### Execution

1. Deal Closing and NAV Processing are associated with Investment A.
2. NAV Processing is initiated if its use case permits early initiation.
3. The configured dependency is evaluated.
4. NAV activities requiring Deal Closing remain Blocked.
5. Independent NAV activities may continue.
6. Deal Closing completes.
7. BPM reevaluates the dependency.
8. Eligible NAV activities become Ready.

### Expected result

The dependency is enforced because it is explicitly configured, not merely because both processes relate to the same investment.

## Scenario 10 – Investment-level consolidated view

### Business context

Investment A is associated with:

- Deal Closing.
- NAV Processing.
- VM Amendment.
- Investor Setup.

### Expected view

When a user opens Investment A, they can see:

- All four business processes.
- Each process's status.
- Relevant components and activities.
- Outstanding work items.
- Clarifications and exceptions.
- Amendments.
- Documents and business fields.
- Consolidated processing history.

The investment workspace does not introduce a new parent workflow or overall investment lifecycle status.

---

# 29. Agreed Design Decisions Register

The following decisions reflect the discussions completed so far.

## 29.1 Core business model

1. BPM is a reusable platform, not a Deal Closing-specific application.
2. Deal Closing is the initial configured business process.
3. A parent business process and its components are different conceptual levels.
4. Instrument Creation and Bank Account Creation are components of Deal Closing.
5. Components may be initiated independently and later linked to a parent.
6. Linking must preserve the existing component identity and history.
7. Components and business processes have independent lifecycle management.

## 29.2 Investment association

8. Investment is a business context, not automatically a parent process.
9. An investment may have many associated business processes.
10. A business process may be associated with many investments.
11. Investment association is optional at platform level, although most business processes are expected to be investment-associated.
12. Investment associations are supported at business-process and component levels.
13. Activities inherit investment context from their component by default.
14. Independent activity-level investment association is not required initially.
15. Investment association does not automatically create an execution dependency.
16. Investment-level visibility across all associated business processes is mandatory.
17. Investment-level reporting and consolidated history are required.
18. Overall investment lifecycle status is not required at this stage.
19. Investment-level progress calculation remains open.
20. Upstream systems and BPM configuration/rules are agreed sources of investment associations.
21. Manual association changes through the UI remain open.
22. Investment reference validation behaviour is configurable by business use case.
23. The authoritative investment-data ownership model remains open.
24. Most processes are expected to start for one or more investments.
25. A process may start before Investment Setup is complete when the configured use case permits it.

## 29.3 Bulk execution

26. Bulk execution structure varies by use case.
27. BPM must support separate process instances, one process for multiple investments, multiple components and combinations of these.
28. The use-case configuration determines the execution structure.
29. Investment-level outcomes must be visible regardless of the underlying bulk model.
30. One investment's issue should not unnecessarily block other investments.

## 29.4 Business data and documents

31. Process-level, investment-level and component-level data scopes are supported.
32. Activities reference central field definitions.
33. Field and document completeness are assessed separately.
34. Document association patterns are configurable by use case.
35. Document versions are preserved.
36. Unclassified document uploads are supported.

## 29.5 Execution and operational management

37. Business-process, component and activity lifecycles are distinct.
38. Provider business rejection is an Exception, not automatically Failed.
39. Technical failures use configured recovery and retry policies.
40. Clarifications are first-class records, not comments.
41. Exceptions are first-class records.
42. Work items are distinct from activities.
43. One activity may generate multiple work items.
44. Work items may cover one or multiple investments.
45. Comments support collaboration but do not replace formal operational records.
46. Amendments trigger selective impact assessment.
47. Cross-process dependencies are supported through explicit configuration.
48. Cancellation, termination and compensation are separate concepts.

## 29.6 Configuration and reporting

49. YAML is the primary and authoritative configuration format.
50. Published configuration is immutable and versioned.
51. Native BPM dashboards are required.
52. Investment-level search and consolidated navigation are required.
53. Simulation should support multiple business processes and bulk execution models.

---

# 30. Assumptions Requiring Business Validation

The following are working assumptions, not final business approvals.

1. Investment references can be matched to a canonical investment identity.
2. Upstream systems can provide stable business references and correlation information.
3. The actual business-process catalogue will be confirmed with business stakeholders.
4. Actual field catalogues will be validated against upstream data contracts, operational requirements and external provider requirements.
5. Actual document catalogues will be validated with operations and business stakeholders.
6. The exact business completion criteria for Deal Closing will be confirmed.
7. The mandatory and optional component rules will be confirmed.
8. Provider-specific response and rejection behaviour will be confirmed.
9. Business calendars and SLA definitions will be agreed.
10. Organisational roles and segregation-of-duties requirements will be confirmed.
11. The required reporting KPIs and their calculation rules will be validated.
12. The investment master-data ownership model will be confirmed.
13. The precise bulk-processing requirements will be established separately for each use case.

---

# 31. Open Design Decisions Register

These topics remain open and must not be treated as agreed requirements.

| ID | Open decision | Current position |
|---|---|---|
| OD-01 | Investment-level overall status | Not required for now. |
| OD-02 | Investment-level progress indicator | May be considered later; calculation not defined. |
| OD-03 | Authoritative investment data ownership | BPM versus external source versus limited local representation. |
| OD-04 | Manual investment association changes | UI capability and authorised roles not decided. |
| OD-05 | Investment association types | Primary, Included, Impacted or other types not decided. |
| OD-06 | Component association consistency | Detailed validation and exceptional cases to be defined. |
| OD-07 | Bulk execution tracking | Exact investment-level execution model varies by use case. |
| OD-08 | Investment Setup dependencies | Required information and readiness rules are use-case-specific. |
| OD-09 | Investment association changes after completion | Detailed authorisation and validation rules to be defined. |
| OD-10 | Parent completion with an uncompleted mandatory component | Recovery, waiver, alternative or termination rules to be defined. |
| OD-11 | Clarification calendars and escalation | Business calendars, pause/resume and escalation policy to be agreed. |
| OD-12 | Amendment rule changes for running processes | Controlled application and migration approach to be defined. |
| OD-13 | Compensation policy | Reversibility, unsupported cancellation and compensation failure handling to be defined. |
| OD-14 | Work-item claiming, locking and delegation | Detailed operational policies to be agreed. |
| OD-15 | Reopening completed records | Authorised reopening conditions to be defined. |
| OD-16 | Document retention and archive | Enterprise retention policy to be confirmed. |
| OD-17 | Investment-level progress calculation | Deferred. |
| OD-18 | Advanced cross-process dependency rules | Detailed conditions and outcomes to be defined. |

---

# 32. Recommended Implementation Roadmap

The platform should be delivered incrementally.

The MVP must establish the correct common product model. It should not introduce shortcuts that force a redesign when additional business processes or bulk use cases are added.

## 32.1 MVP – Common platform foundation

### Core business model

- Investment association.
- Business-process management.
- Component management.
- Component linking.
- Individual process execution.
- Initial support for multi-investment process associations.
- Process and component lifecycle.

### Workflow and execution

- Activity management.
- Sequential and parallel execution.
- Basic dependency management.
- Applicability evaluation.
- Basic retry and recovery.

### Business data

- Central field catalogue.
- Field validation.
- Field completeness.
- Process, investment and component data scopes.
- Basic field-to-activity traceability.

### Documents

- Document catalogue.
- Document upload and classification.
- Document versioning.
- Mandatory and optional document rules.
- Basic document completeness.

### Operational management

- Clarifications.
- Exceptions.
- Work items.
- Comments.
- Audit history.
- Basic notifications.

### Integration

- External provider request and response tracking.
- Correlation and duplicate protection.
- Basic timeout and retry handling.
- Basic reconciliation.

### User experience

- BPM operational dashboard.
- Investment workspace.
- Business-process workspace.
- Component workspace.
- Activity execution.
- Central Work Queue.
- Search and drill-down.

### Configuration

- YAML configuration.
- Schema validation.
- Versioning.
- Controlled publishing.

## 32.2 Scalable foundation

After the MVP, extend:

- Advanced bulk execution patterns.
- Investment-specific execution contexts.
- Advanced applicability and dependency rules.
- Cross-process dependencies.
- Selective amendment impact assessment.
- Advanced clarification and exception routing.
- SLA calendars and escalation.
- Advanced assignment and workload balancing.
- Advanced document classification.
- Advanced field lineage and impact analysis.
- Advanced reconciliation.
- Advanced investment-level reporting.
- Dynamic scenario simulation.
- Advanced configuration governance.

## 32.3 Future enhancements

Potential future capabilities include:

- Visual configuration authoring UI using the same YAML model.
- Advanced process analytics.
- Predictive operational insights.
- Advanced business-rule authoring.
- External participant collaboration.
- Advanced process migration controls.
- Configurable investment progress indicators.
- Expanded simulation and testing capabilities.

These should be prioritised based on business demand.

---

# 33. Key Product Principles

The following principles should guide all future BPM design decisions.

1. **Do not hardcode Deal Closing into the common platform.** Deal Closing is the first use case, not the platform boundary.
2. **Keep Investment separate from Business Process.** Investment provides business context and is not automatically a parent workflow.
3. **Support many-to-many investment associations.** One investment may have many processes, and one process may involve many investments.
4. **Make investment-level visibility mandatory.** Users must see all processes and relevant execution outcomes for an investment.
5. **Make execution granularity configurable.** Bulk processing may use separate process instances, multiple components or one multi-investment process.
6. **Preserve business identity.** Linking, amendment, recovery and association changes must not destroy existing history.
7. **Separate grouping from dependency.** A component or process relationship does not automatically mean execution must wait.
8. **Use selective execution and impact assessment.** Do not restart unaffected work unnecessarily.
9. **Maintain canonical business fields and document definitions.** Activities reference common definitions rather than creating duplicates.
10. **Distinguish business outcomes from technical failures.** Provider rejection is not automatically Failed.
11. **Make formal operational records first-class.** Clarifications, exceptions, work items, amendments and comments have different purposes.
12. **Maintain traceability across the full lifecycle.** Business data, documents, provider interactions, decisions and audit events must be connected.
13. **Keep common capabilities separate from use-case rules.** The platform provides reusable functionality; configuration determines business behaviour.
14. **Design for extension without overengineering the MVP.** Build the correct foundations, then introduce advanced capabilities as needed.
15. **Treat configuration as governed product behaviour.** YAML is authoritative, published definitions are versioned and changes are controlled.

---

# 34. Conclusion

The BPM platform is intended to become a common operational platform for managing multiple investment-related business processes.

Its design must accommodate the different execution models required by different business use cases, including individual processing, bulk processing, multiple components and investment-specific execution contexts.

Investment-level visibility is a fundamental platform requirement. Users must be able to open an investment and understand all business processes associated with it, what has happened, what remains outstanding and which actions require attention.

At the same time, each business process must retain its own identity, lifecycle and execution history. Investment association must provide context and traceability without creating an artificial parent workflow.

Deal Closing will be the initial configured business process. The capabilities established through that implementation must be reusable for other business processes without fundamental changes to the platform.

The Technical Solution Design will separately define how these business requirements are realised through the BPM architecture, data model, services, integration patterns, workflow execution, configuration management and operational infrastructure.