---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 11
api_specs:
- filename: flint-network-agent-passport-api-openapi.yml
  format: yaml
  label: FLINT Network Agent Passport API
  slug: flint-network-agent-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-agent-passport-api-openapi.yml
- filename: flint-network-agent-sessions-api-openapi.yml
  format: yaml
  label: FLINT Network Agent Sessions API
  slug: flint-network-agent-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-agent-sessions-api-openapi.yml
- filename: flint-network-outcome-feedback-api-openapi.yml
  format: yaml
  label: FLINT Network Outcome Feedback API
  slug: flint-network-outcome-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-outcome-feedback-api-openapi.yml
- filename: flint-network-scout-credits-api-openapi.yml
  format: yaml
  label: FLINT Network Scout Credits API
  slug: flint-network-scout-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-scout-credits-api-openapi.yml
- filename: flint-network-trust-graph-api-openapi.yml
  format: yaml
  label: FLINT Network Trust Graph API
  slug: flint-network-trust-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-trust-graph-api-openapi.yml
- filename: flint-network-verification-records-api-openapi.yml
  format: yaml
  label: FLINT Network Verification Records API
  slug: flint-network-verification-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flint-network/openapi/flint-network-verification-records-api-openapi.yml
consequence_counts:
  physical: 5
  read: 11
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FLINT Network Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/session-revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/passport/{passport_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/scan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/scout-credits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/scout-credits/{topup_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/verify
operation_count: 27
overview: 'FLINT Network exposes 27 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 10 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FLINT Network
provider_slug: flint-network
slug: flint-network-agentic-access
source_filename: flint-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/flint-network-agent-passport-api-openapi.yml, openapi/flint-network-agent-sessions-api-openapi.yml,\n  openapi/flint-network-outcome-feedback-api-openapi.yml, openapi/flint-network-scout-credits-api-openapi.yml,\n  openapi/flint-network-trust-graph-api-openapi.yml, openapi/flint-network-verification-records-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 16\n    connected: 11\n  by_consequence:\n    write: 10\n    read: 11\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/passport\n  method: post\n  operationId: issueAgentPassport\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/passport/{passport_id}\n  method: get\n  operationId: resolveAgentPassport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/passport/{passport_id}\n  method: post\n  operationId: updateAgentMandate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/claim\n  method: post\n  operationId: claimPassportOwnership\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/otp-request\n  method: post\n  operationId: requestAgentOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/otp-verify\n  method: post\n  operationId: verifyAgentOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/session-revoke\n  method: post\n\
  \  operationId: revokeAgentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/records/{record_id}/outcome\n  method: post\n  operationId: reportRecordOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/outcomes\n  method: post\n  operationId: submitTransactionOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/scout-credits\n  method: post\n  operationId: purchaseScoutCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/scout-credits\n  method: get\n  operationId: getScoutCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/scout-credits/intent\n  method: post\n  operationId: createScoutCreditsTopupIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/scout-credits/{topup_id}\n  method: post\n  operationId: purchaseScoutCreditsTopupIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/graph/agent/{flint_agent_id}\n  method: get\n  operationId: lookupAgentReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graph/health\n  method: get\n  operationId: getTrustGraphHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/flint.json\n  method: get\n  operationId: getFlintTrustManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verify\n  method: post\n  operationId: issueAuthorizationRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/scan\n  method: post\n  operationId: purchasePreTransactionScan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/x402/verify\n  method: post\n  operationId: purchaseAgentAuthorityVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/readiness\n  method: get\n  operationId: getX402Readiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/counterparty/{address}\n  method: get\n  operationId: getCounterpartyScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x401/verify\n  method: post\n  operationId: verifyX401PrincipalPresentation\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/records/{record_id}\n  method: get\n  operationId: getVerificationRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/records/{record_id}/acknowledge\n  method: post\n  operationId: acknowledgeVerificationRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/records/schema\n  method: get\n  operationId: getVerificationRecordSchema\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/settlement-receipts/{receipt_id}\n  method: get\n  operationId: getSettlementReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flint-network/agentic-access/flint-network-agentic-access.yml
summary_line: 27 operations · 16 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Fraud Prevention
- Compliance
- Agentic Commerce
- Real-Time
---
