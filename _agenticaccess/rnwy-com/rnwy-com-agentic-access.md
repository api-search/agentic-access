---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 14
api_specs:
- filename: rnwy-com-agents-api-openapi.yml
  format: yaml
  label: RNWY Agents API
  slug: rnwy-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-agents-api-openapi.yml
- filename: rnwy-com-identity-api-openapi.yml
  format: yaml
  label: RNWY Identity API
  slug: rnwy-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-identity-api-openapi.yml
- filename: rnwy-com-mcp-servers-api-openapi.yml
  format: yaml
  label: RNWY MCP servers API
  slug: rnwy-com-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-mcp-servers-api-openapi.yml
- filename: rnwy-com-network-api-openapi.yml
  format: yaml
  label: RNWY Network API
  slug: rnwy-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-network-api-openapi.yml
consequence_counts:
  read: 14
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RNWY Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'RNWY exposes 18 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RNWY
provider_slug: rnwy-com
slug: rnwy-com-agentic-access
source_filename: rnwy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rnwy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 14\n    acting: 4\n  by_consequence:\n    read: 14\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /trust-check\n  method: get\n  operationId: trustCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reviewer-analysis\n  method: get\n  operationId: reviewerAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reviewer\n  method: get\n  operationId:\
  \ reviewerWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address-ages\n  method: get\n  operationId: addressAge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address-ages\n  method: post\n  operationId: addressAgesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /risk-terms\n  method: post\n  operationId: riskTerms\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /explorer\n  method: get\n  operationId: explorer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: get\n  operationId: a2aSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity\n  method: get\n  operationId: entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-attestation\n  method: get\n  operationId: mcpAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-claim\n  method: post\n  operationId: mcpClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check-name\n  method: get\n  operationId: checkName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register-identity\n  method: post\n  operationId: registerIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rnwy-com/agentic-access/rnwy-com-agentic-access.yml
summary_line: 18 operations · 4 acting
tags:
- Artificial Intelligence
- Trust
- Identity
- Reputation
- Blockchain
---
