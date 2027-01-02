---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: influ2-campaigns-api-openapi.yml
  format: yaml
  label: Influ2 Campaigns API
  slug: influ2-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-campaigns-api-openapi.yml
- filename: influ2-leads-api-openapi.yml
  format: yaml
  label: Influ2 Leads API
  slug: influ2-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-leads-api-openapi.yml
- filename: influ2-spend-api-openapi.yml
  format: yaml
  label: Influ2 Spend API
  slug: influ2-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-spend-api-openapi.yml
- filename: influ2-targets-api-openapi.yml
  format: yaml
  label: Influ2 Targets API
  slug: influ2-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-targets-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Influ2 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Influ2 exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Influ2
provider_slug: influ2
slug: influ2-agentic-access
source_filename: influ2-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/influ2-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /campaigns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/targets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/targets\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/targets/{target_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/targets/{target_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns_spend\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads_imp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{target_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/influ2/agentic-access/influ2-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Account Based Marketing
- B2B Advertising
- Revenue Attribution
---
