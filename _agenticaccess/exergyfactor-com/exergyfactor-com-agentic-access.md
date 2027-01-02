---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: exergyfactor-com-account-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Account API
  slug: exergyfactor-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-account-api-openapi.yml
- filename: exergyfactor-com-accounting-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Accounting API
  slug: exergyfactor-com-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-accounting-api-openapi.yml
- filename: exergyfactor-com-advisor-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Advisor API
  slug: exergyfactor-com-advisor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-advisor-api-openapi.yml
- filename: exergyfactor-com-calculate-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Calculate API
  slug: exergyfactor-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-calculate-api-openapi.yml
- filename: exergyfactor-com-capabilities-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Capabilities API
  slug: exergyfactor-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-capabilities-api-openapi.yml
- filename: exergyfactor-com-health-api-openapi.yml
  format: yaml
  label: The Exergy Imperative Health API
  slug: exergyfactor-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exergyfactor-com/openapi/exergyfactor-com-health-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Exergy Imperative Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'The Exergy Imperative exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Exergy Imperative
provider_slug: exergyfactor-com
slug: exergyfactor-com-agentic-access
source_filename: exergyfactor-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/exergyfactor-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: v1_health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n  method: get\n  operationId: capabilities_v1_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/calculate/schema\n  method: get\n  operationId: calculation_schema_v1_calculate_schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounting/schema\n  method: get\n  operationId: accounting_schema_v1_accounting_schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calculate\n  method: post\n  operationId: calculate_v1_calculate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: post\n  operationId: account_v1_account_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/advisor/status\n  method: get\n  operationId: advisor_status_v1_advisor_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisor/chat\n  method: post\n  operationId: advisor_chat_v1_advisor_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/exergyfactor-com/agentic-access/exergyfactor-com-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Energy
- Calculator
- Exergy
- FreeTool
- API
---
