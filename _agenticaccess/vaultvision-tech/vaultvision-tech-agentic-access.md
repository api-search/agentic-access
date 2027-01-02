---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: vaultvision-tech-health-api-openapi.yml
  format: yaml
  label: VaultVision Health API
  slug: vaultvision-tech-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultvision-tech/openapi/vaultvision-tech-health-api-openapi.yml
- filename: vaultvision-tech-rankings-api-openapi.yml
  format: yaml
  label: VaultVision Rankings API
  slug: vaultvision-tech-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultvision-tech/openapi/vaultvision-tech-rankings-api-openapi.yml
- filename: vaultvision-tech-signals-api-openapi.yml
  format: yaml
  label: VaultVision Signals API
  slug: vaultvision-tech-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultvision-tech/openapi/vaultvision-tech-signals-api-openapi.yml
- filename: vaultvision-tech-vaults-api-openapi.yml
  format: yaml
  label: VaultVision Vaults API
  slug: vaultvision-tech-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaultvision-tech/openapi/vaultvision-tech-vaults-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VaultVision Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'VaultVision exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VaultVision
provider_slug: vaultvision-tech
slug: vaultvision-tech-agentic-access
source_filename: vaultvision-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vaultvision-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/methodology\n  method: get\n  operationId: getMethodology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vaults/{vault_id}/evidence\n  method: get\n  operationId: getVaultEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n\
  \  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vaults\n  method: get\n  operationId: listVaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vaults/{vault_id}\n  method: get\n  operationId: getVault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rankings/{ranking_type}\n  method: get\n  operationId: getRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vaultvision-tech/agentic-access/vaultvision-tech-agentic-access.yml
summary_line: 7 operations
tags:
- Finance
- Analytics
- Cryptocurrency
- DeFi
- Risk Management
---
