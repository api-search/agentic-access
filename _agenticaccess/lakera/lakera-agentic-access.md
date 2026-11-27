---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 5
api_specs:
- filename: lakera-policies-api-openapi.yml
  format: yaml
  label: Lakera Policies API
  slug: lakera-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-policies-api-openapi.yml
- filename: lakera-analytics-api-openapi.yml
  format: yaml
  label: Lakera Analytics API
  slug: lakera-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-analytics-api-openapi.yml
- filename: lakera-logs-api-openapi.yml
  format: yaml
  label: Lakera Logs API
  slug: lakera-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-logs-api-openapi.yml
- filename: lakera-projects-api-openapi.yml
  format: yaml
  label: Lakera Projects API
  slug: lakera-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-projects-api-openapi.yml
consequence_counts:
  read: 5
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lakera Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Lakera exposes 14 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lakera
provider_slug: lakera
slug: lakera-agentic-access
source_filename: lakera-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lakera-analytics-api-openapi.yml, openapi/lakera-logs-api-openapi.yml, openapi/lakera-policies-api-openapi.yml,\n  openapi/lakera-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 5\n    acting: 9\n  by_consequence:\n    read: 5\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1-beta/analytics\n  method: post\n  operationId: analytics_getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1-beta/logs\n  method: post\n  operationId: logs_getLogs\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies\n  method: post\n  operationId: policies_createPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies/{policyId}\n  method: get\n  operationId: policies_getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policyId}\n  method: put\n  operationId: policies_updatePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/policies/{policyId}\n  method: delete\n  operationId: policies_deletePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/policies\n  method: post\n  operationId: policies_createPolicyV1Beta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/policies/{policyId}\n  method: get\n  operationId: policies_getPolicyV1Beta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1-beta/policies/{policyId}\n  method: put\n  operationId: policies_updatePolicyV1Beta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/policies/{policyId}\n  method: delete\n  operationId: policies_deletePolicyV1Beta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/projects\n  method: post\n  operationId: projects_createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/projects/{projectId}\n  method: get\n  operationId: projects_getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1-beta/projects/{projectId}\n  method: put\n  operationId: projects_updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/projects/{projectId}\n  method: delete\n  operationId: projects_deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lakera/agentic-access/lakera-agentic-access.yml
summary_line: 14 operations · 9 acting
tags:
- AI Security
- LLM Security
- Prompt Injection
- Guardrails
- Red Teaming
- Generative AI
---
