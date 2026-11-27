---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: eventescapes-com-events-api-openapi.yml
  format: yaml
  label: Event Escapes Events API
  slug: eventescapes-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventescapes-com/openapi/eventescapes-com-events-api-openapi.yml
- filename: eventescapes-com-experiences-api-openapi.yml
  format: yaml
  label: Event Escapes Experiences API
  slug: eventescapes-com-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventescapes-com/openapi/eventescapes-com-experiences-api-openapi.yml
- filename: eventescapes-com-packages-api-openapi.yml
  format: yaml
  label: Event Escapes Packages API
  slug: eventescapes-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventescapes-com/openapi/eventescapes-com-packages-api-openapi.yml
- filename: eventescapes-com-payment-links-api-openapi.yml
  format: yaml
  label: Event Escapes Payment Links API
  slug: eventescapes-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventescapes-com/openapi/eventescapes-com-payment-links-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Event Escapes Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payment-links
operation_count: 6
overview: 'Event Escapes exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Event Escapes
provider_slug: eventescapes-com
slug: eventescapes-com-agentic-access
source_filename: eventescapes-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/eventescapes-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/events\n  method: get\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{idOrSlug}\n  method: get\n  operationId: getEventDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{idOrSlug}/hotels\n\
  \  method: get\n  operationId: searchHotelsNearEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packages\n  method: get\n  operationId: searchPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences\n  method: get\n  operationId: searchExperiences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment-links\n  method: post\n  operationId: createPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/eventescapes-com/agentic-access/eventescapes-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Travel
- Event
- Ticketing
- Hotels
- Sports
---
