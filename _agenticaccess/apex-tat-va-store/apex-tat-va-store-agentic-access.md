---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: apex-tat-va-store-health-api-openapi.yml
  format: yaml
  label: Apex Tatva Health API
  slug: apex-tat-va-store-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-health-api-openapi.yml
- filename: apex-tat-va-store-public-api-openapi.yml
  format: yaml
  label: Apex Tatva Public API
  slug: apex-tat-va-store-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-public-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Apex Tatva Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Apex Tatva exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Apex Tatva
provider_slug: apex-tat-va-store
slug: apex-tat-va-store-agentic-access
source_filename: apex-tat-va-store-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/apex-tat-va-store-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/provenance\n  method: get\n  operationId: searchProvenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/canon\n  method: get\n  operationId: searchCanon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/seal-check\n  method: get\n\
  \  operationId: checkSeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merkle-root\n  method: get\n  operationId: getCorpusMerkleRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/goals\n  method: get\n  operationId: listHealthGoals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apex-tat-va-store/agentic-access/apex-tat-va-store-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Botanicals
- Provenance
- Traditional Medicine
- Herbal
- MCP
- AI Agents
- Knowledge Base
---
