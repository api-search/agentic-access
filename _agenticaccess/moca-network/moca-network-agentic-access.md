---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: moca-network-agent-checkout-api-openapi.yml
  format: yaml
  label: Moca Network Agent checkout API
  slug: moca-network-agent-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-checkout-api-openapi.yml
- filename: moca-network-agent-keys-api-openapi.yml
  format: yaml
  label: Moca Network Agent keys API
  slug: moca-network-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-keys-api-openapi.yml
- filename: moca-network-agent-session-api-openapi.yml
  format: yaml
  label: Moca Network Agent session API
  slug: moca-network-agent-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-session-api-openapi.yml
- filename: moca-network-credentials-api-openapi.yml
  format: yaml
  label: Moca Network Credentials API
  slug: moca-network-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-credentials-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Moca Network Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/auth/agent/keys/partner/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/auth/agent/checkout-session
operation_count: 9
overview: 'Moca Network exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 5 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moca Network
provider_slug: moca-network
slug: moca-network-agentic-access
source_filename: moca-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/moca-network-agent-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 2\n    acting: 7\n  by_consequence:\n    read: 2\n    write: 5\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/auth/agent/keys/partner\n  method: get\n  operationId: listPartnerAgentKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/auth/agent/keys/partner\n  method: post\n  operationId: bindPartnerAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/auth/agent/keys/partner/{id}\n  method: patch\n  operationId: patchPartnerAgentKeyNickname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/auth/agent/keys/partner/{id}\n  method: delete\n  operationId: revokePartnerAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/auth/agent/keys/partner/{id}/rotate\n\
  \  method: post\n  operationId: rotatePartnerAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/auth/agent/session\n  method: post\n  operationId: createAgentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/auth/agent/checkout-session\n  method: post\n  operationId: createAgentCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/credentials\n  method: get\n  operationId: listCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/credentials/verify-by-agent\n  method: post\n  operationId: verifyCredentialByAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/moca-network/agentic-access/moca-network-agentic-access.yml
summary_line: 9 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Identity
- Blockchain
- Web3
- Privacy
---
