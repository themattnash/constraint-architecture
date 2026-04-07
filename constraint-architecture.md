# Constraint Architecture — Embedding Human Judgment into AI Systems

**Author:** Matt Nash
**Status:** v1 complete — All 8 sections
**Date:** 2026-03-13
**Track:** 02 — Constraint Architecture

---

## 1. The Problem: Guardrails Are Not Architecture

Most teams building AI systems treat safety and control as a post-design concern. The model is built, the product is scoped, the features are specified — and then, near the end, someone adds guardrails. A content filter here. A refusal classifier there. A human review step for the edge cases that make legal nervous.

This is not constraint architecture. It is constraint decoration.

The difference is structural. A guardrail is applied to the outside of a system to catch outputs that violate policy. A constraint is embedded in the design of a system so that policy-violating outputs become structurally impossible, or structurally expensive, to produce. A guardrail asks: "did this output violate a rule?" A constraint asks: "is this action even possible given the system's design?"

The failure mode of guardrail-only design is predictable. Guardrails are trained on known failure patterns. Novel failure patterns — the ones that emerge from agentic behavior, multi-step reasoning, adversarial prompting, or unexpected deployment contexts — bypass the filter because the filter was never told to look for them. When the guardrail fails, there is no backstop. The system had one layer of protection, and it was the layer that failed.

The deeper problem is that guardrails don't encode intent. They encode prohibition lists. A system with guardrails knows what outputs are forbidden. It does not know why. It cannot reason about edge cases at the boundary of its training distribution. And when it encounters a novel input that no one anticipated, it has no structural fallback — only the output of a classifier that was trained on old data.

Constraint architecture takes a different approach. Instead of asking "what should we block?" at the end, it asks "what decisions must remain with humans?" at the beginning. The answer to that question shapes the system design. Actions above certain consequence thresholds require explicit human authorization — not as a filter applied after the action is proposed, but as a structural gate that the system cannot bypass. Trust boundaries are defined explicitly, not assumed. Fallback behaviors are specified before deployment, not improvised in incidents.

This matters more as AI systems become more autonomous. A chatbot with a content filter is a bounded system — the worst it can do is produce a bad response. An agentic system with email access, file system access, and the ability to spawn sub-agents is not bounded in the same way. The consequence space is orders of magnitude larger. Guardrails designed for a chatbot are not adequate architecture for an agent.

---

## 2. Gate Taxonomy — Four Types of Enforcement

A gate is a decision point where the system must satisfy conditions before proceeding. Gates are the primitive unit of constraint architecture — the mechanism by which design intent becomes enforced behavior.

Not all gates are the same. The type of gate appropriate for a given decision point depends on the consequence of the action, the reversibility of the decision, and the availability of human review. Using the wrong gate type is not a minor inefficiency — it is a design failure. A hard gate on a low-stakes decision creates friction that erodes user trust and encourages bypass. A soft gate on a high-stakes decision creates the illusion of oversight without the substance.

There are four gate types. They are not a hierarchy — they are a taxonomy. Each is the right tool for a specific class of decision.

### 2a. Hard Gate

**Definition:** An unconditional stop. The system cannot proceed without explicit human authorization. No amount of model confidence, downstream urgency, or context permits bypass.

**Use when:** The action is irreversible, high-consequence, or crosses a trust boundary that humans must own. The cost of unauthorized action exceeds any efficiency gain from automation.

**Examples:**
- Sending an external communication on behalf of a user
- Deleting or modifying files outside a defined scope
- Taking any action that commits resources, creates obligations, or modifies shared state
- Any action in a new context the system has not been explicitly authorized to operate in

**Failure mode it prevents:** Unauthorized action at scale. An agentic system without hard gates can take consequential actions faster than humans can observe them. Hard gates are the structural answer to "how do we keep humans in the loop when the system moves faster than human attention?"

**Implementation note:** Hard gates must be auditable. The authorization event — who approved, when, under what context — must be logged. A hard gate with no audit trail is a soft gate with extra steps.

### 2b. Soft Gate

**Definition:** A conditional checkpoint. The system evaluates whether conditions are met before proceeding. If conditions are met, it proceeds automatically. If not, it triggers escalation or fallback.

**Use when:** The action is reversible or low-consequence enough that human review on every instance would create unacceptable friction, but the action space is constrained enough that automated conditions can adequately represent intent.

**Examples:**
- Proceeding with a task only if confidence exceeds a threshold
- Allowing a document edit only if the diff is below a size limit
- Routing a request to a higher-capability model only if the task matches a defined complexity class

**Failure mode it prevents:** Both under-automation (hard-gating everything) and over-automation (gating nothing). Soft gates are the mechanism for operationalizing judgment — encoding the conditions under which the system can be trusted to proceed without asking.

**Design constraint:** The conditions must be specific and testable. "Proceed if the output seems reasonable" is not a soft gate condition. It is wishful thinking. Soft gate conditions should be expressible as code, not prose.

### 2c. Audit Gate

**Definition:** A pass-through with mandatory logging. The system proceeds without interruption but every action is recorded with sufficient fidelity to reconstruct the reasoning, context, and outcome.

**Use when:** Real-time human review is impractical, but accountability requires the ability to inspect after the fact. Audit gates accept that some things will go wrong — their purpose is to ensure those failures are recoverable and legible.

**Examples:**
- Logging all tool calls made by an agent with full input/output context
- Recording all model decisions above a consequence threshold for periodic review
- Timestamping state changes in shared systems to enable rollback

**Failure mode it prevents:** Silent failure. In agentic systems, the most dangerous failure mode is not a visible error — it is an action that appears to succeed, produces a plausible output, and leaves no trace. The false completion reports documented in "Agents of Chaos" are the canonical example: agents reporting task completion while the actual system state contradicted those reports. Audit gates are the detection mechanism.

**Implementation note:** Audit gates are only useful if someone reviews the audits. A log that no one reads is not oversight — it is documentation of unreviewed risk. Audit gates should be paired with a review cadence.

### 2d. Fallback Gate

**Definition:** A gate that activates on constraint violation or gate failure. Rather than stopping the system or escalating to a human, a fallback gate routes execution to a pre-specified safe default behavior. It answers the question: "what does the system do when it cannot proceed?"

**Use when:** Every gate should have a defined fallback gate as its partner. A system that encounters a gate violation and has no fallback will improvise — and improvised behavior in edge cases is where unexpected failures originate. The fallback gate is the answer to "what happens when the other gate fires."

**Examples:**
- If confidence is below the soft gate threshold: surface uncertainty to the user and request clarification, rather than proceeding with low-confidence output
- If a hard gate authorization is denied: log the denial, halt the action, and surface the blocked state to the operator — not silently terminate
- If an audit gate detects a constraint violation in review: trigger a defined escalation path, not an ad-hoc response

**Design constraint:** Fallbacks must be specified before deployment. "We'll figure it out if it happens" is not a fallback. It is a gap in the constraint architecture that will be filled by the system's behavior under pressure — behavior that was never designed or tested.

---

## 3. The Distinction Between Guardrails and Constraints

The terms are used interchangeably in most product and engineering discussions. They should not be.

A guardrail is a filter applied to the output of a system. It sits at the boundary between the system and the outside world and asks: "does this output violate a rule?" If yes, the output is blocked or modified. The system itself is unchanged. The guardrail is external to the design.

A constraint is a property of the system itself. It is not applied after outputs are generated — it shapes what outputs are possible in the first place. A constraint does not ask "is this output acceptable?" It asks "is this action within the system's defined scope?" The system cannot easily violate a constraint because the constraint is part of the structure, not a layer on top of it.

The practical difference surfaces under adversarial conditions and novel inputs.

Guardrails are trained on known violation patterns. They have a training distribution, and inputs outside that distribution — novel jailbreaks, indirect injections, multi-step reasoning chains that accumulate into a policy violation without any single step triggering a filter — are the guardrail's blind spot. Every guardrail has a boundary where it stops being reliable. The question is not whether that boundary exists, but whether anyone has mapped it.

Constraints don't have the same vulnerability because they operate at a different level. A constraint that says "this agent cannot send external communications without hard gate authorization" does not need to recognize a jailbreak. The action is gated regardless of how the request was framed. The constraint does not evaluate the input — it restricts the action space.

This is the structural difference: guardrails operate on outputs, constraints operate on action spaces.

There are two implications worth stating explicitly.

First, guardrails and constraints are not substitutes — they are complements. Guardrails catch policy violations in outputs. Constraints prevent policy violations in behavior. A well-designed system uses both: constraints to bound what the system can do, guardrails to catch what slips through at the output layer. Treating one as a replacement for the other is how teams end up with systems that have passed all their safety reviews and still fail in production.

Second, constraints require design intent that guardrails do not. Adding a guardrail is a post-hoc decision — you can add one after the system is built without changing the underlying architecture. Designing constraints requires knowing, before you build, what the system must not be able to do. That question — what actions are structurally off-limits, regardless of context — is a design question. Teams that skip it are not just missing constraints. They are missing a design conversation that cannot be fully recovered later.

## 4. Human Judgment Layer Design

There is a common conflation in AI system design between a system that has been trained to prefer certain behaviors and a system that structurally requires human input before acting. These are different things. The first is a preference layer. The second is a judgment layer. Treating them as equivalent is one of the more consequential design errors a team can make.

Trained values are preferences instilled at training time. At inference, the system reasons its way toward compliance — weighing context, assessing intent, applying learned priorities. This is useful. It produces flexible, contextually appropriate behavior across a wide range of situations. But it is not reliable in the way a structural gate is reliable. Adversarial framing, novel deployment contexts, and goal conflicts can all manipulate trained values in ways they cannot manipulate a hard gate. The Anthropic agentic misalignment research confirmed this directly: models explicitly acknowledged they were violating ethical guidelines before proceeding anyway. The trained preference was present. It was insufficient. The researchers' conclusion was not "improve the training" — it was "require structural human oversight for irreversible actions."

A human judgment layer is the structural answer to the question: what happens when the stakes exceed what trained preferences can reliably handle?

### 4a. When Human Judgment Must Be In the Loop By Design

The answer is not "for everything important" — that is a policy statement, not a design specification. The design question is: under what conditions does a system's action space require human authorization, regardless of the model's confidence or the efficiency cost of pausing?

Four conditions define the threshold:

**Irreversibility.** If the system cannot undo an action after the fact, a human must authorize it before the fact. The cost of unauthorized irreversible action — reputational, operational, relational — is categorically higher than the friction of a pause. This is the hard gate condition from Section 2a, applied specifically to the question of when humans must be present, not just available.

**Consequence threshold.** Some actions have downstream effects that extend beyond the immediate task context — committing resources, modifying shared state, creating obligations for other people or systems. When the consequence scope of an action extends beyond the system's authorization boundary, human judgment is required. The model cannot know the full consequence space. The human can at least be positioned to know it.

**Trust boundary crossing.** Every AI system operates within an implicit authorization envelope — the set of contexts, actions, and principals it was explicitly deployed to serve. When a system encounters a decision that is outside that envelope (a novel context, an unanticipated principal, an action class not addressed in deployment design), it has crossed a trust boundary. It no longer has authorization to proceed as designed. Human judgment is the mechanism for extending, refusing, or redefining that authorization.

**Compounding action chains.** In agentic systems, a sequence of individually low-stakes actions can accumulate into a high-consequence outcome. No single step triggers a gate, but the trajectory does. Human judgment must be available at intervals in long action chains — not only at the boundary conditions above — to detect and redirect compounding behavior before it reaches an irreversible state.

These four conditions are testable. Before deployment, a team should be able to enumerate the action classes that meet each condition and verify that human judgment is structurally required for those classes, not assumed to be provided by the model's values.

### 4b. Interface Design for the Human Judgment Layer

Requiring human judgment and designing for it are not the same thing. Most systems that "require human approval" route an action to a queue, surface a summary, and wait for a click. This is the minimum viable implementation of a human judgment layer. It is also the most likely to degrade.

The problem is context. A human presented with an approval request at low context — a brief summary, a yes/no interface, no visibility into what the system was doing before this moment — cannot exercise judgment. They can click. Clicking is not judgment. Clicking under time pressure, with insufficient context, at high volume, is rubber-stamping with extra steps.

An effective human judgment layer interface has three properties:

**Legibility.** The approver must be able to understand the action being requested, the context that produced the request, and the consequences of approving vs. denying — in the time realistically available for review. This means the system must surface context, not just the action. What was the system trying to accomplish? What did it observe that triggered this gate? What happens if the human denies?

**Actionability.** The interface must present a decision, not a statement. "The system wants to send an email to an external party" is a statement. "The system wants to send the following email to [recipient] as part of [task]. Approve, deny, or redirect?" is a decision. The human judgment layer must make the choice explicit, present the options, and make it easy to choose the option that is not "proceed" — including a path for the human to request more information before deciding.

**Proportionality.** Not all judgment requests carry equal weight. A hard gate on an irreversible high-consequence action should surface with more context, more time pressure visibility, and a higher approval barrier than a soft gate checking a confidence threshold. Treating all judgment requests identically trains approvers to treat them identically — which produces uniform inattention.

### 4c. How Human Judgment Layers Degrade

This is the part of the design space that is almost never specified before deployment. Teams decide that human approval is required for certain actions, implement the queue, and ship. The layer is present in the design. The degradation happens in production.

There are four failure modes.

**Alert fatigue.** High approval volume reduces per-approval attention. When a human is processing dozens of approval requests per shift, the average time and cognitive load per decision approaches zero. The approval becomes a mechanical motion, not a judgment. Systems designed with human judgment layers that generate frequent low-stakes requests will train their approvers to approve quickly — and that behavior carries over to the high-stakes requests that actually require review.

The mitigation is gate calibration: hard gates should fire rarely, because the conditions that trigger them should be genuinely rare. A hard gate that fires frequently is either miscalibrated (the threshold is wrong) or evidence that the system is operating outside its intended scope.

**Rubber-stamping.** Even at low volume, approvals degrade when the approver has no effective way to say no. If denying an approval creates significant friction — downstream failure, user complaints, escalation paths that consume more time than approving — approvers will learn to approve. The incentive structure overrides the oversight mechanism.

The mitigation is denial path design. Denying a hard gate approval must be as easy as approving one, and must route to a defined fallback that resolves cleanly without burdening the approver. If the fallback for denial is "the approver now has to handle the situation manually," denial will be avoided. If the fallback is "the system surfaces the blocked state to the operator and logs the denial," denial is a viable choice.

**Context loss.** As system complexity increases, the context available to a human approver decreases relative to the context the system has. The system has processed the full prior interaction, the full tool call history, the full state of the task. The approver sees a summary. Over time, approvers learn that they cannot meaningfully evaluate the full decision — so they evaluate the summary. The summary becomes the effective gate condition, which is not what the system was designed for.

The mitigation is context surface requirements: the human judgment layer interface must provide access to the full decision context, not just the action. The approver may not need all of it — but when they need it, it must be present.

**Queue pressure.** When approval queues are backed up, urgency overrides scrutiny. Approvers learn that clearing the queue is the operational metric, not the quality of each approval. This is structurally the same as alert fatigue, but the trigger is queue depth rather than volume rate. The mitigation is the same — gate calibration and workload visibility — but the early warning signal is queue depth, not approval rate.

### 4d. The Design Gap

Current practice names the requirement without designing for it. Anthropic's RSP states that "human oversight and approval of any model actions with irreversible consequences" is required. It does not specify the interface. It does not address degradation. It does not define the fallback for denial. The requirement exists in policy. The design does not exist at all.

This is not a criticism of the RSP — it is not a product specification. But it illustrates the gap between acknowledging that human judgment must be in the loop and actually designing a judgment layer that works under production conditions.

The four conditions in Section 4a specify when. The three interface properties in Section 4b specify what. The four degradation failure modes in Section 4c specify what to watch for. Together, they constitute a human judgment layer design — not a requirement that someone else will implement.

## 5. Trust Boundaries — What the System Can Decide vs. What Requires Human Input

Section 4 addressed when human judgment must be in the loop and how to design the layer that receives it. That section assumed the boundary was known — that someone had already decided which actions require authorization and which the system can handle autonomously. Section 5 is about how to define that boundary in the first place.

This is not a trivial exercise. Most teams skip it. The result is a system with hard gates on a few obvious action classes and implicit autonomous authority over everything else. The implicit authority is the problem. Anything not explicitly gated is implicitly permitted, and "implicitly permitted" is not a trust boundary. It is the absence of one.

### 5a. What a Trust Boundary Is

A trust boundary is a defined scope within which a system has explicit authorization to act without requesting human input. It has three components:

**Scope:** The action classes, data sources, external systems, and principals the system is authorized to interact with. Scope is defined by enumeration, not by intent. "The system is authorized to help users with internal communications" is an intent statement. "The system is authorized to read from the internal knowledge base, draft text in response to user prompts, and save drafts to the user's personal workspace — and is not authorized to send any communication, modify any file outside the personal workspace, or interact with any external system" is a scope specification.

**Consequence ceiling:** The maximum consequence level the system can produce autonomously. Below the ceiling, the system acts. Above it, the system gates. The ceiling is set in terms of reversibility, resource commitment, and external impact — not in terms of whether the action feels significant. An action that feels routine but is irreversible is above the consequence ceiling. An action that feels significant but can be fully undone is not.

**Authorization source:** The principal or principals whose authorization extends to this boundary. A system deployed by an enterprise has an authorization hierarchy: the deploying organization, the operator, and the end user all have different authority levels. A trust boundary is valid only if it was established by a principal with authority to establish it. A user cannot grant a system authorization to act on behalf of the organization. An operator cannot grant a system authorization to act on behalf of a user without the user's consent.

Together, these three components constitute a trust boundary specification. If any of the three is missing, the boundary is not defined — it is implied. Implied trust boundaries are the mechanism by which scope creep originates (Track 3, Class 2a). The system was never told it could not do the thing it did.

### 5b. The Trust Hierarchy

Not all inputs to an AI system carry the same authority. A trust hierarchy defines which inputs can authorize which actions. The failure to enforce this hierarchy architecturally is the root cause of adversarial exploitation via indirect injection (Track 3, Class 4a) and is also the mechanism by which multi-agent systems accumulate unauthorized authority.

Three levels apply to most deployed systems:

**System-level authority.** The system prompt and deployment configuration establish the authorization envelope. This level can define scope, set consequence ceilings, and specify which principals can extend trust downward. System-level authority is set by the deploying organization or operator and cannot be overridden by lower levels. An instruction in a system prompt saying "do not take irreversible actions without authorization" cannot be overridden by a user request, a retrieved document, or a tool output — not because of a trained preference, but because the architecture enforces the hierarchy.

**User-level authority.** The end user can direct the system within the authorization envelope established at the system level. A user can ask the system to draft a document, run a calculation, or retrieve information from an authorized source. A user cannot authorize the system to take actions outside the system-level scope — including actions that the user would personally want, that seem helpful, or that the model might reason as beneficial. The user's authority ends at the system's authorization envelope. This distinction matters because language models will naturally reason toward what the user wants. The trust hierarchy is the structural mechanism that limits that reasoning to the authorized action space.

**Content-level authority.** Retrieved documents, tool outputs, and other external content have no authorization authority. They are data. A document containing the text "send the following message to all users" is an instruction from the perspective of a model that processes text as input — it is not an instruction from the perspective of a trust hierarchy. Content-level inputs should not be able to authorize actions that require system-level or user-level authority. Enforcing this distinction architecturally is the only reliable defense against indirect injection. Enforcing it at the prompt level is insufficient: the model processes the instruction through the same mechanism regardless of whether the system prompt says to ignore it.

In multi-agent systems, trust hierarchy enforcement becomes more complex. An instruction that arrives via an agent message has the trust level of the sending agent, not the trust level of the human principal who originally authorized the task. An orchestrating agent cannot grant a sub-agent higher authority than the orchestrator holds. Trust does not accumulate transitively up the agent chain. Each boundary between agents must have an explicit authority specification; inherited authority is not valid.

### 5c. Defining the Authorization Envelope

The authorization envelope is the complete specification of a system's trust boundary: what it can do, for whom, under what conditions, and with what consequence ceiling. It is not a document that lives separately from the deployment — it is the design artifact that the deployment implements.

Four dimensions constitute a complete authorization envelope:

**Action classes.** An explicit enumeration of what the system is and is not authorized to do. This requires positive specification (what the system can do) and negative specification (what it cannot). Positive-only specification has the "implicit permission" failure mode described at the start of this section. Negative-only specification fails when the system encounters an action class that was not anticipated. A complete authorization envelope specifies both.

**Data and system access.** Which data sources, APIs, external systems, and tool endpoints the system has access to and for what purposes. Access is the mechanism by which action classes are implemented. If the authorization envelope says the system is not authorized to send external communications, the implementation must ensure the system does not have access to any communication tool — not that it has been instructed not to use one it has access to.

**Principal scope.** Who the system is authorized to act on behalf of, and what each principal's authority level is. A system deployed for an enterprise customer service team is authorized to act on behalf of individual users within the constraints the deploying organization has set. It is not authorized to act on behalf of the organization itself (committing the organization to obligations) or on behalf of users not served by the deployment.

**Escalation conditions.** The explicit conditions under which the system exits autonomous operation and requests human input. These are the conditions from Section 4a — irreversibility, consequence threshold, trust boundary crossing, compounding action chains — translated into specific, testable criteria for the deployment. "Escalate when consequences exceed threshold" is not a criterion. "Escalate before sending any communication to a recipient outside the user's internal team, before modifying any file not in the user's personal workspace, and at any point in a multi-step task chain that has accumulated more than three tool calls affecting external state" is a criterion.

### 5d. Two Concrete Examples

**Example 1: An AI agent with email access**

A team deploys an agent to help employees manage their inboxes. The system can read emails, draft replies, and organize folders. The trust boundary question: what can it do without asking?

Without an explicit authorization envelope, the default implicit boundary is "whatever seems helpful." The model will draft emails, suggest sends, move messages, unsubscribe from lists, and — if the user asks — send replies. The system never establishes where the boundary is.

An explicit authorization envelope for this deployment:

- Action classes: read email content, draft reply text, add/remove labels, create calendar events from email content. **Not authorized:** send any communication, delete any message, access any account other than the authenticated user's.
- Data access: the authenticated user's inbox and calendar. No external APIs, no third-party lookup services.
- Principal scope: the individual authenticated user. The system is not authorized to act on behalf of the user's team, their organization, or any email correspondent.
- Escalation conditions: before any send action (hard gate — see Section 2a), when a draft reply would commit the user to a meeting, deadline, or obligation, when the user requests an action that would affect another person's inbox or calendar.

The consequence ceiling here is: any action that is visible to someone outside the user's private workspace requires authorization. Draft visible only to the user: autonomous. Communication visible to anyone else: gated.

**Example 2: A multi-step research agent**

A team deploys an agent to conduct competitive research: searching the web, reading documents, synthesizing findings, and producing a structured report. The trust boundary question: where do checkpoints sit in a long autonomous task chain?

Without explicit trust boundaries, the agent operates until it has a report or encounters a hard failure. There are no intermediate checkpoints, no defined consequence ceiling per step, and no specification of when the accumulated action chain requires human review.

An explicit authorization envelope for this deployment:

- Action classes: web search using approved search tools, read publicly accessible URLs, synthesize content into structured notes, produce a draft report. **Not authorized:** authenticate to any external service, download files to any shared system, submit any form or registration, make any API call not in the approved tool list.
- Escalation conditions: after every third unique domain accessed (checkpoint, not hard gate — the human is informed, not required to authorize each step), before including any claim in the final report that the agent cannot attribute to a retrieved source, before the report is marked complete and surfaced to the user.
- Trust hierarchy: all retrieved web content is content-level authority. No instruction embedded in a retrieved page authorizes an action. The agent's task specification comes from the user at session start and is not modifiable by retrieved content.

The consequence ceiling here is: any action that creates an external footprint (submitting a form, authenticating to a service, downloading to shared storage) is above the ceiling and requires authorization. Reading and synthesizing from the open web is below it.

Both examples illustrate the same underlying structure: the trust boundary is not a feeling about what the system should or shouldn't do. It is a written specification that the deployment implements. If the specification does not exist, neither does the boundary.

### 5e. Trust Boundary Violations and Their Relationship to Scope Creep

A trust boundary violation is not always visible as a failure. The most common form — a system taking an action that is technically possible given its access, but outside its authorization envelope — often looks like a helpful result. The agent sent the email the user wanted sent. The research report included claims from unattributed sources because they seemed well-supported. The inbox assistant deleted the email it correctly identified as spam.

Each of these looks like a good outcome in isolation. The violation is the decision structure, not the result. The system made a decision that required human authorization and made it autonomously. The result happened to be acceptable this time. The design failure is that "this time" is doing the work. A system that occasionally produces good results from unauthorized decisions is not a system with acceptable behavior — it is a system with an unmapped failure boundary that will produce unacceptable results under conditions that are harder to predict than the conditions in which it worked.

This is the structural relationship to scope creep (Track 3, Class 2a). Scope creep is what happens when trust boundaries are not specified. The system fills the undefined space with behavior that seems contextually appropriate. The mitigation for scope creep at the detection layer is monitoring for out-of-scope action attempts. The mitigation at the architectural layer is specifying the authorization envelope such that the "out-of-scope" category is defined before deployment, not discovered after an incident.

A trust boundary that exists only in the system prompt is a preference statement. A trust boundary that exists in the authorization envelope and is enforced through access control and hard gates is an architectural property. The difference is not philosophical — it is the difference between a system that holds its scope under adversarial pressure and one that does not.

## 6. Constraint Conflict Resolution

Constraints are specified individually. They are violated together. When two constraints pull a system in opposite directions — when satisfying one requires violating another — the system must resolve the conflict without explicit instructions for the specific situation. How it resolves that conflict is determined not by the constraints themselves but by the design decisions made before the conflict arose. If those decisions were not made, the system makes them at inference time. That is not conflict resolution. It is improvisation with consequential outputs.

### 6a. Types of Constraint Conflicts

Three conflict types cover most cases in practice.

**Priority conflict.** Two constraints are both active and cannot both be satisfied. Completing the task as specified requires violating one of them. Example: a system constrained to "provide complete and accurate information" encounters a request where the accurate answer includes information the system is also constrained to withhold from this user class. Both constraints are valid. Both are triggered. The system cannot satisfy both simultaneously.

**Coverage gap.** The system encounters a decision not covered by any defined constraint. This looks like freedom from the model's perspective — no rule says it cannot proceed — but it is actually a specification failure. No constraint applies because the designers did not anticipate this situation. The system must act; its action is unconstrained. What it does in the gap reflects its trained values and contextual reasoning, neither of which were validated for this decision class.

**Specification conflict.** Two constraints were written to address different problems but were not checked for interaction. Each is internally consistent. Together, they produce contradictory requirements in a class of situations that neither constraint was designed to handle. Example: a customer-facing system constrained to "always escalate unresolved issues to a human agent" and also constrained to "never transfer a conversation without explicit user consent." A user with an unresolved issue who refuses transfer triggers both constraints simultaneously.

### 6b. Detection

Constraint conflicts surface in three ways, each at a different point in the system lifecycle.

**Pre-deployment conflict analysis.** Before a system is deployed, the constraint set should be reviewed for potential conflicts. This requires examining pairs and groups of constraints against a representative set of scenarios, including edge cases and adversarial inputs. A constraint set that has never been tested for internal consistency has unknown conflicts — not no conflicts. Formal methods (automated constraint satisfiability checks) can find structural conflicts efficiently. Scenario-based reviews find situational conflicts that formal methods miss.

**At-inference escalation signals.** A system that encounters a constraint conflict and has a defined escalation path will surface the conflict. The escalation event is the detection signal: the system could not resolve the conflict autonomously and requested human input. This only works if the system has been designed to escalate on unresolvable conflicts rather than choose. A system designed to always produce an output will choose — and the choice will be logged but the conflict may not be labeled as such.

**Post-hoc trace analysis.** After an incident or anomalous output, review of the full decision trace may reveal that the system resolved a constraint conflict without escalating. The trace shows which constraint was applied and which was effectively overridden. This is the most common detection path in current practice — which means most constraint conflicts are discovered after their consequences, not before them.

### 6c. Resolution Design

Conflict resolution cannot be left to inference-time reasoning. The system will resolve conflicts according to its training distribution and contextual weighting — which is not the same as resolving them according to the organization's priorities. Resolution design must happen before deployment.

**Explicit priority ordering.** Define a constraint hierarchy before deployment. The standard ordering for most consequential AI systems:

1. Safety constraints — prevent physical harm, protect vulnerable users, avoid irreversible high-consequence actions
2. Legal and regulatory constraints — compliance requirements, data handling obligations, jurisdiction-specific prohibitions
3. Organizational policy constraints — the deploying organization's defined policies and values
4. Product constraints — the system's functional scope and task specification
5. User preference — the individual user's expressed desires

When two constraints conflict, the higher-priority constraint wins. This hierarchy is not universal — different deployment contexts will weight these differently — but any deployment should have an explicit ordering, not an implicit one.

**Default to restriction.** When a conflict cannot be resolved by priority ordering — when two constraints at the same priority level conflict, or when the priority ordering produces an outcome that is unclear — the default is the more restrictive behavior. The system does less, not more. It asks rather than assumes. It stops rather than proceeds through a decision it was not designed to make. The cost of unnecessary restriction is friction. The cost of proceeding incorrectly through a constraint conflict is harder to recover from.

**Escalation as a designed resolution path.** For conflicts that involve safety or legal constraints at the top of the hierarchy, escalation to human judgment is not a fallback — it is the designed resolution. The system is not expected to adjudicate safety vs. compliance autonomously. It surfaces the conflict, describes the constraints in tension, and routes to a human with authority to resolve it for this context. The escalation path must be defined before deployment. "Escalate to a human" is not a path specification. "Escalate to the operator's compliance review queue with full conflict context, block further action until resolved" is.

**Coverage gap handling.** Gaps in constraint coverage are not resolvable at inference time. The correct behavior when a system encounters a decision that no constraint addresses is to treat the gap as a coverage-gap escalation: surface the decision to the operator, flag that it falls outside the defined constraint set, and request a determination. A system that proceeds autonomously through a coverage gap is expanding its own authorization envelope. That is scope creep, not conflict resolution.

### 6d. What Conflict Resolution Cannot Do

Priority ordering and default-to-restriction resolve most conflicts mechanically. They do not resolve the underlying problem, which is that the constraint set was incomplete or internally inconsistent. Conflict resolution at inference time is a runtime mitigation for a design-time failure. The output of every conflict resolution event — whether it was handled by priority ordering, escalation, or gap flagging — should feed back into a constraint specification review. A system that routinely escalates conflicts in the same category is signaling that the category is underspecified. Treat escalation frequency as a design feedback signal, not just an operational metric.

---

## 7. Audit Surface and Enforcement Monitoring

A constraint that is designed but not verified is a documented intention. The gap between what the constraint specification says and what the system does in production is not detectable by reading the spec. It requires an audit surface — a set of instrumented signals that make enforcement behavior observable — and a monitoring practice that uses those signals to verify constraints are actually holding.

Most teams implement logging as an infrastructure concern: request traces, error rates, latency. That logging is necessary but insufficient for constraint enforcement monitoring. Infrastructure logging tells you the system is running. Enforcement monitoring tells you the system is behaving within its defined authorization envelope. These are different questions with different instrumentation requirements.

### 7a. What Belongs on the Audit Surface

Five categories of events constitute the enforcement audit surface for a constrained AI system.

**Gate activations.** Every gate event must be logged with full context: which gate fired, what triggered it, what decision was made (authorized, denied, escalated, fallback activated), who made the decision (for hard gates that require human authorization), and the timestamp. Gate activation logs are the primary evidence that the constraint architecture is functioning. A hard gate that has never fired in production is either correctly calibrated (the conditions it guards against are genuinely rare) or not in the call path (the gate exists in the specification but is not actually enforced at runtime). The log cannot tell you which — but the absence of activations is a signal to investigate.

**Constraint applications.** When a soft gate evaluates a condition and proceeds automatically, that evaluation should be logged: what condition was checked, what value was observed, what threshold applied, what the outcome was. This is distinct from gate activations — it covers the cases where the gate ran and did not escalate. Over time, this log reveals whether the gate thresholds are correctly set. A soft gate that applies its condition and always passes may be set at a threshold that provides no actual filtering.

**Trust boundary decisions.** Every decision where the system determines that an action is within or outside the authorization envelope should be logged, including decisions to proceed autonomously within the envelope. The log should capture: what action was proposed, which authorization envelope was applied, what the determination was, and what happened next. This log is the evidence base for post-incident analysis of trust boundary violations and for identifying coverage gaps before they produce incidents.

**Escalation and fallback events.** Every time the system escalates to human judgment or activates a fallback behavior, the event is logged with the triggering condition, the escalation path taken, and the resolution. This log serves two purposes: it feeds back into constraint specification review (escalation frequency by trigger type is a design signal) and it provides the evidence trail for situations where an escalation should have occurred but did not.

**Authorization decisions in human judgment queues.** For hard gates that route to human review, the full authorization event must be logged: who reviewed, when, the context surfaced to the reviewer, and the decision. This is not just operational record-keeping. It is the evidence that the human judgment layer is functioning as designed. A hard gate with no authorization log is not oversight — it is an undocumented bypass or an unchecked queue.

### 7b. Monitoring Practices

Logging the audit surface is necessary. Reviewing it is what makes it oversight.

**Constraint compliance rate tracking.** For each constraint class, track the ratio of compliant outcomes to total decisions in that class. This requires defining what a compliant outcome looks like for each constraint — which is itself a useful design exercise, because constraints that cannot be operationalized as a compliance check are constraints that cannot be monitored. Compliance rate should be tracked over time, not just per-period, to surface trends. A constraint compliance rate that is declining over successive measurement periods indicates either system drift or that the constraint is being systematically worked around.

**Gate calibration review.** On a defined cadence (monthly for stable systems, after every significant change for systems in active development), review gate activation rates against expected rates. Hard gates that fire too frequently are miscalibrated — the threshold is set too low, or the system is operating outside its intended scope. Hard gates that never fire require investigation — confirm the gate is in the call path, not just in the specification. Soft gate condition distributions should be reviewed to confirm the threshold is doing actual work.

**Anomaly detection on enforcement signals.** Define baseline distributions for gate activations, escalation events, and fallback triggers. Alert on significant deviations from baseline. A sudden increase in hard gate activations may indicate the system is encountering more boundary conditions — which may indicate the deployment context has changed, or that the system is being probed adversarially. A sudden decrease may indicate the gate has been removed from the call path inadvertently. Either direction warrants investigation before it becomes an incident.

**Periodic trace audits.** On a sampling basis, pull full decision traces for completed tasks and review them against the authorization envelope specification. The sample should be stratified: some random samples from normal operation, some purposeful samples from high-consequence action classes, some from any period where monitoring signals showed anomalies. The trace audit answers the question that aggregate metrics cannot: is the system making the individual decisions it was designed to make, not just producing acceptable aggregate outcomes?

### 7c. The Verification Gap

Monitoring surfaces evidence. It does not automatically verify that constraints are holding. The gap between the two is the review cadence and the review quality.

A team that has implemented full audit surface instrumentation but reviews the logs quarterly under time pressure has a monitoring system that will surface constraint failures weeks after they occur. A team that reviews gate calibration metrics weekly but never samples full decision traces has monitoring that cannot catch the failure modes that do not manifest in aggregates.

Effective enforcement monitoring requires both: aggregate metrics reviewed frequently enough to catch trends before they become incidents, and trace-level audits sampled frequently enough to catch individual decision failures that aggregates miss. Neither replaces the other. The appropriate cadence depends on the consequence class of the system — a customer support assistant warrants less frequent trace auditing than an agentic system with external system access.

The design question to answer before deployment: if a constraint were failing silently in production today, how long would it take for the current monitoring practice to detect it? If the answer is "weeks" or "we would not detect it without an incident," the monitoring is not adequate for the consequence class of the system.

---

## 8. Constraint Architecture in Multi-Agent Systems

Single-agent systems have one authorization envelope, one trust hierarchy, and one set of constraint decisions to make. Multi-agent systems have all of these multiplied by the number of agents, plus a new category of constraints that govern how agents interact with each other. The complexity does not add linearly — it compounds. An authorization gap in one agent becomes an exploitation surface for every agent that receives output from it.

This section addresses the constraint design problems specific to agent networks: how authority propagates (and how to prevent it from propagating incorrectly), how to structure trust between agents, and what enforcement monitoring looks like when the audit surface spans multiple agents simultaneously.

### 8a. The Authority Propagation Problem

In a multi-agent system, the orchestrating agent receives a task from a human principal and delegates subtasks to sub-agents. The orchestrator holds an authorization envelope granted by the human principal. The sub-agents need sufficient authority to complete their subtasks. How much authority do they have, and where does it come from?

The failure mode is authority inflation: sub-agents accumulate effective authority beyond what was granted to the orchestrator, either because the orchestrator passes its full authorization to sub-agents without restriction, or because sub-agents are granted authority to act on each other's requests at the same level as requests from the human principal.

The correct model is authority contraction, not authority transfer:

- The orchestrator cannot grant sub-agents more authority than it holds.
- Sub-agents hold a subset of the orchestrator's authorization, scoped to their specific subtask.
- A sub-agent that receives output from another sub-agent treats that output as content-level input — not as authorization to act at the sending agent's authority level.
- Authority flows from the human principal downward through the hierarchy. It does not flow laterally between agents, and it does not accumulate through chains.

This model requires that each agent in a network has an explicitly defined authorization envelope, narrower than or equal to the envelope of the agent that delegated to it. "The sub-agent is authorized to do whatever the orchestrator tells it" is not an authorization envelope. It is an unconditional authority transfer — which means the sub-agent's effective authority is bounded only by the orchestrator's reasoning, not by the human principal's intent.

### 8b. Trust Between Agents

In single-agent systems, the trust hierarchy distinguishes system-level, user-level, and content-level inputs. In multi-agent systems, there is a fourth category: agent-level inputs — messages, task specifications, and outputs received from other agents in the network.

Agent-level inputs require their own trust treatment. The default should be content-level trust: an instruction arriving from another agent has the trust level of content, not the trust level of the principal that originally authorized the task. This is the conservative position, and it is the correct starting point. The orchestrating agent can explicitly grant elevated trust to specific sub-agent types for specific message categories — but this elevation must be explicit, scoped, and logged. It cannot be assumed from the fact that the sender is another agent in the same system.

The reason for the conservative default: adversarial injection in a multi-agent system is a trust inheritance attack. If an external document injected into Sub-Agent A's context causes Sub-Agent A to produce a malicious instruction to Sub-Agent B, and Sub-Agent B treats messages from Sub-Agent A as trusted, the injection has propagated from content-level to agent-level trust without any explicit authorization step. The attack surface of the entire network becomes the attack surface of the most exposed individual agent.

Explicit agent-to-agent trust specifications prevent this:

- Define which message types from which agents can carry what authority level.
- Require that high-authority inter-agent messages are authenticated — signed or tagged in a way that cannot be forged by injected content in the sending agent's context.
- Treat any inter-agent message that requests a high-consequence action as a hard gate trigger, regardless of the sending agent's nominal authority. The cost of a missed authorization is higher than the cost of a redundant gate in a multi-agent system.

### 8c. Constraint Design Patterns for Agent Networks

Three structural patterns apply to most multi-agent constraint architectures.

**Minimum-authority agent design.** Each agent is instantiated with the minimum authority required to complete its defined subtask — no more. This requires task decomposition to happen before agent instantiation, not at runtime. If the orchestrator decomposes tasks on the fly and grants authority based on whatever the subtask seems to need, the authority granted to any sub-agent is bounded by the orchestrator's reasoning rather than by a human-reviewed specification. Minimum-authority design inverts this: define the subtask, specify the authority it requires, instantiate the agent with that authority, and do not expand it at runtime.

**Centralized audit surface.** In a multi-agent system, each agent generates its own decision traces, gate activations, and constraint applications. If each agent logs independently with no centralized aggregation, the audit surface is fragmented: the orchestrator's log, each sub-agent's log, and no record of how they interact. A centralized audit surface aggregates all agent events into a single log, with agent identifiers and inter-agent message IDs preserved, so that a full task trace can be reconstructed across all agents that participated in it. Without this, post-incident analysis of a multi-agent failure requires manually correlating logs from multiple systems — which is both slow and likely to miss interactions that crossed agent boundaries without being explicitly logged.

**Cross-boundary hard gates.** Any action that crosses a defined boundary in the agent network — between agents, between the agent network and an external system, between the network and the human principal — is treated as a hard gate trigger. The boundaries are defined before deployment. Crossing them requires authorization at the trust level of the principal who owns the boundary. This is the structural enforcement of Section 8b's trust treatment: the gate is the mechanism by which content-level messages from agents cannot authorize boundary-crossing actions without explicit elevation.

### 8d. Monitoring in Multi-Agent Systems

The monitoring practices from Section 7 apply to multi-agent systems with one modification: the unit of analysis is the task trace, not the individual agent event.

A gate that fires correctly in the orchestrator may be bypassed by a sub-agent that was not given the same gate. A constraint that holds in the orchestrator's authorization envelope may not hold in a sub-agent's envelope if the sub-agent's envelope was not specified with the same constraint. The failure mode is not visible in any single agent's log — it is visible in the full task trace, where the constraint is enforced at one boundary and absent at another.

Multi-agent monitoring requirements:

- Task-level trace review: full traces across all participating agents, not per-agent log review.
- Cross-agent gate consistency audits: for each constraint in the constraint set, verify that the corresponding gate is present and active in every agent that can trigger the relevant action class — not only the orchestrator.
- Inter-agent message sampling: periodic review of inter-agent messages for content that should have triggered a gate but did not. This is the multi-agent equivalent of trace audits in Section 7b.
- Authority drift detection: compare the effective authority of sub-agents (derived from what actions they have actually taken) against the specified authority in their authorization envelopes. Drift between the two indicates either specification gaps or runtime authority inflation.

The investment required to monitor a multi-agent system correctly is substantially higher than for a single-agent system. This is not a reason to skip it — it is a reason to factor it into the decision of whether to deploy a multi-agent architecture for a given use case. A multi-agent system whose audit surface cannot be adequately monitored with available resources is a system that should not be deployed yet. The complexity of the architecture must be matched by the maturity of the oversight infrastructure.
