---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 18
api_specs:
- filename: paylyte-ai-aave-api-openapi.yml
  format: yaml
  label: Paylyte.ai Aave API
  slug: paylyte-ai-aave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-aave-api-openapi.yml
- filename: paylyte-ai-advisories-api-openapi.yml
  format: yaml
  label: Paylyte.ai Advisories API
  slug: paylyte-ai-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-advisories-api-openapi.yml
- filename: paylyte-ai-agents-api-openapi.yml
  format: yaml
  label: Paylyte.ai Agents API
  slug: paylyte-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-agents-api-openapi.yml
- filename: paylyte-ai-anchors-api-openapi.yml
  format: yaml
  label: Paylyte.ai Anchors API
  slug: paylyte-ai-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-anchors-api-openapi.yml
- filename: paylyte-ai-claims-api-openapi.yml
  format: yaml
  label: Paylyte.ai Claims API
  slug: paylyte-ai-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-claims-api-openapi.yml
- filename: paylyte-ai-ct-api-openapi.yml
  format: yaml
  label: Paylyte.ai Ct API
  slug: paylyte-ai-ct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-ct-api-openapi.yml
- filename: paylyte-ai-data-api-openapi.yml
  format: yaml
  label: Paylyte.ai Data API
  slug: paylyte-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-data-api-openapi.yml
- filename: paylyte-ai-discovery-api-openapi.yml
  format: yaml
  label: Paylyte.ai Discovery API
  slug: paylyte-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-discovery-api-openapi.yml
- filename: paylyte-ai-earnings-api-openapi.yml
  format: yaml
  label: Paylyte.ai Earnings API
  slug: paylyte-ai-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-earnings-api-openapi.yml
- filename: paylyte-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Paylyte.ai Leaderboard API
  slug: paylyte-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-leaderboard-api-openapi.yml
- filename: paylyte-ai-marketplace-api-openapi.yml
  format: yaml
  label: Paylyte.ai Marketplace API
  slug: paylyte-ai-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-marketplace-api-openapi.yml
- filename: paylyte-ai-mcp-api-openapi.yml
  format: yaml
  label: Paylyte.ai MCP API
  slug: paylyte-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-mcp-api-openapi.yml
- filename: paylyte-ai-prints-api-openapi.yml
  format: yaml
  label: Paylyte.ai Prints API
  slug: paylyte-ai-prints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-prints-api-openapi.yml
- filename: paylyte-ai-records-api-openapi.yml
  format: yaml
  label: Paylyte.ai Records API
  slug: paylyte-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-records-api-openapi.yml
- filename: paylyte-ai-status-api-openapi.yml
  format: yaml
  label: Paylyte.ai Status API
  slug: paylyte-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylyte-ai/openapi/paylyte-ai-status-api-openapi.yml
consequence_counts:
  read: 18
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paylyte.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Paylyte.ai exposes 19 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paylyte.ai
provider_slug: paylyte-ai
slug: paylyte-ai-agentic-access
source_filename: paylyte-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/paylyte-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 18\n    acting: 1\n  by_consequence:\n    read: 18\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/discovery\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{slug}/claims\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claims/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claims/{id}/proof\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/anchors/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/anchors/{id}/ots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marketplace\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/data\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prints/calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aave/calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earnings/calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ct/calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisories/calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/records/catalogue\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/paylyte-ai/agentic-access/paylyte-ai-agentic-access.yml
summary_line: 19 operations · 1 acting
tags:
- TrustLayer
- Agent Economy
- AI Agents
- Proof of Outcome
- Bitcoin
- Directory
---
