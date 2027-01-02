---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: thmenu-com-faq-api-openapi.yml
  format: yaml
  label: Thmenu FAQ API
  slug: thmenu-com-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-faq-api-openapi.yml
- filename: thmenu-com-pricing-api-openapi.yml
  format: yaml
  label: Thmenu Pricing API
  slug: thmenu-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-pricing-api-openapi.yml
- filename: thmenu-com-static-api-openapi.yml
  format: yaml
  label: Thmenu Static API
  slug: thmenu-com-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-static-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Thmenu Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Thmenu exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Thmenu
provider_slug: thmenu-com
slug: thmenu-com-agentic-access
source_filename: thmenu-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thmenu-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /sitemap.xml\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /{locale}/free\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{locale}/faq\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thmenu-com/agentic-access/thmenu-com-agentic-access.yml
summary_line: 5 operations
tags:
- QR menus
- Table ordering
- Digital Menu
- Payments
- Loyalty
- Reservations
- Artificial Intelligence
---
