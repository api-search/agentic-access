---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: collegecalcai-com-chances-api-openapi.yml
  format: yaml
  label: CollegeCalcAI Chances API
  slug: collegecalcai-com-chances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collegecalcai-com/openapi/collegecalcai-com-chances-api-openapi.yml
- filename: collegecalcai-com-colleges-api-openapi.yml
  format: yaml
  label: CollegeCalcAI Colleges API
  slug: collegecalcai-com-colleges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collegecalcai-com/openapi/collegecalcai-com-colleges-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CollegeCalcAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'CollegeCalcAI exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CollegeCalcAI
provider_slug: collegecalcai-com
slug: collegecalcai-com-agentic-access
source_filename: collegecalcai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/collegecalcai-com-chances-api-openapi.yml, openapi/collegecalcai-com-colleges-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/chances\n  method: get\n  operationId: estimateChances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chances\n  method: post\n  operationId: estimateChancesPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/college-list\n  method: post\n  operationId: estimateCollegeList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/college-list\n  method: get\n  operationId: estimateCollegeListGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/score-range\n  method: get\n  operationId: collegesForScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/colleges\n  method: get\n  operationId: searchColleges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/colleges/{school}\n  method: get\n  operationId: getCollege\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/collegecalcai-com/agentic-access/collegecalcai-com-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Education
- College Admissions
- Higher Education
- Students
- Calculators
- MCP
- Artificial Intelligence
---
