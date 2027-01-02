---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 12
api_specs:
- filename: vokko-eu-api-keys-api-openapi.yml
  format: yaml
  label: Vokko Api Keys API
  slug: vokko-eu-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-api-keys-api-openapi.yml
- filename: vokko-eu-hosts-api-openapi.yml
  format: yaml
  label: Vokko Hosts API
  slug: vokko-eu-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-hosts-api-openapi.yml
- filename: vokko-eu-paid-api-openapi.yml
  format: yaml
  label: Vokko Paid API
  slug: vokko-eu-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-paid-api-openapi.yml
- filename: vokko-eu-well-known-api-openapi.yml
  format: yaml
  label: Vokko .well Known API
  slug: vokko-eu-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-well-known-api-openapi.yml
consequence_counts:
  read: 12
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vokko Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Vokko exposes 15 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vokko
provider_slug: vokko-eu
slug: vokko-eu-agentic-access
source_filename: vokko-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vokko-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 12\n    acting: 3\n  by_consequence:\n    read: 12\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/hosts/{domain}\n  method: get\n  operationId: lookupHost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hosts/{domain}/refresh\n  method: get\n  operationId: refreshHost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hosts/{domain}/changes\n\
  \  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hosts/{domain}/protocols/{protocol}/refresh\n  method: get\n  operationId: refreshHostProtocol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hosts/refresh\n  method: post\n  operationId: refreshHostsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/x402\n  method: get\n  operationId: x402Discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/hosts/{domain}/pay-preflight\n  method: get\n  operationId: pay_preflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/health\n  method: get\n  operationId: endpoint_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/find\n  method: get\n  operationId: find_provider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hosts/{domain}/payto-check\n  method: get\n  operationId: payto_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/{tx}/verify\n  method: get\n \
  \ operationId: verify_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sellers/trust\n  method: get\n  operationId: seller_trust\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/verify\n  method: get\n  operationId: confirmApiKeyVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys/verify\n\
  \  method: post\n  operationId: verifyApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vokko-eu/agentic-access/vokko-eu-agentic-access.yml
summary_line: 15 operations · 3 acting
tags:
- Company
- Agents
- Commerce
- Multi-Protocol
- Index
---
