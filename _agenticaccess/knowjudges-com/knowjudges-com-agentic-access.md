---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: knowjudges-com-ai-abuse-cases-api-openapi.yml
  format: yaml
  label: KnowJudges Ai Abuse Cases API
  slug: knowjudges-com-ai-abuse-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-ai-abuse-cases-api-openapi.yml
- filename: knowjudges-com-changes-api-openapi.yml
  format: yaml
  label: KnowJudges Changes API
  slug: knowjudges-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-changes-api-openapi.yml
- filename: knowjudges-com-counts-api-openapi.yml
  format: yaml
  label: KnowJudges Counts API
  slug: knowjudges-com-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-counts-api-openapi.yml
- filename: knowjudges-com-courts-api-openapi.yml
  format: yaml
  label: KnowJudges Courts API
  slug: knowjudges-com-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-courts-api-openapi.yml
- filename: knowjudges-com-health-api-openapi.yml
  format: yaml
  label: KnowJudges Health API
  slug: knowjudges-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-health-api-openapi.yml
- filename: knowjudges-com-immigration-api-openapi.yml
  format: yaml
  label: KnowJudges Immigration API
  slug: knowjudges-com-immigration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-immigration-api-openapi.yml
- filename: knowjudges-com-judges-api-openapi.yml
  format: yaml
  label: KnowJudges Judges API
  slug: knowjudges-com-judges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowjudges-com/openapi/knowjudges-com-judges-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KnowJudges Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'KnowJudges exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KnowJudges
provider_slug: knowjudges-com
slug: knowjudges-com-agentic-access
source_filename: knowjudges-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/knowjudges-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/counts\n  method: get\n  operationId: getDirectoryCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/immigration/analytics\n  method: get\n  operationId: getImmigrationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/immigration/compare\n  method:\
  \ get\n  operationId: compareImmigrationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/judges/search\n  method: get\n  operationId: searchJudges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai-abuse-cases/search\n  method: get\n  operationId: searchAiAbuseCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/judges/{slug}\n  method: get\n  operationId: getJudgeProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/judges/{slug}/biography\n  method: get\n  operationId: getJudgeBiography\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/judges/{slug}/courtroom-rules\n  method: get\n  operationId: getCourtroomRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courts/{court_key}\n  method: get\n  operationId: getCourt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courts/{court_slug}/judges\n  method: get\n  operationId: getCourtJudges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/changes\n  method: get\n  operationId: getRecentRuleChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/knowjudges-com/agentic-access/knowjudges-com-agentic-access.yml
summary_line: 12 operations
tags:
- Judicial
- Data
- Legal
- Directory
---
