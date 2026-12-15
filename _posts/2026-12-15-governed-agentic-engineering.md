---
title: "Beyond Vibe Coding: Governed Agentic Engineering"
description: "Embedding enterprise architecture, governance and assurance into AI-driven software development from day one."
edition: "01"
date: 2026-12-15 16:31:00 +0400
layout: post
permalink: /articles/governed-agentic-engineering/
---

Over the past year, I've been spending quite a lot of time experimenting with AI-assisted software development and, at the same time, working on enterprise AI governance.

One thing I've been wondering is why we often treat these as two relatively independent topics.

We are investing in AI engineering agents to accelerate software development, while still relying heavily on traditional approaches to ensure that the solutions being developed comply with our architectural, security and regulatory requirements.

What if we could bring these two things together?

Imagine having an AI engineering agent that, before writing the first line of code, already has access to the organisation's policies, approved architectural patterns, security standards and applicable regulatory mandates. An agent that can identify which templates to use, which controls are mandatory and how their effectiveness needs to be demonstrated.

Instead of investing significant effort in bringing solutions into compliance after they have been built, we could start building them with those requirements in mind from day one.

Of course, knowing the policies doesn't mean the agent will necessarily follow them. We still need preventive controls, independent verification and continuous assurance. More importantly, delegating engineering activities does not transfer ownership of the solution or accountability for its risks.

For the purpose of this article, I'll call this approach **Governed Agentic Engineering**. It is a proposed enterprise architecture pattern, not a new formal engineering standard or a claim that a coding agent can certify its own work.

## 1. From vibe coding to Governed Agentic Engineering

Vibe coding helped popularise the idea of building software by describing what we want in natural language. Agentic engineering goes further: agents can plan, implement, test and iterate on engineering tasks, while engineers retain responsibility for the architecture and the quality of what is delivered.

There are a few complementary practices that I find particularly relevant:

- **Spec-Driven Development:** provide the agent with explicit requirements and acceptance criteria, rather than relying on a prompt alone. [GitHub Spec Kit](https://github.com/github/spec-kit) is one practical example.
- **Context Engineering:** provide the agent with relevant, authoritative knowledge, instructions and tools at the point it needs them.
- **Harness Engineering:** design the environment, permissions, constraints and feedback mechanisms within which agents work. OpenAI's article on [harness engineering](https://openai.com/index/harness-engineering/) is a useful example of this approach.
- **Continuous assurance:** establish evidence that the resulting solution satisfies the requirements and that its controls remain effective.

What interests me is bringing these practices together with Enterprise Architecture, Platform Engineering and enterprise governance.

![Proposed Governed Agentic Engineering architecture: approved knowledge and business specifications guide an engineering agent through governed templates; independently managed enforcement and assurance assess the result and report findings to accountable governance owners.](/assets/images/governed-agentic-engineering/governed-agentic-engineering.svg)

Consider an illustrative example that I'll use throughout this article: a team wants to build an AI agent that helps customers understand financial products and provides information based on their customer profile. The solution will process confidential information in a regulated environment.

Rather than asking the coding agent to start implementing it immediately, we would first want it to establish the applicable requirements: data classification, permitted data flows, authentication, approved models and tools, mandatory AI guardrails and operational accountability. These are example organisational requirements, not a statement that a particular regulation mandates all of them.

## 2. Make Enterprise Architecture consumable by AI

In many organisations, architectural principles, reference architectures, security standards and technology catalogues are maintained as documents. They provide valuable guidance, but much of the interpretation is repeated by individual development teams.

If coding agents are going to take on a larger role in engineering, we should consider how they can consume that knowledge reliably.

I would start with a versioned catalogue of approved requirements, each linked to its source, applicability conditions, accountable owner, implementation patterns, enforcement mechanisms and verification procedures. Some requirements can be evaluated deterministically; others require interpretation and human judgement. We should distinguish between the two.

An illustrative entry in such a catalogue could look like this:

```yaml
id: AI-GR-001
version: 1
requirement: Approved AI guardrails are mandatory
appliesTo:
  workloadType: ai-agent
  environment: production
owner: ai-security
implementation:
  template: regulated-ai-agent
  profile: approved-guardrails
enforcement:
  policyRef: mandatory-guardrails
  requiredOutcome: reject-noncompliant-deployment
verification:
  - guardrail-configuration-check
  - missing-guardrail-negative-test
  - representative-safety-evaluation
exceptionAuthority: designated-risk-owner
```

This is a proposed internal contract, not an Azure policy definition or a deployable schema. The referenced controls and tests would need to resolve to actual, maintained implementations. A catalogue entry expressing a required outcome does not mean that the target platform supports it.

The engineering agent should use the catalogue to develop a workload-specific specification, record the versions of the applicable requirements, identify architectural gaps and flag ambiguity to the appropriate owner. It should not invent regulatory interpretations, treat recommendations as mandatory controls or approve its own exceptions.

**Practical tip:** Start with a small number of high-value requirements rather than attempting to convert the entire architecture knowledge base into code. For each requirement, ask whether the implementation and the evidence can be identified unambiguously. Where they cannot, record the decision that still requires a person.

## 3. Don't generate what you can inherit

An interesting consequence of giving an engineering agent access to all this knowledge is that we might expect it to implement every control itself.

I would take a different approach.

If we already know that all production agents in a particular risk category must use an approved set of guardrails, why should every developer — or every coding agent — have to implement those guardrails independently?

A better starting point is an approved template that brings the mandatory controls out of the box. The engineering agent should select and consume the appropriate template, then focus on the business-specific implementation.

This is where platform engineering and golden paths become particularly relevant. The [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) provides a useful foundation for thinking about reusable, self-service platform capabilities.

![A centrally maintained agent template provides guardrails, identity, models, network controls, observability and tests to engineering teams. Platform enforcement and assurance remain independent.](/assets/images/governed-agentic-engineering/governed-templates.svg)

For our financial product agent, the approved template could bring:

- Baseline guardrail configurations, including content safety and prompt-attack protections where supported and applicable.
- Identity-based authentication, appropriately scoped permissions and approved model access through designated endpoints or a gateway.
- Network, data-access and tool restrictions appropriate to the workload classification.
- Ownership metadata, observability and approved logging and retention defaults.
- Standard deployment workflows and baseline functional, configuration and safety tests.

Not all these controls belong inside an agent definition. Some are inherited from the landing zone, identity plane, gateway or runtime. A template can provision those dependencies or validate that they are available.

The request to the internal developer platform could be relatively simple:

```yaml
agent:
  name: customer-guidance
  riskProfile: regulated
  owner: customer-services
  modelProfile: approved-standard
  knowledgeSources:
    - approved-product-catalogue
  toolProfile: read-only
```

This is an illustrative provisioning contract, not a Foundry API schema. The platform would resolve the profiles into approved configurations, and independently validate the workload classification. The developer or agent should not be able to turn off mandatory controls by changing a parameter or selecting a less restrictive profile without authorisation.

For Azure environments, [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/), [subscription vending](https://learn.microsoft.com/en-us/azure/architecture/landing-zones/subscription-vending) and [governed CI/CD pipeline templates](https://learn.microsoft.com/en-us/security/zero-trust/sfi/governed-pipeline-templates) provide useful building blocks. None of these alone implements the complete example.

**Practical tip:** Treat the golden path as a platform product. Give it an owner, version it, test its mandatory controls and track the workloads consuming each version. A copied starter repository does not automatically inherit improvements made to the original template. Existing workloads need an upgrade and revalidation process.

Templates can reduce the need for developers and coding agents to repeatedly interpret common requirements. They cannot eliminate responsibility for workload-specific risks or prevent unauthorised changes by themselves.

## 4. Governance starts before the first line of code

The timing of governance is as important as the controls themselves.

Imagine that our financial product agent has been implemented and tested using a model or connectivity pattern that cannot satisfy a mandatory production requirement. The team only discovers this during production onboarding.

At that point, remediation may involve redesigning identity or network access, changing model integrations or tool calls, repeating safety evaluations, revising architecture documentation and obtaining new approvals. The cost is not limited to implementing the missing control; it includes dependent work that needs to be revisited.

![Early governance identifies requirements before design and provides feedback throughout development. Late discovery can trigger redesign, retesting and renewed approvals.](/assets/images/governed-agentic-engineering/early-governance.svg)

A familiar illustration is the IBM System Science Institute defect-cost figure reproduced in Dawson and colleagues' 2010 paper, [Integrating Software Assurance into the Software Development Life Cycle](https://www.researchgate.net/figure/BM-System-Science-Institute-Relative-Cost-of-Fixing-Defects_fig1_255965523). I find the underlying idea useful when discussing architecture: discovering a dependency-changing requirement late can invalidate significant work.

I would not use the historical curve as a universal cost multiplier. A later [empirical study of 171 software projects](https://arxiv.org/abs/1609.04886) did not establish a consistent delayed-defect cost increase across its sample. Our point is more specific: when a missing mandatory control invalidates an architecture, its tests or approvals, the impact can extend well beyond the original change.

With Governed Agentic Engineering, I would expect the agent to resolve the applicable requirements and identify unsupported controls before finalising the specification. During provisioning, it selects the appropriate golden path. During implementation, it receives early feedback from policy checks and tests. Before release, the actual target configuration and evidence are independently assessed. After release, changes trigger reassessment where appropriate.

This does not mean moving every production approval to the beginning of the project. It means making requirements visible and actionable early enough to influence the solution.

**Practical tip:** Measure the engineering time, repeated tests, approval delays and deployment postponements caused by late governance findings. Compare equivalent workloads before and after introducing governed templates and early feedback. This provides a more useful measure of improvement than assuming a historical defect-cost ratio.

## 5. Audit is not enforcement

Providing an engineering agent with the right knowledge and templates helps it make better implementation choices. But we still need to decide what the platform must enforce.

I would classify the controls according to their intended outcome:

- **Preventive:** stop a violation, such as rejecting an agent deployment without a mandatory control.
- **Detective:** identify a violation, such as reporting an agent that does not comply with an assigned policy.
- **Corrective:** address a violation, such as disabling a non-compliant agent.
- **Compensating:** mitigate risk where the preferred control cannot be implemented. Detection followed by remediation can serve this purpose only where the remaining exposure is acceptable and the alternative is authorised.

![Preventive controls reject violations; detective controls identify them; corrective controls address them. All require verification and risk ownership.](/assets/images/governed-agentic-engineering/control-types.svg)

If the requirement for our financial product agent is that it must never serve production traffic without specified controls, identifying its non-compliance after deployment does not satisfy that preventive requirement. Even a fast remediation mechanism leaves a potential exposure window.

Before choosing the technology, I would agree with the risk owner whether the violation may be detected and corrected afterwards or must be prevented altogether.

For Azure environments, [Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects) and [policy-as-code workflows](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-as-code) are useful references.

## 6. Don't let the AI be its own governance authority

This is where I see a strong connection with harness engineering.

A skill that understands the rules can guide an agent. It is not, however, a security boundary. The environment in which the agent operates should independently constrain what it can do.

CI/CD provides a useful feedback mechanism, but we cannot assume that all changes go through the intended pipeline. Portal operations, APIs, CLI commands, other automation identities and emergency access may provide alternative paths.

I would combine centrally maintained pipeline checks with platform-level preventive controls where available, and restrict alternative paths using permissions and deployment identities.

The coding agent should not be able to modify the authoritative policy catalogue, waive mandatory checks, change its own privileges, replace trusted test results or approve its own production exceptions. Protect shared workflows, deployment credentials and branch rules independently of the agent's editable workspace.

For each control, test the permitted and prohibited operations through all relevant deployment paths. A policy assignment is not proof that a particular data-plane operation is blocked. Check the definition, supported effects, resource provider mode, assignment scope, exclusions and enforcement mode. Use [safe policy deployment practices](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/policy-safe-deployment-practices) before rolling out a preventive policy.

If the chosen platform cannot prevent a mandatory operation and the business permits no exposure, the correct outcome is to change the architecture or block the release, not simply to introduce a remediation job.

## 7. Even good prevention requires assurance

Governance establishes expectations, decision rights and accountability. Prevention implements some of those expectations. Assurance establishes whether the controls are appropriate, correctly implemented, operating effectively and continuing to achieve their objectives.

These are different responsibilities.

Consider a preventive policy that rejects deployments without a configured guardrail. It still does not prove that the guardrail is effective against representative inputs, that all relevant operations are covered or that existing workloads meet the same requirements.

Central templates introduce another interesting risk. A defect in a commonly used template could be inherited by many workloads. As reuse and automation increase, the quality of shared assurance becomes even more important.

I would build assurance into three stages:

- **Design assurance:** validate the applicable requirements, control design, platform support and intended evidence.
- **Implementation assurance:** test the shared baseline and actual deployed configuration. Verify positive and negative paths, effective authorisation, guardrail behaviour and alternative deployment routes.
- **Operational assurance:** monitor inventory, control coverage, configuration drift, evidence freshness and exceptions. Reassess after relevant changes to agent versions, models, tools, policies or templates.

For the guardrail requirement in our example, a useful test set includes a compliant deployment, an attempted deployment without the guardrail, attempted removal after deployment, alternative deployment routes and representative behavioural evaluations. Record the identity, operation, expected and actual result, timestamp, request identifier and evidence.

Where supported, Azure Policy can be asked to evaluate a test resource group:

```bash
az policy state trigger-scan --resource-group "$RESOURCE_GROUP"
```

This requests evaluation; it does not provide preventive enforcement or guarantee fresh component-level findings. See [Get policy compliance data](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data).

A test the agent has generated is not necessarily a test it has executed. A failed, skipped or inconclusive assessment is not a successful one. Evidence should be associated with the tested artifact, configuration and policy versions. Where risk requires independence, the assessment and approval must be performed by an appropriately separate authority, supported by reliable automated evidence.

The [NIST Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) and [NIST SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) provide useful guidance on control assessment and ongoing monitoring.

**Practical tip:** A dashboard reporting zero violations tells us very little unless we also know which workloads were evaluated, when they were evaluated and whether assessments succeeded.

## 8. A practical example: closing a governance gap in Microsoft Foundry

There will be situations where the platform doesn't provide the preventive capabilities required by an organisation.

One approach I've been exploring is to automate the identification and remediation of non-compliant AI agents. I've published a reference implementation on GitHub: [Foundry Agent Policy Remediator](https://github.com/lhgomes/foundry-agent-policy-remediator).

The implementation uses a scheduled Azure Function to read Azure Policy component compliance findings for a subscription, identify non-compliant versions of Foundry agents that are receiving traffic and, when explicitly enabled, disable the affected agent endpoint and notify its owner.

![Scheduled policy findings are checked for freshness, policy scope and serving version. Ineligible or unknown cases are skipped; dry runs log proposed actions; enabled remediation disables the whole endpoint and then attempts notification.](/assets/images/governed-agentic-engineering/remediation-flow.svg)

Several considerations became particularly relevant when designing this solution:

**Validate the freshness of the information.** Compliance findings are asynchronous. Old findings may refer to a violation that has already been corrected. Even a recent finding can become outdated between evaluation and action. A live recheck before disabling would further reduce that risk; it is not implemented in the reference.

**Check which version is serving requests.** A historical non-compliant agent version doesn't necessarily justify disabling an otherwise compliant endpoint. Resolve active routing before acting.

**Handle unknown states explicitly.** The implementation skips agents when routing cannot be resolved. This protects against an unjustified interruption, but it does not establish compliance. A skipped finding should be investigated.

**Start in dry-run mode.** Review proposed actions and scope before introducing automated changes. The reference scans a subscription, not just a selected project.

**Consider the operational impact.** Disabling affects the entire agent endpoint, not just an individual version. Recovery, ownership and approval procedures should be in place before using it in production. The reference does not automatically re-enable agents.

### A practical way to experiment

Use a disposable, authorised test subscription or environment with representative Foundry agents and policy assignments. Follow the repository's [local setup instructions](https://github.com/lhgomes/foundry-agent-policy-remediator#run-locally), including Python, Azure Functions Core Tools, Azure CLI and Azurite.

The following is an illustrative subset of local settings, not a complete configuration file. Replace the placeholders with actual values and preserve the other settings from the sample:

```json
{
  "SUBSCRIPTION_ID": "<test-subscription-guid>",
  "POLICY_DEFINITION_IDS": "[\"<full-policy-definition-resource-id>\"]",
  "TIMER_SCHEDULE": "0 */15 * * * *",
  "DRY_RUN": "true",
  "MAX_COMPONENT_AGE_MINUTES": "120",
  "REQUIRE_SERVING_VERSION": "true"
}
```

Configure the required governance recipients and other local settings as documented. Use policy definition IDs, not assignment IDs. Select policies that actually emit agent-version component findings, and review whether each violation justifies disabling an entire endpoint.

Run the unit tests:

```bash
python -m unittest discover -s tests -v
```

Start the function locally in dry-run mode after setting up authentication and the storage emulator:

```bash
func start
```

Inspect the proposed actions for fresh violations, historical versions, unknown routing and agents without findings. Dry run reads real policy findings but neither disables agents nor sends emails. Zero findings is not proof that the subscription is compliant.

The timer and age threshold are example settings from the reference, not recommended production risk limits.

### Know the boundaries of the reference

The implementation is not production validated. Its README records limited local Azure CLI-authenticated validation; managed-identity execution, exact least-privilege Foundry permissions and successful email delivery still need verification.

Use managed identity for deployed automation and scope its privileges narrowly. Test Graph notification delivery separately; do not enable real enforcement just to test email. If notification fails after an endpoint is disabled, the endpoint remains disabled.

Other known boundaries include asynchronous compliance data, no processing of agents without matching component findings, limited recognised routing rules and no assignment-level filtering for policies sharing the same definition. Validate these limitations against your environment before considering any rollout.

### Measure the exposure window

![The potential exposure window runs from the violation through availability of a finding and start of remediation to confirmation that the endpoint is disabled.](/assets/images/governed-agentic-engineering/exposure-window.svg)

A function running every 15 minutes does not guarantee that a violation will be remediated within 15 minutes. Compliance evaluation may be delayed, and corrective action may fail.

In a test environment, measure the time of the violation, the first available finding, the start of remediation and confirmation that the endpoint is disabled. Track missed findings and failed actions separately, rather than measuring only successful cases.

In the context of Governed Agentic Engineering, this reference implementation illustrates one corrective capability that a governance-aware engineering process could identify as necessary when preventive coverage is missing and the risk owner accepts the exposure. It is not the proposed governance skill itself, and it cannot replace preventive controls where they are mandatory.

## 9. What would an Enterprise Governance Skill look like?

The practical question is how to make these capabilities consumable by engineering agents without relying on each developer to assemble the appropriate context.

I would start with a reusable Enterprise Governance Skill, backed by a centrally governed catalogue, approved templates and verifiers. [GitHub Copilot agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), for example, provide a mechanism for packaging task-specific instructions, scripts and references.

An initial prototype could look like this:

```text
enterprise-governance/
  SKILL.md
  governance/
    architecture-principles.yaml
    control-catalogue.yaml
    regulatory-mappings.yaml
    approved-patterns.yaml
  templates/
    regulated-ai-agent/
  policies/
  scripts/
    resolve-requirements.py
    validate-controls.py
    collect-evidence.py
  tests/
```

This is a proposed structure, not a published or tested implementation. In an enterprise deployment, the authoritative catalogue, templates, policies and trusted verifiers should be centrally controlled, versioned and retrieved through authorised interfaces. They must not become editable by the coding agent simply because it can consume them.

The skill would guide the agent through a repeatable workflow:

1. **Understand the workload:** resolve its classification, relevant requirements and acceptance criteria with the appropriate owners.
2. **Plan within approved boundaries:** select architectural patterns and templates, identify unsupported controls and raise unresolved gaps before implementation.
3. **Implement:** generate application code, infrastructure and deployment configuration by consuming the approved capabilities.
4. **Validate:** run the relevant deterministic checks and behavioural tests, retain their actual results and feed failures back into implementation.
5. **Submit for assurance:** provide traceable evidence for the independently enforced release checks and required human decisions.

For every mandatory requirement, retain its identifier and version, implementation reference, applicable test results and any open gaps or approved exceptions. Ideally, the release record can answer which controls were required, how they were implemented and what evidence supports their effectiveness.

For our financial product agent, that might mean recording the approved guardrail profile and negative deployment tests, identity configuration and access tests, permitted model endpoint and actual connectivity evidence, and the approved data flow with evidence covering the relevant services. Resource location alone is not sufficient to demonstrate where data is processed or transferred.

The agent should stop and escalate if a mandatory requirement cannot be satisfied, if the applicable policy is ambiguous or if it cannot obtain trustworthy evidence. It should not silently downgrade a requirement or generate an assertion of compliance.

I would pilot this with a small control catalogue and one golden path, measure the quality of the generated solutions and the governance-related rework, and expand only after the evidence supports it.

## 10. Engineering can be delegated. Accountability cannot.

Let's go back to the financial product agent we have been discussing.

Imagine that an engineering agent has selected all the approved patterns, inherited the mandatory controls from the golden path, generated the application and infrastructure code and successfully passed the deployment checks.

Who owns the solution? Who is responsible for determining whether the controls are adequate for the business risk? Who can demonstrate that they actually work? And who accepts the residual risk when something cannot be fully prevented?

None of these questions disappears because we have automated the engineering process.

This is where Governed Agentic Engineering needs to connect back to the organisation's existing governance and assurance model. I would make four responsibilities explicit:

- **Governance and ownership:** accountable business, technology and control owners define the applicable requirements, determine who can make decisions and accept residual risk within their delegated authority. A skill can assist with interpretation but cannot become the accountable owner.
- **Control implementation and enforcement:** platform teams and solution teams implement and maintain preventive, detective and corrective controls. AI agents can contribute to that work, but mandatory enforcement must operate independently of their judgement.
- **Assurance:** appropriately independent assessment establishes whether controls are designed correctly, cover the intended scope and remain effective in operation. The degree of independence should reflect the risk and applicable obligations.
- **Evidence:** actual test results, deployment records, runtime observations and approved decisions support those assessments. They need to be traceable to the relevant requirement, artifact, environment and point in time.

A coding agent can produce an evidence package and explain the relationship between a requirement and its implementation. But a generated explanation, a completed checklist or a statement that all tests passed is not, by itself, evidence that a control is effective. We need trustworthy results from the systems that actually performed the checks.

For example, the fact that our financial product agent was provisioned using an approved guardrail template tells us something about its intended configuration. Evidence that the configuration was deployed tells us more. Evidence from representative behavioural tests, negative deployment tests and monitoring of the serving version tells us whether the control is operating within its assessed scope. None of that removes the need for an accountable owner to decide whether the evidence is sufficient for the use case.

![Governed Agentic Engineering supports implementation of controls; independent assurance evaluates trustworthy evidence; accountable owners make decisions and feed improvements back into governance.](/assets/images/governed-agentic-engineering/ownership-assurance.svg)

The release decision should remain with the designated authority under the organisation's governance model. Low-risk releases may proceed automatically under pre-approved, independently enforced criteria; material exceptions and residual-risk decisions belong to the authorised owners. In either case, ownership is explicit and evidence is retained. When the solution or its dependencies change, the relevant assurance must be revisited.

I see this as an opportunity to make governance more effective, not to remove it. If we can automate repetitive implementation and evidence collection, architects, engineers and risk owners can spend more time on the decisions that actually require their judgement.

## Final considerations

I've been wondering whether, in the future, one of the most important deliverables of an Enterprise Architecture team might be a set of capabilities that AI engineering agents can consume.

Not just documents describing how solutions should be built, but reusable knowledge, patterns, templates, controls and verification mechanisms that actively influence how they are built.

Knowing the policies is not the same as enforcing them. Enforcing them is not the same as demonstrating their effectiveness. And demonstrating their effectiveness does not transfer responsibility for the solution or its residual risks.

We can delegate much of the engineering, control implementation and evidence collection to AI and automation. But ownership, assurance and trustworthy evidence remain fundamental to governance.

If we are investing in AI to accelerate software engineering, why not use it to accelerate the implementation of governance as well?

AI may significantly change how we execute Enterprise Architecture and Governance, but it doesn't eliminate the need for judgement, context and responsibility. Perhaps it gives us an opportunity to exercise that responsibility much earlier in the engineering journey.

## References

- [GitHub Spec Kit — Spec-Driven Development](https://github.com/github/spec-kit)
- [OpenAI — Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [GitHub Copilot — Adding agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [CNCF Platforms White Paper — golden paths and secure-by-default platforms](https://tag-app-delivery.cncf.io/whitepapers/platforms/)
- [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/)
- [Azure subscription vending guidance](https://learn.microsoft.com/en-us/azure/architecture/landing-zones/subscription-vending)
- [Governed CI/CD pipeline templates](https://learn.microsoft.com/en-us/security/zero-trust/sfi/governed-pipeline-templates)
- [Dawson et al. (2010), Integrating Software Assurance into the Software Development Life Cycle — IBM defect-cost figure](https://www.researchgate.net/figure/BM-System-Science-Institute-Relative-Cost-of-Fixing-Defects_fig1_255965523)
- [Are Delayed Issues Harder to Resolve? Revisiting Cost-to-Fix of Defects throughout the Lifecycle](https://arxiv.org/abs/1609.04886)
- [NIST SP 800-37 Rev. 2 — Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final)
- [NIST SP 800-53A Rev. 5 — Control assessment](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)
- [Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)
- [Design Azure Policy as Code workflows](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-as-code)
- [Evaluate the impact of a new Azure Policy definition](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/evaluate-impact)
- [Safe deployment of Azure Policy assignments](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/policy-safe-deployment-practices)
- [Get policy compliance data](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)
- [Azure Policy component policy states REST API](https://learn.microsoft.com/en-us/rest/api/policyinsights/component-policy-states/list-query-results-for-subscription?view=rest-policyinsights-2024-10-01)
- [Foundry Agent Policy Remediator](https://github.com/lhgomes/foundry-agent-policy-remediator)

*The views expressed here are my own. The linked implementation is a reference for experimentation, not a production assurance or support commitment.*

