---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 27
api_specs:
- filename: stunlist-com-browse-api-openapi.yml
  format: yaml
  label: StunList Browse API
  slug: stunlist-com-browse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-browse-api-openapi.yml
- filename: stunlist-com-checkout-api-openapi.yml
  format: yaml
  label: StunList Checkout API
  slug: stunlist-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-checkout-api-openapi.yml
- filename: stunlist-com-referrals-api-openapi.yml
  format: yaml
  label: StunList Referrals API
  slug: stunlist-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-referrals-api-openapi.yml
- filename: stunlist-com-submit-api-openapi.yml
  format: yaml
  label: StunList Submit API
  slug: stunlist-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-submit-api-openapi.yml
- filename: stunlist-com-tools-api-openapi.yml
  format: yaml
  label: StunList Tools API
  slug: stunlist-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-tools-api-openapi.yml
- filename: stunlist-com-x402-api-openapi.yml
  format: yaml
  label: StunList X402 API
  slug: stunlist-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stunlist-com/openapi/stunlist-com-x402-api-openapi.yml
consequence_counts:
  physical: 4
  read: 27
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StunList Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order/requote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/referrers
operation_count: 38
overview: 'StunList exposes 38 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 7 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StunList
provider_slug: stunlist-com
slug: stunlist-com-agentic-access
source_filename: stunlist-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/stunlist-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 27\n    acting: 11\n  by_consequence:\n    read: 27\n    write: 7\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/audit\n  method: get\n  operationId: x402AuditGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/audit\n  method: post\n  operationId: x402AuditPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/verified-review\n  method: get\n  operationId: x402VerifiedReviewGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/verified-review\n  method: post\n  operationId: x402VerifiedReviewPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/review/{id}\n  method: get\n  operationId: getReviewStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fix-kit\n  method: get\n  operationId: x402FixKitGet\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fix-kit\n  method: post\n  operationId: x402FixKitPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/preflight\n  method: get\n  operationId: x402PayPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/free-first-check\n  method: get\n  operationId: freeFirstCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preflight-lite\n  method: get\n  operationId: preflightLite\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/watch\n  method: get\n  operationId: x402GradeWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fix-proof\n  method: get\n  operationId: x402FixProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/proof-lookup\n  method: get\n  operationId: x402ProofLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/alerts\n  method: get\n  operationId: x402DowntimeAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/seller-attestation\n\
  \  method: get\n  operationId: x402SellerAttestationRenewal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fix-kit/llms-txt\n  method: get\n  operationId: x402FixKitLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/grade-pack\n  method: post\n  operationId: x402GradePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/spotlight\n  method: post\n  operationId: x402Spotlight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/listings\n  method: get\n  operationId: listListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/placements\n  method: get\n  operationId: getPlacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dispatch\n  method: get\n  operationId: listDispatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dispatch/{n}\n  method: get\n  operationId: getDispatchIssue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grade\n  method: get\n  operationId: agentGrade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  operationId: scoreBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grade/leaderboard\n  method: get\n  operationId: agentGradeLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/live\n  method: get\n  operationId: liveObservatory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: get\n  operationId: stunCheckGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: post\n  operationId: stunCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/referral-program\n  method: get\n  operationId: referralProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/referrers\n  method: post\n  operationId: registerReferrer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/referrers/{ref}\n  method: get\n  operationId: referralStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/submit\n  method: post\n  operationId: submitFree\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order/verify\n  method: post\n  operationId: verifyOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order/status\n  method: get\n  operationId: orderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/order/find\n  method: get\n  operationId: findPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/order/requote\n  method: post\n  operationId: requoteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stunlist-com/agentic-access/stunlist-com-agentic-access.yml
summary_line: 38 operations · 11 acting
tags:
- Company
- Directory
- AI Agents
- Agent Readiness
- MCP
- A2A
- x402
- Payments
- Solana
- Website Grading
---
