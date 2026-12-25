---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: llm-stats-account-api-openapi.yml
  format: yaml
  label: LLM Stats Account API
  slug: llm-stats-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-account-api-openapi.yml
- filename: llm-stats-benchmarks-api-openapi.yml
  format: yaml
  label: LLM Stats Benchmarks API
  slug: llm-stats-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-benchmarks-api-openapi.yml
- filename: llm-stats-changes-api-openapi.yml
  format: yaml
  label: LLM Stats Changes API
  slug: llm-stats-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-changes-api-openapi.yml
- filename: llm-stats-models-api-openapi.yml
  format: yaml
  label: LLM Stats Models API
  slug: llm-stats-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-models-api-openapi.yml
- filename: llm-stats-rankings-api-openapi.yml
  format: yaml
  label: LLM Stats Rankings API
  slug: llm-stats-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-rankings-api-openapi.yml
- filename: llm-stats-scores-api-openapi.yml
  format: yaml
  label: LLM Stats Scores API
  slug: llm-stats-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-scores-api-openapi.yml
- filename: llm-stats-snapshots-api-openapi.yml
  format: yaml
  label: LLM Stats Snapshots API
  slug: llm-stats-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-snapshots-api-openapi.yml
- filename: llm-stats-updates-api-openapi.yml
  format: yaml
  label: LLM Stats Updates API
  slug: llm-stats-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-updates-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LLM Stats Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'LLM Stats exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LLM Stats
provider_slug: llm-stats
slug: llm-stats-agentic-access
source_filename: llm-stats-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/llm-stats-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}\n  method: get\n  operationId: get_model_v1_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/benchmarks\n  method:\
  \ get\n  operationId: list_benchmarks_v1_benchmarks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scores\n  method: get\n  operationId: list_scores_v1_scores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rankings\n  method: get\n  operationId: get_rankings_v1_rankings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/updates\n  method: get\n  operationId: list_updates_v1_updates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: get_account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}/history\n  method: get\n  operationId: get_model_history_v1_models__model_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rankings/history\n  method: get\n  operationId: get_rankings_history_v1_rankings_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots\n  method: get\n  operationId: list_snapshots_v1_snapshots_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots/{snapshot_id}/download\n  method: get\n  operationId: download_snapshot_v1_snapshots__snapshot_id__download_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: list_changes_v1_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/llm-stats/agentic-access/llm-stats-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Benchmarks
- Leaderboards
- AI Model Pricing
- MCP
- Evaluation
---
