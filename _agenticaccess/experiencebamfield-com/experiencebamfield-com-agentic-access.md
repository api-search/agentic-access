---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: experiencebamfield-com-assistant-api-openapi.yml
  format: yaml
  label: Experience Bamfield Assistant API
  slug: experiencebamfield-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/experiencebamfield-com/openapi/experiencebamfield-com-assistant-api-openapi.yml
- filename: experiencebamfield-com-public-api-openapi.yml
  format: yaml
  label: Experience Bamfield Public API
  slug: experiencebamfield-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/experiencebamfield-com/openapi/experiencebamfield-com-public-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Experience Bamfield Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/cc_portals/bamfield/cart-quote
operation_count: 9
overview: 'Experience Bamfield exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Experience Bamfield
provider_slug: experiencebamfield-com
slug: experiencebamfield-com-agentic-access
source_filename: experiencebamfield-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/experiencebamfield-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/experience-inventory\n  method: get\n  operationId: listInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/experience-inventory/day-availability\n  method: get\n  operationId: dayAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/public/cc_portals/bamfield/source-inventory-pricing\n  method: get\n  operationId: pricingForDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/cc_portals/bamfield/experience/search\n  method: get\n  operationId: searchSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/camping-permits\n  method: get\n  operationId: campingPermits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/assistant/trip/{key}\n  method: get\n  operationId: tripSummaryForAssistant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/public/experience-media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/cc_portals/bamfield/cart-quote\n  method: post\n  operationId: quoteBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/cc_portals/bamfield/cart-link\n  method: get\n  operationId: previewCartLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/experiencebamfield-com/agentic-access/experiencebamfield-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Tourism
- Accommodation
- Outdoor Activities
- Sustainable Travel
---
