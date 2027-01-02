---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: scrutica-com-datasets-api-openapi.yml
  format: yaml
  label: Scrutica Datasets API
  slug: scrutica-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-datasets-api-openapi.yml
- filename: scrutica-com-export-controls-api-openapi.yml
  format: yaml
  label: Scrutica Export Controls API
  slug: scrutica-com-export-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-export-controls-api-openapi.yml
- filename: scrutica-com-health-api-openapi.yml
  format: yaml
  label: Scrutica Health API
  slug: scrutica-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-health-api-openapi.yml
- filename: scrutica-com-page-md-api-openapi.yml
  format: yaml
  label: Scrutica Page Md API
  slug: scrutica-com-page-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-page-md-api-openapi.yml
- filename: scrutica-com-sovereign-programs-api-openapi.yml
  format: yaml
  label: Scrutica Sovereign Programs API
  slug: scrutica-com-sovereign-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrutica-com/openapi/scrutica-com-sovereign-programs-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scrutica Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Scrutica exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scrutica
provider_slug: scrutica-com
slug: scrutica-com-agentic-access
source_filename: scrutica-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrutica-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/page-md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export-controls/cascade-feed\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sovereign-programs/derivation-chain\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sovereign-programs/derivation-chain/{program_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{name}/{file}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scrutica-com/agentic-access/scrutica-com-agentic-access.yml
summary_line: 6 operations
tags:
- Artificial Intelligence
- Compute
- Governance
- Infrastructure
- Data
---
