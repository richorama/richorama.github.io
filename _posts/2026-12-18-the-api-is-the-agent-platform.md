---
layout: post
title: "Data Helps Agents Know. APIs Let Them Act."
date: 2026-12-18 09:00:00
summary: Data gives agents knowledge, but APIs give them the ability to act. A well-designed agentic platform needs task-level tools, observable and governable API boundaries, token economics, layered gateways, and several ways to stop an agent before autonomy becomes an incident.
image: /images/api-is-the-agent-platform-hero.png
---

![An AI agent sending an API request that branches into business actions](/images/api-is-the-agent-platform-hero.png)

Most conversations about enterprise AI start with data.

Your proprietary data is the differentiator. Get it clean, governed and
accessible. Ground the model in the right context, and useful answers will
follow.

That is true, but it is mostly about helping an agent *know* things.

If we want agents to have real "agency" — an increasingly overloaded word —
they also need to *do* things. They need to create an order, change a booking,
approve a refund, schedule work or start a business process. Data alone cannot
provide those capabilities.

APIs sit one abstraction level higher. They turn data, business rules and system
behaviour into capabilities that an agent can use.

This changes the role of software products. In many use cases, the SaaS user
interface becomes less central. The user talks to an agent, while the CRM, ERP,
ticketing or finance product increasingly acts as a system of record behind it.
The quality of its API may matter more to the experience than the quality of its
screens.

This does not make data less important. It means data is the foundation, while
APIs are the action layer.

Consider a customer asking an agent to refund their most recent order. Data lets
the agent identify the customer, find the order and understand the refund policy.
APIs let it check eligibility, calculate the impact, request approval, issue the
refund and record what happened. That journey will be the running example for
the rest of this post.

Agents also make API design more important because they replace a predictable
caller with a probabilistic one. A traditional application follows code paths
written and tested by a developer. An agent chooses a path at runtime, possibly
combining tools in an order nobody explicitly programmed.

The API boundary is where that uncertainty becomes observable, governable and,
when necessary, stoppable.

## Data gives context; APIs provide capability

In an agentic platform, an API is not just a transport for data. It is a contract
covering:

- identity and authorisation;
- validation and business rules;
- rate, quota and cost controls;
- idempotency and retry behaviour;
- telemetry and audit history;
- versioning and ownership; and
- the limits of what an agent is allowed to do.

The model may decide *what it wants to achieve*. The platform still decides
whether that action is valid, affordable and permitted.

This is why important business rules should not live only in a system prompt or
tool description. Prompts are useful guidance. APIs are enforceable boundaries.

## REST operations and agent tools are different abstractions

A common way to create an MCP server is to expose existing REST operations as
tools. This can be a useful starting point, and
[Azure API Management can expose REST APIs as MCP servers](https://learn.microsoft.com/en-us/azure/api-management/export-rest-mcp-server).

However, there is a mismatch between the abstractions.

The refund example illustrates the mismatch. REST APIs are normally organised
around resources and HTTP methods:

```text
GET    /customers/{id}
GET    /customers/{id}/orders
POST   /refunds
PATCH  /orders/{id}
```

An agent is usually trying to complete a task:

```text
get_customer_order_context
propose_refund
approve_and_issue_refund
```

Mapping every REST operation to a tool can produce a large, low-level toolbox.
The model has to discover the correct sequence, carry identifiers between calls,
interpret intermediate states and avoid dangerous combinations. Every tool
definition included in the model context also consumes tokens before any useful
work begins.

At the other extreme, one tool called `solve_customer_problem` is too opaque. It
is difficult to authorise, observe, test or reuse.

The useful level is normally a business capability: high enough to express an
intent, but narrow enough to have a clear contract and bounded side effects.

The original REST APIs can remain the system APIs. A task-oriented tool layer can
compose them for agents. This is not duplication if the two surfaces have
different consumers and responsibilities.

Tool names and descriptions also deserve the same care as public API
documentation. The MCP specification allows tools to publish input and output
schemas and annotations, but
[annotations are hints rather than a security boundary](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
The server must still enforce every permission and invariant.

## Describing the journey between operations

OpenAPI is good at describing individual HTTP operations. It does not, on its
own, explain the refund journey: find the order, check the policy, calculate the
amount, obtain approval, issue the payment and notify the customer.

The OpenAPI Initiative's
[Arazzo specification](https://spec.openapis.org/arazzo/latest.html) addresses
this gap. An Arazzo document can describe workflows across one or more APIs,
including inputs, ordered steps, dependencies, success criteria and outputs.

That has several useful applications:

- documenting the business journey above individual endpoints;
- generating workflow-level tools rather than operation-level tools;
- creating contract and integration tests;
- giving an agent a machine-readable map of a process; and
- identifying where approval, compensation or timeout handling is required.

Arazzo is a description, not an execution engine. Something still has to run the
workflow.

For deterministic integration,
[Azure Logic Apps can expose Standard workflows as remote MCP tools](https://learn.microsoft.com/en-us/azure/logic-apps/create-model-context-protocol-server-standard).
This is useful when a tool needs connectors, retries, branching, approvals or a
visible business process. The feature is currently in preview, so its status and
regional availability should be checked before committing to it.

For code-first, long-running work, Durable Functions and the durable extension
for Microsoft Agent Framework can retain state, survive restarts and
[wait for human approval without keeping the orchestration actively running](https://learn.microsoft.com/en-us/agent-framework/hosting/durable-extension).
The extension currently uses prerelease packages, so I would treat it as an
emerging option rather than invisible infrastructure.

[Agent skills](https://learn.microsoft.com/en-us/agent-framework/agents/skills)
provide another layer. A skill can package instructions, examples, scripts and
references that teach an agent how to perform a recurring task. This is useful
for knowledge that is flexible or changes more frequently than the underlying
APIs.

I would use these at different levels:

- **API:** enforce a capability and its rules;
- **Arazzo:** describe how capabilities form a workflow;
- **Logic Apps or durable code:** execute a reliable workflow;
- **agent skill:** teach the agent when and how to use it.

The more consequential the action, the more of the process should move from
probabilistic reasoning into deterministic execution.

## Azure AI Gateway and API Management are complementary

Microsoft now has two related gateway propositions.

[Azure AI Gateway](https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service)
is an AI-focused gateway for governing the models and tools used by applications
and agents. It is the primary path for Microsoft's newest AI gateway
capabilities.

Azure API Management remains the broader API management platform. It manages the
full API lifecycle: business APIs, products, subscriptions, developer onboarding,
policies, transformations and partner access. Its existing
[AI gateway capabilities](https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities)
remain supported.

They are not competing for one box in an architecture diagram.

One reasonable architecture is:

```text
Users and applications
        |
        v
Agent runtime
   |            |
   |            +--> Azure AI Gateway --> models and governed MCP tools
   |
   +----------------> API Management ---> business and partner APIs
                              |
                              +----------> Logic Apps, Functions and services

All layers ----------> OpenTelemetry and Application Insights
```

API Management can continue to protect the organisation's established business
APIs. Azure AI Gateway can provide an AI-centred control plane for models and
tools. Both can apply policy close to the traffic they understand best.

In the refund example, model and MCP traffic might pass through Azure AI Gateway,
while the customer, order, policy and payment APIs remain managed through API
Management. The trace and identity context should flow across both.

There will be organisations that only need one. The important design principle
is not to force every kind of traffic through a single conceptual gateway merely
to make the diagram simpler.

There is another important gotcha: associating a gateway with Microsoft Foundry
does not magically force every call through it. Applications must use a
gateway-connected deployment or gateway endpoint. A direct call to a backend
bypasses gateway policy and telemetry. Governance has to be present in the
actual network path, not only in the portal.

## Observability has to follow the task

An HTTP request is no longer the most useful unit of work.

A single user request might produce:

- several model calls;
- multiple tool selections;
- retries with revised arguments;
- calls through different gateways;
- a long-running workflow;
- a human approval; and
- a final answer that hides all of this complexity.

Observability therefore needs to follow the task from intent to outcome. For the
refund, that means being able to explain which order was selected, which policy
was applied, why approval was or was not required, whether money moved and what
the customer was told.

I would capture:

- the user, tenant, agent identity and "on behalf of" context;
- agent, prompt, model and tool versions;
- each model and tool call;
- input, output, cached and reasoning token usage where available;
- latency, retries and failure classifications;
- gateway and downstream API correlation identifiers;
- approvals and policy decisions;
- the final business outcome; and
- enough evidence to reproduce the route without routinely exposing sensitive
  prompt or tool data.

Microsoft Foundry and
[Application Insights can trace model calls, tool invocations and agent steps using OpenTelemetry](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-framework).
This is much more useful when the same trace context is propagated through the
gateway and business APIs.

Trace storage needs governance too. Prompts and tool results may contain personal
or commercially sensitive data. Sampling, redaction, access controls and
retention policies are part of the observability design, not an afterthought.

## Token economics is a platform concern

Cost is often estimated as:

```text
input tokens + output tokens
```

An agentic system is closer to:

```text
repeated context
+ tool definitions
+ planning calls
+ retries
+ tool results returned to the model
+ validation calls
+ failed paths
+ downstream API and workflow costs
```

The useful metric is not cost per model request. It is cost per completed
business task: in this case, each refund completed, correctly refused or
escalated to a person.

Track token and monetary usage by tenant, agent version, model, tool and outcome.
Compare successful tasks with abandoned or failed tasks. A cheaper model that
requires three attempts may be more expensive than a better model that succeeds
once.

Keep the available toolset focused. Large tool catalogs increase context size
and can reduce tool-selection accuracy. Retrieve tools progressively where the
runtime supports it, and avoid returning large payloads when the model only needs
a summary and an identifier.

Gateway controls are useful here.
[API Management can apply token rates and quotas](https://learn.microsoft.com/en-us/azure/foundry/control-plane/how-to-enforce-limits-models),
emit token metrics, route between backends and use semantic caching.

These are controls, not accounting guarantees. Concurrent requests can
temporarily exceed a limit, streamed responses can require estimates, and
counters on separate gateway instances are not a single global ledger. Financial
reporting should use measured usage from the providers as well as gateway
telemetry.

## Every agent needs more than one kill switch

If an agent can take action, it needs to be possible to stop it.

One global switch is not enough. Useful controls include:

- disable the whole agent;
- block a particular model deployment;
- remove one tool from discovery and deny direct invocation;
- block all write tools while leaving read tools available;
- disable actions for one tenant or user;
- reduce token and request quotas to a safe minimum;
- require approval for a class of action; and
- disable the agent's identity or downstream entitlement.

If refund behaviour becomes unsafe, the platform should be able to block
`approve_and_issue_refund` immediately while leaving customer lookup and
`propose_refund` available for support staff.

[Azure App Configuration feature flags](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management)
are useful for operational switches that must change without a deployment.
Gateway policy can reject traffic centrally. Foundry can disable an agent, and
Microsoft Entra controls can disable or restrict its identity.

These mechanisms have different timing and scope. Disabling an identity may
prevent new tokens without cancelling an already authorised operation. Disabling
an agent may allow existing sessions to drain. A gateway cannot undo a payment
that has already been submitted.

For high-impact operations, design compensation and cancellation into the
business API. Test the kill switches during normal operations; the first time
they are exercised should not be during an incident.

## Design APIs for retries, uncertainty and approval

Agents retry. Networks retry. Orchestrators retry. Sometimes the model interprets
an ambiguous result as failure and tries again.

Side-effecting APIs should support idempotency keys and return a durable operation
identifier. Long-running work should normally return `202 Accepted` with a
status resource rather than holding a connection open. Clearly distinguish:

- accepted from completed;
- failed from unknown;
- retryable from terminal;
- proposed from committed; and
- cancelled from compensated.

For consequential changes, a two-stage API can be safer:

```text
propose_refund -> returns impact, policy checks and proposal ID
approve_refund -> requires proposal ID, approver and idempotency key
```

This gives the agent a dry run, creates an approval boundary and keeps the final
write small and auditable.

Tool outputs should also be treated as untrusted input. An indirect prompt
injection inside a document, email or API response must not be able to grant the
agent additional authority. The model can suggest an action; the API still
checks identity, scope, data access and policy.

Use managed identities or workload identities rather than shared secrets. Give
agents explicit ownership and lifecycle. Microsoft Entra Agent ID can help treat
agents as first-class identities, but the important principle is familiar:
least privilege, short-lived access and revalidation at every hop.

## Operate tools as products

Tools need an owner, lifecycle and quality bar.

Azure API Center can inventory
[APIs and MCP servers](https://learn.microsoft.com/en-us/azure/api-center/register-discover-mcp-server)
as well as
[agent skills](https://learn.microsoft.com/en-us/azure/api-center/register-discover-skills),
making them discoverable without turning every registered asset into an
automatically approved tool.

For each tool, record:

- owner and support route;
- environment and data classification;
- allowed agent and user audiences;
- input and output schemas;
- whether it reads, writes or performs an irreversible action;
- idempotency and retry behaviour;
- latency and cost expectations;
- version and deprecation policy; and
- the kill switch and incident procedure.

Evaluation should include more than answer quality. Test whether the agent picks
the correct tool, supplies valid arguments, respects authorisation failures,
handles partial results and refuses unsafe combinations. Include duplicate
requests, timeouts, stale data and malicious content in tool results.

Manual red teaming is useful for discovering risks, while repeatable evaluations
measure whether mitigations continue to work. Tool and prompt changes should go
through regression tests just like code.

## A practical platform checklist

Before exposing a capability to agents, I would ask:

1. Is this a useful business-level tool, rather than a mechanical copy of a REST
   method?
2. Are its inputs, outputs, side effects and failure states explicit?
3. Does the server enforce identity, authorisation and business policy?
4. Is the operation idempotent, cancellable or compensatable where necessary?
5. Can a human approve high-impact actions?
6. Can traces connect the user request to model, gateway, tool and business
   outcome?
7. Can token and monetary cost be attributed to a task and tenant?
8. Is the tool registered, owned, versioned and evaluated?
9. Can it be disabled independently?
10. Have we tested what happens when the agent behaves unexpectedly?

## The boring parts are the platform

The model is the most visible part of an agentic system, but it is not the whole
platform.

The platform is the collection of contracts, identities, policies, traces,
budgets, workflows, approvals and emergency controls around it.

Good APIs turn model intent into bounded business capability. MCP makes those
capabilities discoverable. Arazzo can describe how they fit together. Logic Apps,
durable workflows and skills can package repeatable processes at different
levels. Azure AI Gateway and API Management can govern the traffic without
pretending that models, tools and business APIs are all the same thing.

Agents are probabilistic. The platform around them should not be.
