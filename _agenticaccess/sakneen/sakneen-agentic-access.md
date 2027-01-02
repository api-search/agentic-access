---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: sakneen-compounds-api-openapi.yml
  format: yaml
  label: Sakneen Compounds API
  slug: sakneen-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-compounds-api-openapi.yml
- filename: sakneen-health-api-openapi.yml
  format: yaml
  label: Sakneen Health API
  slug: sakneen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-health-api-openapi.yml
- filename: sakneen-leads-api-openapi.yml
  format: yaml
  label: Sakneen Leads API
  slug: sakneen-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-leads-api-openapi.yml
- filename: sakneen-reservations-api-openapi.yml
  format: yaml
  label: Sakneen Reservations API
  slug: sakneen-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-reservations-api-openapi.yml
- filename: sakneen-units-api-openapi.yml
  format: yaml
  label: Sakneen Units API
  slug: sakneen-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-units-api-openapi.yml
consequence_counts:
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sakneen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Sakneen exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sakneen
provider_slug: sakneen
slug: sakneen-agentic-access
source_filename: sakneen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/sakneen-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /external/apis/v1.0/healthz\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/apis/v1.0/leads\n  method: post\n  operationId: upsertLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/units\n  method: post\n  operationId: createUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/units/export/all\n  method: get\n  operationId: exportUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/apis/v1.0/units/{recordSystemId}/annexes\n  method: patch\n  operationId: uploadUnitAnnexes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/units/{recordSystemId}\n  method: delete\n  operationId: deleteUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/compounds\n  method: get\n  operationId: getCompounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/apis/v1.0/compounds/{slug}/units\n  method: get\n  operationId: getCompoundUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/apis/v1.0/reservations\n  method: post\n  operationId: createOrUpdateReservation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/reservations/webhook\n  method: post\n  operationId: reservationsWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external/apis/v1.0/leads/{recordSystemId}\n  method: get\n  operationId: getLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /external/apis/v1.0/leads/{recordSystemId}\n  method: delete\n  operationId: deleteLead\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sakneen/agentic-access/sakneen-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Company
- Real Estate
- PropTech
- Property Developers
- Brokerages
- Inventory
- Leads
- Reservations
- Webhook
- MCP
---
