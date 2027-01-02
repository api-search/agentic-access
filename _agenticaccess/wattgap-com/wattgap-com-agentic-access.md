---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: wattgap-com-energy-api-openapi.yml
  format: yaml
  label: WattGap Energy API
  slug: wattgap-com-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-energy-api-openapi.yml
- filename: wattgap-com-meta-api-openapi.yml
  format: yaml
  label: WattGap Meta API
  slug: wattgap-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattgap-com/openapi/wattgap-com-meta-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WattGap Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'WattGap exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WattGap
provider_slug: wattgap-com
slug: wattgap-com-agentic-access
source_filename: wattgap-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wattgap-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/energy/profile\n  method: get\n  operationId: getEnergyProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/rebates\n  method: get\n  operationId: getEnergyRebates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/score\n  method: get\n\
  \  operationId: getEnergyScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/rate-plans\n  method: get\n  operationId: getEnergyRatePlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/utility\n  method: get\n  operationId: getEnergyUtility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/program-status\n  method: get\n  operationId: getEnergyProgramStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getEnergyApiUsage\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getEnergyApiOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/citation-scorecard\n  method: get\n  operationId: getCitationScorecardMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/citation-scorecard.json\n  method: get\n  operationId: getCitationScorecardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wattgap-com/agentic-access/wattgap-com-agentic-access.yml
summary_line: 10 operations
tags:
- Energy
- Homes
- Savings
- Rebate
---
