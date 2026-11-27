---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 11
api_specs:
- filename: taskhawktech-com-opaque-event-interface-openapi.json
  format: json
  label: TaskHawk Opaque Event Interface
  slug: taskhawk-opaque-event-interface
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-opaque-event-interface-openapi.json
- filename: taskhawktech-com-billing-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Billing API
  slug: taskhawktech-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-billing-api-openapi.yml
- filename: taskhawktech-com-events-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Events API
  slug: taskhawktech-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-events-api-openapi.yml
- filename: taskhawktech-com-governance-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Governance API
  slug: taskhawktech-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-governance-api-openapi.yml
- filename: taskhawktech-com-media-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Media API
  slug: taskhawktech-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-media-api-openapi.yml
- filename: taskhawktech-com-shield-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Shield API
  slug: taskhawktech-com-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-shield-api-openapi.yml
- filename: taskhawktech-com-signup-api-openapi.yml
  format: yaml
  label: TaskHawk Systems Signup API
  slug: taskhawktech-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskhawktech-com/openapi/taskhawktech-com-signup-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TaskHawk Systems Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /media/revoke/{certificate_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /governance/mpp/session
operation_count: 27
overview: 'TaskHawk Systems exposes 27 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 14 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TaskHawk Systems
provider_slug: taskhawktech-com
slug: taskhawktech-com-agentic-access
source_filename: taskhawktech-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/taskhawktech-com-billing-api-openapi.yml, openapi/taskhawktech-com-governance-api-openapi.yml,\n  openapi/taskhawktech-com-media-api-openapi.yml, openapi/taskhawktech-com-opaque-event-interface-openapi.json,\n  openapi/taskhawktech-com-shield-api-openapi.yml, openapi/taskhawktech-com-signup-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 11\n    acting: 16\n  by_consequence:\n    read: 11\n    write: 14\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /payment/discovery\n  method: get\n  operationId: getPaymentDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/discovery\n  method: head\n  operationId: headPaymentDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/badge\n  method: get\n  operationId: getPaymentBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/badge\n  method: head\n  operationId: headPaymentBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/quote\n  method: get\n  operationId: getPaymentQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/health\n  method: head\n\
  \  operationId: getPaymentHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/health\n  method: get\n  operationId: getPaymentHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/verify\n  method: post\n  operationId: verify-action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/attest\n  method: post\n  operationId: attest-action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/bind\n  method: post\n  operationId: bind-intent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/verify-outcome\n  method: post\n  operationId: verify-outcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/bundle\n  method: post\n  operationId: generate-bundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/mpp/session\n  method: post\n  operationId: mpp-create-session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/mpp/heartbeat\n  method: post\n  operationId: mpp-heartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/mpp/close\n  method: post\n  operationId: mpp-close-session\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/capabilities\n  method: get\n  operationId: media_capabilities_media_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/verify\n  method: get\n  operationId: media_verify_tool_media_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/verify\n  method: post\n  operationId: verify_media_media_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/status/{certificate_id}\n  method: get\n  operationId: media_certificate_status_media_status__certificate_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/approve/{certificate_id}\n  method: post\n  operationId: approve_media_certificate_media_approve__certificate_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/revoke/{certificate_id}\n  method: post\n  operationId: revoke_media_certificate_media_revoke__certificate_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /media/attest\n  method: post\n  operationId: attest_media_media_attest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/verify/{certificate_id}\n  method: get\n  operationId: lookup_certificate_media_verify__certificate_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: submitOpaqueEvent\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shield/scan\n  method: post\n  operationId: shield-scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shield/scan-free\n  method: post\n  operationId: shield-scan-free\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/taskhawktech-com/agentic-access/taskhawktech-com-agentic-access.yml
summary_line: 27 operations · 16 acting · 1 human-in-the-loop
tags:
- AI Governance
- Agent Security
- Runtime Enforcement
- Policy Enforcement
- Provenance
- Compliance
- Prompt Injection Detection
- Media Attestation
- Post-Quantum Cryptography
- Formal Verification
- x402
- L402
- Machine Payments
- MCP
- A2A
- Agent-Native
- Government
- Defense
---
