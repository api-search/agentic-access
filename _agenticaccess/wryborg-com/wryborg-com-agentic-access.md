---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: wryborg-com-changes-api-openapi.yml
  format: yaml
  label: Wryborg Changes API
  slug: wryborg-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-changes-api-openapi.yml
- filename: wryborg-com-entries-api-openapi.yml
  format: yaml
  label: Wryborg Entries API
  slug: wryborg-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-entries-api-openapi.yml
- filename: wryborg-com-meta-api-openapi.yml
  format: yaml
  label: Wryborg Meta API
  slug: wryborg-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-meta-api-openapi.yml
- filename: wryborg-com-recalls-api-openapi.yml
  format: yaml
  label: Wryborg Recalls API
  slug: wryborg-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-recalls-api-openapi.yml
- filename: wryborg-com-reference-api-openapi.yml
  format: yaml
  label: Wryborg Reference API
  slug: wryborg-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-reference-api-openapi.yml
- filename: wryborg-com-screening-api-openapi.yml
  format: yaml
  label: Wryborg Screening API
  slug: wryborg-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-screening-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wryborg Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Wryborg exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wryborg
provider_slug: wryborg-com
slug: wryborg-com-agentic-access
source_filename: wryborg-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/food-openapi.json, openapi/sanctions-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls\n  method: get\n  operationId: listRecalls\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls/changes\n  method: get\n  operationId: listRecallChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls/{recall_id}\n  method: get\n  operationId: getRecall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allergens\n  method: get\n  operationId: listAllergens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method:\
  \ get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entries\n  method: get\n  operationId: entries_entries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screen\n  method: get\n  operationId: screen_screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: list_changes_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entries/{entry_id}\n  method: get\n  operationId: entry_entries__entry_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /programs\n  method: get\n  operationId: programs_programs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: sources_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wryborg-com/agentic-access/wryborg-com-agentic-access.yml
summary_line: 15 operations
tags:
- Company
- Compliance
- Screening
- Data
---
