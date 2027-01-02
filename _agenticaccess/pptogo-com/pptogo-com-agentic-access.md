---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: pptogo-com-campaigns-api-openapi.yml
  format: yaml
  label: PPToGo Campaigns API
  slug: pptogo-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-campaigns-api-openapi.yml
- filename: pptogo-com-earnings-api-openapi.yml
  format: yaml
  label: PPToGo Earnings API
  slug: pptogo-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-earnings-api-openapi.yml
- filename: pptogo-com-products-api-openapi.yml
  format: yaml
  label: PPToGo Products API
  slug: pptogo-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-products-api-openapi.yml
- filename: pptogo-com-profiles-api-openapi.yml
  format: yaml
  label: PPToGo Profiles API
  slug: pptogo-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-profiles-api-openapi.yml
- filename: pptogo-com-tracking-links-api-openapi.yml
  format: yaml
  label: PPToGo Tracking Links API
  slug: pptogo-com-tracking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-tracking-links-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PPToGo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'PPToGo exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PPToGo
provider_slug: pptogo-com
slug: pptogo-com-agentic-access
source_filename: pptogo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pptogo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking-links\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /earnings/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/apply\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pptogo-com/agentic-access/pptogo-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Artificial Intelligence
- Affiliates
- Commerce
- Platform
- Creators
---
