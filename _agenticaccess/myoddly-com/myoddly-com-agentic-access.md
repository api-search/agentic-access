---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: myoddly-com-action-cards-api-openapi.yml
  format: yaml
  label: oddly Action Cards API
  slug: myoddly-com-action-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-action-cards-api-openapi.yml
- filename: myoddly-com-actions-api-openapi.yml
  format: yaml
  label: oddly Actions API
  slug: myoddly-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-actions-api-openapi.yml
- filename: myoddly-com-benchmarks-api-openapi.yml
  format: yaml
  label: oddly Benchmarks API
  slug: myoddly-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-benchmarks-api-openapi.yml
- filename: myoddly-com-channels-api-openapi.yml
  format: yaml
  label: oddly Channels API
  slug: myoddly-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-channels-api-openapi.yml
- filename: myoddly-com-data-api-openapi.yml
  format: yaml
  label: oddly Data API
  slug: myoddly-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-data-api-openapi.yml
- filename: myoddly-com-margins-api-openapi.yml
  format: yaml
  label: oddly Margins API
  slug: myoddly-com-margins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-margins-api-openapi.yml
- filename: myoddly-com-playbooks-api-openapi.yml
  format: yaml
  label: oddly Playbooks API
  slug: myoddly-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-playbooks-api-openapi.yml
- filename: myoddly-com-prescriptions-api-openapi.yml
  format: yaml
  label: oddly Prescriptions API
  slug: myoddly-com-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-prescriptions-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: oddly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'oddly exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: oddly
provider_slug: myoddly-com
slug: myoddly-com-agentic-access
source_filename: myoddly-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/myoddly-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/data/claims\n  method: get\n  operationId: listDataClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/benchmarks\n  method: get\n  operationId: listBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/playbooks/{id}/runs\n\
  \  method: get\n  operationId: listPlaybookRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/playbooks/rules/coverage\n  method: get\n  operationId: getRulesCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/actions/dry-run\n  method: post\n  operationId: dryRunAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/actions/verify-plan\n  method: get\n  operationId: verifyPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/channels/stats\n  method: get\n  operationId: getChannelStats\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/channels/growth-path\n  method: get\n  operationId: getGrowthPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/margins\n  method: get\n  operationId: listMargins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/action-cards\n  method: get\n  operationId: listActionCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/action-cards/{id}\n  method: get\n  operationId: getActionCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prescriptions\n\
  \  method: get\n  operationId: listPrescriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prescriptions/dry-run\n  method: post\n  operationId: dryRunPrescription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/myoddly-com/agentic-access/myoddly-com-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Artificial Intelligence
- Verification
- Data Integrity
- Compliance
- Platform
---
