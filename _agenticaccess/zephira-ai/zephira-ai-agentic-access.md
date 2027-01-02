---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: zephira-ai-company-identity-api-openapi.yml
  format: yaml
  label: Zephira Company identity API
  slug: zephira-ai-company-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-company-identity-api-openapi.yml
- filename: zephira-ai-complete-profile-api-openapi.yml
  format: yaml
  label: Zephira Complete profile API
  slug: zephira-ai-complete-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-complete-profile-api-openapi.yml
- filename: zephira-ai-financials-api-openapi.yml
  format: yaml
  label: Zephira Financials API
  slug: zephira-ai-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-financials-api-openapi.yml
- filename: zephira-ai-people-ownership-api-openapi.yml
  format: yaml
  label: Zephira People & ownership API
  slug: zephira-ai-people-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-people-ownership-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zephira Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Zephira exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zephira
provider_slug: zephira-ai
slug: zephira-ai-agentic-access
source_filename: zephira-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zephira-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /kyb/search\n  method: post\n  operationId: searchKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/lite\n  method: get\n  operationId: liteKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/officers\n  method: get\n  operationId: officersKyb\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/officers/search\n  method: post\n  operationId: officersSearchKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/shareholders\n  method: get\n  operationId: shareholdersKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/shareholders/search/{view_mode}\n  method: post\n  operationId: shareholdersSearchKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/group-structures/lite\n  method: get\n  operationId: groupLiteKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/group-structures/full\n  method: get\n  operationId: groupFullKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/financial\n  method: get\n  operationId: financialKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/ubo\n  method: get\n  operationId: uboKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyb/{id}/full\n  method: get\n  operationId: fullKyb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zephira-ai/agentic-access/zephira-ai-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Data
- Finance
- Real-Time
---
