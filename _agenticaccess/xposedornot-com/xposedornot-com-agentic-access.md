---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: xposedornot-com-analytics-api-openapi.yml
  format: yaml
  label: XposedOrNot Analytics API
  slug: xposedornot-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-analytics-api-openapi.yml
- filename: xposedornot-com-breaches-api-openapi.yml
  format: yaml
  label: XposedOrNot Breaches API
  slug: xposedornot-com-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-breaches-api-openapi.yml
- filename: xposedornot-com-domain-breaches-api-openapi.yml
  format: yaml
  label: XposedOrNot Domain Breaches API
  slug: xposedornot-com-domain-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xposedornot-com/openapi/xposedornot-com-domain-breaches-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: XposedOrNot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'XposedOrNot exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: XposedOrNot
provider_slug: xposedornot-com
slug: xposedornot-com-agentic-access
source_filename: xposedornot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xposedornot-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/breaches\n  method: get\n  operationId: getBreaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check-email/{email}\n  method: get\n  operationId: checkEmailBreaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breach-analytics\n  method: get\n  operationId:\
  \ getBreachAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain-breaches\n  method: post\n  operationId: getDomainBreaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xposedornot-com/agentic-access/xposedornot-com-agentic-access.yml
summary_line: 4 operations
tags:
- Data Breaches
- Email Security
- Password Leak
- Domain Monitoring
- Threat Intelligence
- Open Source
---
