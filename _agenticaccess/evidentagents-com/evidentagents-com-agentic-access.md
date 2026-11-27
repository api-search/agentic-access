---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 21
api_specs:
- filename: evidentagents-com-demands-api-openapi.yml
  format: yaml
  label: Evident Demands API
  slug: evidentagents-com-demands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-demands-api-openapi.yml
- filename: evidentagents-com-personal-api-openapi.yml
  format: yaml
  label: Evident Personal API
  slug: evidentagents-com-personal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-personal-api-openapi.yml
- filename: evidentagents-com-quality-api-openapi.yml
  format: yaml
  label: Evident Quality API
  slug: evidentagents-com-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-quality-api-openapi.yml
- filename: evidentagents-com-service-config-api-openapi.yml
  format: yaml
  label: Evident Service Config API
  slug: evidentagents-com-service-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-service-config-api-openapi.yml
- filename: evidentagents-com-service-feedback-api-openapi.yml
  format: yaml
  label: Evident Service Feedback API
  slug: evidentagents-com-service-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-service-feedback-api-openapi.yml
- filename: evidentagents-com-services-api-openapi.yml
  format: yaml
  label: Evident Services API
  slug: evidentagents-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-services-api-openapi.yml
- filename: evidentagents-com-task-benchmarks-api-openapi.yml
  format: yaml
  label: Evident Task Benchmarks API
  slug: evidentagents-com-task-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-benchmarks-api-openapi.yml
- filename: evidentagents-com-task-canaries-api-openapi.yml
  format: yaml
  label: Evident Task Canaries API
  slug: evidentagents-com-task-canaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-canaries-api-openapi.yml
- filename: evidentagents-com-task-candidates-api-openapi.yml
  format: yaml
  label: Evident Task Candidates API
  slug: evidentagents-com-task-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-candidates-api-openapi.yml
- filename: evidentagents-com-task-contract-api-openapi.yml
  format: yaml
  label: Evident Task Contract API
  slug: evidentagents-com-task-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-contract-api-openapi.yml
- filename: evidentagents-com-task-execute-api-openapi.yml
  format: yaml
  label: Evident Task Execute API
  slug: evidentagents-com-task-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-execute-api-openapi.yml
- filename: evidentagents-com-task-match-api-openapi.yml
  format: yaml
  label: Evident Task Match API
  slug: evidentagents-com-task-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-match-api-openapi.yml
- filename: evidentagents-com-task-plan-api-openapi.yml
  format: yaml
  label: Evident Task Plan API
  slug: evidentagents-com-task-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-plan-api-openapi.yml
- filename: evidentagents-com-task-schema-api-openapi.yml
  format: yaml
  label: Evident Task Schema API
  slug: evidentagents-com-task-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-schema-api-openapi.yml
- filename: evidentagents-com-workspace-api-openapi.yml
  format: yaml
  label: Evident Workspace API
  slug: evidentagents-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-workspace-api-openapi.yml
consequence_counts:
  read: 21
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Evident Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Evident exposes 29 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Evident
provider_slug: evidentagents-com
slug: evidentagents-com-agentic-access
source_filename: evidentagents-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/evidentagents-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 21\n    acting: 8\n  by_consequence:\n    read: 21\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v3/services\n  method: get\n  operationId: browseServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/services/match\n  method: post\n  operationId: matchServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/services/{service_id}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/services/{service_id}/handoff\n  method: get\n  operationId: getServiceHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/services/coverage\n  method: get\n  operationId: getServiceCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/task-schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v3/task-match\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/service-feedback/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/service-feedback\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/service-config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/task-plan\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/task-plan\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/task-plan/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/task-benchmarks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/workspace\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v3/workspace\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/workspace/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/task-contract\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/task-contract/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v3/task-canaries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/quality\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/quality\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/demands\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/demands/draft\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/task-execute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/task-candidates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/personal/find\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/personal/handoff\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/personal/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/evidentagents-com/agentic-access/evidentagents-com-agentic-access.yml
summary_line: 29 operations · 8 acting
tags:
- Artificial Intelligence
- Agents
- Tools
- Marketplace
- Search
---
