---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: operatornest-com-models-api-openapi.yml
  format: yaml
  label: OperatorNest Models API
  slug: operatornest-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/operatornest-com/openapi/operatornest-com-models-api-openapi.yml
- filename: operatornest-com-tools-api-openapi.yml
  format: yaml
  label: OperatorNest Tools API
  slug: operatornest-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/operatornest-com/openapi/operatornest-com-tools-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OperatorNest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'OperatorNest exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OperatorNest
provider_slug: operatornest-com
slug: operatornest-com-agentic-access
source_filename: operatornest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/operatornest-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tools/ai-api-cost-calculator\n  method: post\n  operationId: ai_api_cost_calculator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/ai-api-cost-calculator\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/meeting-time-zone-planner\n\
  \  method: post\n  operationId: meeting_time_zone_planner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/meeting-time-zone-planner\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/recurring-task-planner\n  method: post\n  operationId: recurring_task_planner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/recurring-task-planner\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models\n  method: get\n  operationId: list_models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/operatornest-com/agentic-access/operatornest-com-agentic-access.yml
summary_line: 7 operations
tags:
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Productivity
- Operator Nest
---
