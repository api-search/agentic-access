---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 13
api_specs:
- filename: flitch-io-audit-api-openapi.yml
  format: yaml
  label: Flitch Audit API
  slug: flitch-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-audit-api-openapi.yml
- filename: flitch-io-calculations-api-openapi.yml
  format: yaml
  label: Flitch Calculations API
  slug: flitch-io-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-calculations-api-openapi.yml
- filename: flitch-io-changes-api-openapi.yml
  format: yaml
  label: Flitch Changes API
  slug: flitch-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-changes-api-openapi.yml
- filename: flitch-io-connections-api-openapi.yml
  format: yaml
  label: Flitch Connections API
  slug: flitch-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-connections-api-openapi.yml
- filename: flitch-io-dashboards-api-openapi.yml
  format: yaml
  label: Flitch Dashboards API
  slug: flitch-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-dashboards-api-openapi.yml
- filename: flitch-io-datasets-api-openapi.yml
  format: yaml
  label: Flitch Datasets API
  slug: flitch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-datasets-api-openapi.yml
- filename: flitch-io-me-api-openapi.yml
  format: yaml
  label: Flitch Me API
  slug: flitch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-me-api-openapi.yml
- filename: flitch-io-space-api-openapi.yml
  format: yaml
  label: Flitch Space API
  slug: flitch-io-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-space-api-openapi.yml
- filename: flitch-io-tables-api-openapi.yml
  format: yaml
  label: Flitch Tables API
  slug: flitch-io-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-tables-api-openapi.yml
consequence_counts:
  read: 13
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Flitch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Flitch exposes 16 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Flitch
provider_slug: flitch-io
slug: flitch-io-agentic-access
source_filename: flitch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/flitch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 13\n    acting: 3\n  by_consequence:\n    read: 13\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /space/{object}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{id}/rows\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculations/{id}/value\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tables/{id}/rows\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/{id}/rows\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{id}/rows/{rowId}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{id}/rows/{rowId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboards\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboards/{id}/views\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{id}/query\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flitch-io/agentic-access/flitch-io-agentic-access.yml
summary_line: 16 operations · 3 acting
tags:
- Company
- Business Intelligence
- Dashboards
- Analytics
- Artificial Intelligence
- App Builder
- Workflows
- MCP
- Data Integration
---
