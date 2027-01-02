---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: thebrettgroup-com-agent-api-openapi.yml
  format: yaml
  label: The Brett Group, LLC Agent API
  slug: thebrettgroup-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebrettgroup-com/openapi/thebrettgroup-com-agent-api-openapi.yml
- filename: thebrettgroup-com-lead-api-openapi.yml
  format: yaml
  label: The Brett Group, LLC Lead API
  slug: thebrettgroup-com-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebrettgroup-com/openapi/thebrettgroup-com-lead-api-openapi.yml
- filename: thebrettgroup-com-partner-api-openapi.yml
  format: yaml
  label: The Brett Group, LLC Partner API
  slug: thebrettgroup-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebrettgroup-com/openapi/thebrettgroup-com-partner-api-openapi.yml
consequence_counts:
  physical: 4
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Brett Group, LLC Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/lead
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/lead
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/partner
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/partner
operation_count: 14
overview: 'The Brett Group, LLC exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Brett Group, LLC
provider_slug: thebrettgroup-com
slug: thebrettgroup-com-agentic-access
source_filename: thebrettgroup-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/openapi.json, openapi/thebrettgroup-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/company\n  method: get\n  operationId: getCompanyOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/service-area\n  method: get\n  operationId: checkServiceArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/agent/permits\n  method: get\n  operationId: getLocalPermitGuidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/hiring-checklist\n  method: get\n  operationId: getHiringChecklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/options\n  method: get\n  operationId: listProjectOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead\n  method: post\n  operationId: submitRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner\n  method: post\n  operationId: applyToNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/company\n  method: get\n  operationId: getCompanyOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/service-area\n  method: get\n  operationId: checkServiceArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/permits\n  method: get\n  operationId:\
  \ getLocalPermitGuidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/hiring-checklist\n  method: get\n  operationId: getHiringChecklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/options\n  method: get\n  operationId: listProjectOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead\n  method: post\n  operationId: submitRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/partner\n  method: post\n  operationId: applyToNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/thebrettgroup-com/agentic-access/thebrettgroup-com-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Home Remodeling
- Real Estate
- Private Lending
- Build-to-Rent
- AI Assistant
---
