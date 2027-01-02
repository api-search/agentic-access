---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 11
api_specs:
- filename: proofable-me-agents-api-openapi.yml
  format: yaml
  label: Proofable Agents API
  slug: proofable-me-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-agents-api-openapi.yml
- filename: proofable-me-gates-api-openapi.yml
  format: yaml
  label: Proofable Gates API
  slug: proofable-me-gates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-gates-api-openapi.yml
- filename: proofable-me-health-api-openapi.yml
  format: yaml
  label: Proofable Health API
  slug: proofable-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-health-api-openapi.yml
- filename: proofable-me-payments-api-openapi.yml
  format: yaml
  label: Proofable Payments API
  slug: proofable-me-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-payments-api-openapi.yml
- filename: proofable-me-profile-api-openapi.yml
  format: yaml
  label: Proofable Profile API
  slug: proofable-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-profile-api-openapi.yml
- filename: proofable-me-proofs-api-openapi.yml
  format: yaml
  label: Proofable Proofs API
  slug: proofable-me-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-proofs-api-openapi.yml
- filename: proofable-me-verification-api-openapi.yml
  format: yaml
  label: Proofable Verification API
  slug: proofable-me-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofable-me/openapi/proofable-me-verification-api-openapi.yml
consequence_counts:
  physical: 2
  read: 11
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Proofable Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/proofs/revoke-self/{qHash}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/profile/gates/{gateId}/fulfill
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/profile/gates/{gateId}/orders/{qHash}/result
operation_count: 21
overview: 'Proofable exposes 21 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 7 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Proofable
provider_slug: proofable-me
slug: proofable-me-agentic-access
source_filename: proofable-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/proofable-me-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 11\n    acting: 10\n  by_consequence:\n    read: 11\n    write: 7\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verification/verifiers\n  method: get\n  operationId: getVerifierCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/verification/standardize\n  method: post\n  operationId: buildSigningString\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verification\n  method: post\n  operationId: submitVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verification/status-batch\n  method: post\n  operationId: getVerificationStatusBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/proofs/by-wallet/{address}\n  method: get\n  operationId: getProofsByWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proofs/check\n  method: get\n  operationId: proofCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proofs/check\n  method: post\n  operationId: proofCheckPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proofs/revoke-self/{qHash}\n  method: post\n  operationId: revokeSelf\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/proofs/erase-all\n  method: post\n  operationId: eraseAllProofs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proofs/{qHash}\n  method: get\n  operationId: getProofRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/profile/usage\n  method: get\n  operationId: getProfileUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/profile/gates/discoverable\n  method: get\n  operationId: listDiscoverableGates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/profile/gates/{gateId}\n  method: get\n  operationId: getGate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/profile/gates/{gateId}/fulfill\n  method: post\n  operationId: fulfillGate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/profile/gates/{gateId}/orders/{qHash}/result\n  method: post\n  operationId:\
  \ postListingOrderResult\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/pricing\n  method: get\n  operationId: getPaymentPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payments/methods\n  method: get\n  operationId: getPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/import/preview\n  method: post\n  operationId: previewAgentImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/import/commit\n  method: post\n  operationId: commitAgentImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/chat/turn\n  method: post\n  operationId: streamAgentChatTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/proofable-me/agentic-access/proofable-me-agentic-access.yml
summary_line: 21 operations · 10 acting · 1 human-in-the-loop
tags:
- AI Agents
- Identity
- Authorization
- Proof Layer
---
