---
title: "Are we building monoliths again? This time with AI agents."
description: "An AI agent can operate entirely within its technical permissions and still exceed its business authority. How much autonomy should we give it?"
edition: "02"
date: 2026-12-21 09:00:00 +0400
layout: post
permalink: /articles/ai-agent-monoliths/
---

Over the last couple of decades, we've spent a considerable amount of time discussing how to decompose applications, separate responsibilities, reduce dependencies and establish clear boundaries between different components of a solution.

We've gone through service-oriented architectures, microservices, domain-driven design, event-driven architectures and several other approaches to address some of these challenges.

Interestingly, when I look at some of the discussions around agentic AI today, I sometimes have the impression that we are moving in the opposite direction.

We give an AI agent a comprehensive set of instructions, access to several tools, information about our business processes, knowledge bases, memory and the ability to interact directly with our customers.

We then expect it to understand the customer's intention, determine which business rules apply, retrieve the necessary information, decide what to do, validate the outcome and communicate the result.

And, in some cases, we also ask the same agent to make sure it complies with all the instructions we have provided.

Quite an interesting job description.

**Have we spent decades decomposing monolithic applications only to start building monolithic AI agents?**

## 1. How much intelligence do we actually need?

Over the last few months, I've been exploring some of these questions while building [GovernedGraph](https://github.com/lhgomes/azure-governed-graph), an open-source reference implementation focused on governed AI interactions in regulated customer journeys.

One of the objectives was to understand how we could take advantage of the natural conversation capabilities of generative AI while retaining control over business decisions, information disclosure and customer communication.

The solution supports both chat and voice interactions.

From the beginning, one of the architectural questions was how much responsibility should be delegated to the generative model.

Consider a relatively simple customer interaction.

Depending on the context, the application may need to establish who the customer is, understand the intention behind the question, determine whether the requested information can be disclosed, retrieve authoritative data, identify the applicable business rules, prepare a response and validate what will be communicated.

A sufficiently capable generative model, with the appropriate instructions and tools, could potentially participate in most of these activities.

But should it?

Some of these activities require reasoning and language generation. Others are classification problems. Some require deterministic calculations, while others depend on explicit business or regulatory decisions.

Why would we assume that the same technology is the most appropriate choice for all of them?

![A specialised model classifies intent, a business service applies policy, a generative model drafts the reply and the application decides whether to release it.](/assets/images/ai-agent-monoliths/responsibilities.svg)

## 2. What if we started with smaller decisions?

One of the technologies I've been experimenting with is [Microsoft Decision 1.1](https://learn.microsoft.com/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision), a specialised model designed to evaluate predefined alternatives and return probability scores.

This opens up an interesting architectural possibility.

Instead of asking a generative model to analyse an entire customer interaction and determine everything that needs to happen next, we can break down parts of the problem into smaller, more specific questions.

For example, we may want to understand whether the customer is requesting information or asking us to perform an action, whether the request falls within a supported business scenario, or whether additional clarification is required.

Each of these questions can have its own evaluation criteria, confidence thresholds and fallback mechanisms.

Some can also be evaluated in parallel.

![An illustrative classification workflow evaluates intent, scope and clarity in parallel. The application uses the scores to continue, clarify or escalate.](/assets/images/ai-agent-monoliths/smaller-decisions.svg)

In one of my experiments with GovernedGraph, breaking down the intent classification process into smaller, independent questions improved the classification results from 19 to 21 correct outcomes across a synthetic evaluation set of 22 scenarios.

At the same time, the input token consumption associated with those requests was reduced by approximately 80%.

Obviously, this is a small experiment and doesn't establish how the same approach would perform across different business scenarios.

What I found particularly interesting was that the improvement came from changing the way the problem was presented to the model.

I didn't need a more capable model.

I needed to ask smaller questions.

This also made it easier to identify which individual decision was producing an unexpected result, evaluate it independently and make changes without having to revisit the entire conversation.

Something that should sound relatively familiar to anyone who has been working with software architecture for some time.

## 3. Are multiple agents always the answer?

At this point, one could argue that the natural evolution would be to introduce a multi-agent architecture.

An agent to classify the intention, another to retrieve information, another to validate compliance, another to review the response and perhaps a supervisor agent to coordinate all of them.

There are certainly scenarios where this approach makes sense.

However, I sometimes wonder whether we are becoming too comfortable with the idea that every architectural responsibility needs to be assigned to an agent.

If a decision can be implemented through a business rule, why introduce an agent?

If a classification problem can be addressed through a specialised model, why introduce an autonomous reasoning loop?

If an existing business service already provides an authoritative result, why ask a language model to reproduce it?

Every additional agent introduces its own context, instructions, potential failure scenarios, execution time and operational cost.

It may also introduce another layer of uncertainty into a process that was previously predictable.

We could easily end up reproducing some of the challenges we've experienced with distributed applications, with the additional complexity of having several components whose behaviour is probabilistic.

One of the interesting aspects of building GovernedGraph has been identifying where I could reduce the amount of autonomy in the solution without compromising the customer experience.

In some cases, reducing autonomy actually made the solution easier to understand, test and improve.

## 4. Who is governing whom?

Another interesting discussion emerged when I started looking at how governance capabilities could be exposed to the agent.

With the evolution of tool calling, MCP and agent-to-agent communication, it has become increasingly convenient to expose existing application capabilities to AI agents.

We can expose a service that validates information, another that checks whether a particular action is permitted and another that reviews the content of a response.

We can then instruct the agent to invoke these capabilities whenever appropriate.

From an integration perspective, this is quite attractive.

From a governance perspective, I believe there is an important distinction to be made.

**If an agent is responsible for deciding whether a mandatory control should be executed, is that control really mandatory?**

Even if the agent invokes the control, what guarantees that the result will be respected?

What happens if the control is unavailable?

Can the agent continue the conversation using information it already has in its context?

Can it reformulate a previously validated response in a way that changes its meaning?

These questions become particularly relevant when an organisation is accountable for what is communicated to a customer.

A perfectly accurate piece of information may still be inappropriate to disclose to a particular individual, at a particular moment or through a particular channel.

Accuracy is only one part of the problem.

## 5. And then the agent starts talking...

Introducing voice interactions into GovernedGraph made this discussion even more interesting.

The existing application already supported chat, with a workflow responsible for determining what information could be used, generating the response, validating its content and deciding whether it could be communicated to the customer.

When introducing a voice agent, one of the options I considered was exposing these existing capabilities as tools.

The voice agent could manage the conversation, invoke the necessary capabilities and communicate the result.

It would have been a relatively natural integration approach.

However, there was one particular aspect of this design that made me reconsider it.

Even if all the tools were invoked correctly, the voice agent would still be responsible for generating the final response.

And once the agent starts speaking, we have a slightly different problem.

In a chat interaction, I can hold the complete response, validate it, reject it or request a new one before making it available to the customer.

In a voice interaction, if we start streaming the response while it is still being generated and validated, we may identify a problem after part of the information has already been communicated.

We can interrupt the agent.

We can apologise.

We can register the incident.

**We can't make the customer unhear what was already said.**

## 6. A voice agent that doesn't decide what to say

I ended up implementing a different approach.

The voice agent manages the voice interaction, while a model-free conversation engine connects it to the existing governed workflow.

Both chat and voice use the same underlying application to process the interaction, retrieve information, apply business rules, generate the response and validate what can be communicated.

![Chat messages and voice transcripts enter the same workflow. Only a checked response can be displayed or spoken. A rejected draft is withheld.](/assets/images/ai-agent-monoliths/chat-and-voice.svg)

The generative model continues to play an important role in the conversation.

Its output, however, is subject to the decisions and controls implemented by the application before reaching the customer.

Interestingly, one of the most important components of the voice agent architecture didn't require a language model at all.

This also allowed me to preserve the existing governance mechanisms across both channels and avoid maintaining two different implementations of the same business controls.

There was, however, a price to pay.

## 7. How much does governance cost?

Waiting for a complete response to be generated and validated before the customer hears anything introduces a very noticeable challenge in a voice conversation.

Latency.

During my initial experiments, it took approximately 13 seconds for the customer to start hearing the answer.

Try having a conversation with someone who takes 13 seconds to start responding to you.

One of the obvious opportunities for improvement would have been to simplify the governance process or remove some of the validations.

Interestingly, when I investigated where the time was actually being spent, one of the biggest bottlenecks was related to how the application was retrieving historical data.

A few relatively traditional software engineering improvements reduced the median processing time of the governed workflow from 8 seconds to 4.9 seconds, preserving all the existing governance controls. The time to hear the first audio dropped to approximately 10 seconds.

The end-to-end experience still needs improvement, and these are preliminary results from a development environment using synthetic data.

However, it made me wonder how often we challenge the cost of governance before understanding the cost of our own implementation decisions.

## Final considerations

### Have we forgotten some of the basics?

The more I work with agentic AI, the more I find myself revisiting architectural principles that have been around for quite some time.

Separation of concerns. Single responsibility. Explicit contracts. Least privilege. Defence in depth. Observability. Independent testing. Failure isolation.

The technology has introduced several new capabilities and, certainly, some very interesting new challenges.

It has also made it incredibly easy to concentrate responsibilities that we would probably challenge during a traditional architecture review.

I would find it difficult to justify an application component that interprets customer requests, determines the applicable business policies, executes transactions, validates its own decisions and communicates directly with the customer, all based on a comprehensive set of written instructions.

Somehow, when we call that component an AI agent, the discussion becomes considerably more interesting.

There is another parallel with traditional architecture and security that I believe deserves more attention.

Whenever we design an application that requires elevated privileges, we typically challenge that requirement.

Why does this component need these permissions? Can we reduce their scope? Can we restrict when they are available? What happens if they are misused? How do we monitor their usage and revoke them when necessary?

We have entire frameworks, processes and technologies dedicated to addressing these questions.

I wonder whether we are applying the same level of scrutiny to the autonomy we are giving AI agents.

An agent may have read-only access to a banking system and still communicate to a customer that a loan has been approved.

It may have no permission to modify a contract and still make a commitment on behalf of the organisation.

**An AI agent can operate entirely within its technical permissions and still exceed its business authority.**

![Read access to a loan application allows the agent to retrieve its status. The authority to approve the loan or announce an approval is a separate decision.](/assets/images/ai-agent-monoliths/least-autonomy.svg)

We are becoming increasingly sophisticated at controlling what an AI agent has access to. Are we equally sophisticated at controlling what it is authorised to decide and communicate?

I believe there is a lot of value in autonomous agents, particularly when dealing with complex, dynamic and unpredictable scenarios.

However, I would argue that autonomy should be an explicit architectural decision, with a clear understanding of the responsibilities being delegated, the consequences of an incorrect decision and the mechanisms available to prevent, detect and recover from failures.

Perhaps it's time to extend a principle that has served us well for decades.

From **least privilege** to **least privilege and least autonomy**.

Give an agent the permissions and autonomy it needs to fulfil its responsibilities, and challenge anything beyond that.

After all, if we were designing this solution without AI, would we accept the same concentration of responsibilities?

**We should be able to justify why an AI agent needs autonomy with the same architectural rigour we apply when justifying why an application needs elevated privileges.**

## References

For those interested in exploring the implementation, architectural decisions and experiments, I've made GovernedGraph available on GitHub.

- [GovernedGraph — Reference implementation](https://github.com/lhgomes/azure-governed-graph)
- [Voice agent architecture](https://github.com/lhgomes/azure-governed-graph/blob/main/docs/voice-agent-frontend.md)
- [Performance measurements and findings](https://github.com/lhgomes/azure-governed-graph/blob/main/docs/voice-agent-latency.md)
- [Microsoft Decision 1.1 — Model documentation](https://learn.microsoft.com/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision)

*The views expressed here are my own. The linked implementation is a reference for experimentation, not a production assurance or support commitment.*
