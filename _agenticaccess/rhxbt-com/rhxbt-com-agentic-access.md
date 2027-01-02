---
acting_count: 0
action_class_counts:
  connected: 24
api_specs:
- filename: rhxbt-com-agent-api-openapi.yml
  format: yaml
  label: 0xrhXBT Agent API
  slug: rhxbt-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-agent-api-openapi.yml
- filename: rhxbt-com-chain-api-openapi.yml
  format: yaml
  label: 0xrhXBT Chain API
  slug: rhxbt-com-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-chain-api-openapi.yml
- filename: rhxbt-com-defi-api-openapi.yml
  format: yaml
  label: 0xrhXBT Defi API
  slug: rhxbt-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-defi-api-openapi.yml
- filename: rhxbt-com-equities-api-openapi.yml
  format: yaml
  label: 0xrhXBT Equities API
  slug: rhxbt-com-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-equities-api-openapi.yml
- filename: rhxbt-com-intel-api-openapi.yml
  format: yaml
  label: 0xrhXBT Intel API
  slug: rhxbt-com-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-intel-api-openapi.yml
- filename: rhxbt-com-launches-api-openapi.yml
  format: yaml
  label: 0xrhXBT Launches API
  slug: rhxbt-com-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-launches-api-openapi.yml
- filename: rhxbt-com-meta-api-openapi.yml
  format: yaml
  label: 0xrhXBT Meta API
  slug: rhxbt-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-meta-api-openapi.yml
- filename: rhxbt-com-tokens-api-openapi.yml
  format: yaml
  label: 0xrhXBT Tokens API
  slug: rhxbt-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhxbt-com/openapi/rhxbt-com-tokens-api-openapi.yml
consequence_counts:
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 0xrhXBT Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: '0xrhXBT exposes 24 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 0xrhXBT
provider_slug: rhxbt-com
slug: rhxbt-com-agentic-access
source_filename: rhxbt-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rhxbt-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 24\n  by_consequence:\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/intel\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/topics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/posts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/log\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v2/stocks/premiums\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stocks/flows\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stocks/graph\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stocks/multipliers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stocks/corporate-actions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stocks/float\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/oracle-health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/lending\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/launches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stables\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/earn\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/bridge\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/perps\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/chain/economics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/composition\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rhxbt-com/agentic-access/rhxbt-com-agentic-access.yml
summary_line: 24 operations
tags:
- Onchain
- Data
- Finance
- Analytics
- Robinhood Chain
---
