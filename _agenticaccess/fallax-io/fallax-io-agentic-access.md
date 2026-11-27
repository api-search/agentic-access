---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: fallax-io-campaigns-api-openapi.yml
  format: yaml
  label: Fallax Campaigns API
  slug: fallax-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-campaigns-api-openapi.yml
- filename: fallax-io-events-api-openapi.yml
  format: yaml
  label: Fallax Events API
  slug: fallax-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-events-api-openapi.yml
- filename: fallax-io-me-api-openapi.yml
  format: yaml
  label: Fallax Me API
  slug: fallax-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-me-api-openapi.yml
- filename: fallax-io-people-api-openapi.yml
  format: yaml
  label: Fallax People API
  slug: fallax-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-people-api-openapi.yml
- filename: fallax-io-reports-api-openapi.yml
  format: yaml
  label: Fallax Reports API
  slug: fallax-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-reports-api-openapi.yml
- filename: fallax-io-summary-api-openapi.yml
  format: yaml
  label: Fallax Summary API
  slug: fallax-io-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fallax-io/openapi/fallax-io-summary-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fallax Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Fallax exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fallax
provider_slug: fallax-io
slug: fallax-io-agentic-access
source_filename: fallax-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fallax-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /summary\n  method: get\n  operationId: getSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: post\n  operationId:\
  \ upsertPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{id}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}\n  method: patch\n  operationId: updatePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fallax-io/agentic-access/fallax-io-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Security
- Awareness
- Phishing
- Compliance
- Software-as-a-Service
- Company
---
