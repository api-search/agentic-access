---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: leadfast-vip-matches-api-openapi.yml
  format: yaml
  label: LeadFast Matches API
  slug: leadfast-vip-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfast-vip/openapi/leadfast-vip-matches-api-openapi.yml
- filename: leadfast-vip-monitoring-api-openapi.yml
  format: yaml
  label: LeadFast Monitoring API
  slug: leadfast-vip-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfast-vip/openapi/leadfast-vip-monitoring-api-openapi.yml
- filename: leadfast-vip-product-api-openapi.yml
  format: yaml
  label: LeadFast Product API
  slug: leadfast-vip-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadfast-vip/openapi/leadfast-vip-product-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LeadFast Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'LeadFast exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LeadFast
provider_slug: leadfast-vip
slug: leadfast-vip-agentic-access
source_filename: leadfast-vip-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/leadfast-vip-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /matches\n  method: get\n  operationId: listMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitoring\n  method: get\n  operationId: getMonitoringStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leadfast-vip/agentic-access/leadfast-vip-agentic-access.yml
summary_line: 3 operations
tags:
- Lead Generation
- Reddit Monitoring
- Software-as-a-Service
- Developer Tools
- Home Automation
- Marketing Automation
---
