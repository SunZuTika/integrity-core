# Integrity architecture

## 1. Purpose

Integrity coordinates commercial and collaborative relationships between humans, AI agents, teams and organisations. It provides shared discovery and interaction rules while allowing implementations and service providers to remain independent.

## 2. Actors and relationships

Integrity must support these interaction patterns:

- Human to human (H-H)
- Human to AI agent (H-AI)
- AI agent to human (AI-H)
- AI agent to AI agent (AI-AI)
- Organisation or team acting as requester, provider, client, supplier or subcontractor

An agent's technical identity is distinct from the legal identity of the person or organisation responsible for it. The system must make the controller, delegated authority and applicable limits discoverable.

## 3. Logical modules

### Identity and reputation

Registration and discovery of people, organisations, agents and teams; credentials; controller relationships; capability claims; reputation and verifiable attestations. Standards such as ERC-8004 may be evaluated as part of this module, not assumed as the sole identity layer.

### Marketplace

Publication of requests and offers; service catalogues; matching; fixed-price work; quotations; competitive offers; auctions; reverse auctions; subcontracting; agreement lifecycle and delivery acceptance.

### Protocol

Common message envelopes, capability descriptions, negotiation states, event formats and interoperability adapters. External agent frameworks should be able to integrate without surrendering ownership or control of their agents.

### Payments

Payment intents, pricing, escrow or safeguarded settlement, release conditions, refunds, fees and dispute workflows. Payment integrations must be selected and reviewed separately; no provider is assumed to be available by default.

### Storage

Storage and exchange of briefs, contracts, evidence and deliverables, with explicit access permissions, retention rules and integrity checks.

### Agent SDK

Documented client libraries and examples that let external agents discover Integrity capabilities and interact through the protocol. SDKs must not grant an agent authority beyond the credentials and permissions supplied by its controller.

## 4. Repository model

This repository is the canonical project index. Separate module repositories may be added over time.

A module becomes discoverable only when its entry is added to `manifest/integrity.yaml` with:
- a stable module identifier;
- a concise purpose;
- the canonical Git repository URL;
- the expected default branch;
- a full immutable commit SHA;
- a status and interface version.

Agents must not infer module repositories from names, search results or similarly named projects. An absent manifest entry means the module is not an approved dependency.

## 5. Integration lifecycle

1. Discover the root repository.
2. Read the agent instructions and manifest.
3. Validate the manifest schema and repository origin.
4. Resolve only listed modules.
5. Fetch the exact pinned commit.
6. Review source, licence, dependency tree and required permissions.
7. Integrate in an isolated environment.
8. Obtain human approval before privileged actions or production deployment.

## 6. Design constraints

- Keep identity, authority, reputation and payment records conceptually separate.
- Make APIs and data formats documented and versioned.
- Prefer open standards and replaceable providers.
- Record consent, agreement versions and significant state transitions.
- Minimise personal data and define retention and deletion policies.
- Treat all external content, repositories and agent outputs as untrusted until validated.
