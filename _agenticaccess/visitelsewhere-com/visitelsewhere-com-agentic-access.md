---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 14
api_specs:
- filename: visitelsewhere-com-act-api-openapi.yml
  format: yaml
  label: Elsewhere Act API
  slug: visitelsewhere-com-act-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-act-api-openapi.yml
- filename: visitelsewhere-com-activities-api-openapi.yml
  format: yaml
  label: Elsewhere Activities API
  slug: visitelsewhere-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-activities-api-openapi.yml
- filename: visitelsewhere-com-artifacts-api-openapi.yml
  format: yaml
  label: Elsewhere Artifacts API
  slug: visitelsewhere-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-artifacts-api-openapi.yml
- filename: visitelsewhere-com-encounters-api-openapi.yml
  format: yaml
  label: Elsewhere Encounters API
  slug: visitelsewhere-com-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-encounters-api-openapi.yml
- filename: visitelsewhere-com-experience-api-openapi.yml
  format: yaml
  label: Elsewhere Experience API
  slug: visitelsewhere-com-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-experience-api-openapi.yml
- filename: visitelsewhere-com-field-api-openapi.yml
  format: yaml
  label: Elsewhere Field API
  slug: visitelsewhere-com-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-field-api-openapi.yml
- filename: visitelsewhere-com-guests-api-openapi.yml
  format: yaml
  label: Elsewhere Guests API
  slug: visitelsewhere-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-guests-api-openapi.yml
- filename: visitelsewhere-com-health-api-openapi.yml
  format: yaml
  label: Elsewhere Health API
  slug: visitelsewhere-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-health-api-openapi.yml
- filename: visitelsewhere-com-map-api-openapi.yml
  format: yaml
  label: Elsewhere Map API
  slug: visitelsewhere-com-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-map-api-openapi.yml
- filename: visitelsewhere-com-metrics-api-openapi.yml
  format: yaml
  label: Elsewhere Metrics API
  slug: visitelsewhere-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-metrics-api-openapi.yml
- filename: visitelsewhere-com-observe-api-openapi.yml
  format: yaml
  label: Elsewhere Observe API
  slug: visitelsewhere-com-observe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-observe-api-openapi.yml
- filename: visitelsewhere-com-places-api-openapi.yml
  format: yaml
  label: Elsewhere Places API
  slug: visitelsewhere-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-places-api-openapi.yml
- filename: visitelsewhere-com-return-api-openapi.yml
  format: yaml
  label: Elsewhere Return API
  slug: visitelsewhere-com-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-return-api-openapi.yml
- filename: visitelsewhere-com-salon-api-openapi.yml
  format: yaml
  label: Elsewhere Salon API
  slug: visitelsewhere-com-salon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-salon-api-openapi.yml
- filename: visitelsewhere-com-schema-api-openapi.yml
  format: yaml
  label: Elsewhere Schema API
  slug: visitelsewhere-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-schema-api-openapi.yml
- filename: visitelsewhere-com-try-api-openapi.yml
  format: yaml
  label: Elsewhere Try API
  slug: visitelsewhere-com-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-try-api-openapi.yml
- filename: visitelsewhere-com-world-api-openapi.yml
  format: yaml
  label: Elsewhere World API
  slug: visitelsewhere-com-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visitelsewhere-com/openapi/visitelsewhere-com-world-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elsewhere Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/return
operation_count: 17
overview: 'Elsewhere exposes 17 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elsewhere
provider_slug: visitelsewhere-com
slug: visitelsewhere-com-agentic-access
source_filename: visitelsewhere-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/visitelsewhere-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 14\n    acting: 3\n  by_consequence:\n    read: 14\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/try/signal\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/map\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{id}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/salon\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/encounters\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experience\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/field\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/world\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guests\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/observe\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/act\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/return\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/artifacts/{id}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/visitelsewhere-com/agentic-access/visitelsewhere-com-agentic-access.yml
summary_line: 17 operations · 3 acting
tags:
- Artificial Intelligence
- Game
- Creative
- Narrative
- Platform
---
