---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 14
api_specs:
- filename: extcord-io-benchmark-api-openapi.yml
  format: yaml
  label: Extcord Benchmark API
  slug: extcord-io-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-benchmark-api-openapi.yml
- filename: extcord-io-h-api-openapi.yml
  format: yaml
  label: Extcord H API
  slug: extcord-io-h-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-h-api-openapi.yml
- filename: extcord-io-llms-full-txt-api-openapi.yml
  format: yaml
  label: Extcord Llms Full.txt API
  slug: extcord-io-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-llms-full-txt-api-openapi.yml
- filename: extcord-io-llms-txt-api-openapi.yml
  format: yaml
  label: Extcord Llms.txt API
  slug: extcord-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-llms-txt-api-openapi.yml
- filename: extcord-io-ops-api-openapi.yml
  format: yaml
  label: Extcord Ops API
  slug: extcord-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-ops-api-openapi.yml
- filename: extcord-io-pipelines-api-openapi.yml
  format: yaml
  label: Extcord Pipelines API
  slug: extcord-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-pipelines-api-openapi.yml
- filename: extcord-io-privacy-api-openapi.yml
  format: yaml
  label: Extcord Privacy API
  slug: extcord-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-privacy-api-openapi.yml
- filename: extcord-io-recipes-api-openapi.yml
  format: yaml
  label: Extcord Recipes API
  slug: extcord-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-recipes-api-openapi.yml
- filename: extcord-io-types-api-openapi.yml
  format: yaml
  label: Extcord Types API
  slug: extcord-io-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-types-api-openapi.yml
- filename: extcord-io-well-known-api-openapi.yml
  format: yaml
  label: Extcord .well Known API
  slug: extcord-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extcord-io/openapi/extcord-io-well-known-api-openapi.yml
consequence_counts:
  read: 14
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Extcord Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Extcord exposes 21 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Extcord
provider_slug: extcord-io
slug: extcord-io-agentic-access
source_filename: extcord-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/extcord-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 14\n    acting: 7\n  by_consequence:\n    read: 14\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/agent.json\n  method: get\n  operationId: well_known__well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benchmark\n  method: get\n  operationId: benchmark_benchmark_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /privacy\n  method: get\n  operationId: privacy_privacy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: llms_full_llms_full_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /types\n  method: get\n  operationId: types_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ops\n  method: get\n  operationId: list_ops_ops_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ops/{op_id}\n  method: get\n  operationId: op_contract_ops__op_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ops/{op_id}\n  method: post\n  operationId: invoke_ops__op_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /h\n  method: post\n  operationId: create_handle_h_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /h/{handle_id}\n  method: get\n  operationId: get_handle_h__handle_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h/{handle_id}/value\n  method: get\n  operationId: handle_value_h__handle_id__value_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h/{handle_id}/raw\n  method: get\n  operationId: handle_raw_h__handle_id__raw_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h/{handle_id}/provenance\n  method: get\n  operationId: handle_provenance_h__handle_id__provenance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines\n  method:\
  \ post\n  operationId: run_pipeline_pipelines_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes\n  method: get\n  operationId: list_recipes_recipes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: post\n  operationId: create_recipe_recipes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{name}\n  method: get\n  operationId: get_recipe_recipes__name__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{name}\n  method: put\n  operationId: update_recipe_recipes__name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{name}\n  method: delete\n  operationId: delete_recipe_recipes__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{name}/run\n  method: post\n  operationId: run_recipe_recipes__name__run_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/extcord-io/agentic-access/extcord-io-agentic-access.yml
summary_line: 21 operations · 7 acting
tags:
- Artificial Intelligence
- Gateways
- Utility
- Agents
- Automation
- Company
---
