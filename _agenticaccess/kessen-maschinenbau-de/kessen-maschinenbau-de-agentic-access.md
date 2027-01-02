---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: kessen-maschinenbau-de-anfrage-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Anfrage API
  slug: kessen-maschinenbau-de-anfrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-anfrage-api-openapi.yml
- filename: kessen-maschinenbau-de-maschinen-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Maschinen API
  slug: kessen-maschinenbau-de-maschinen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-maschinen-api-openapi.yml
- filename: kessen-maschinenbau-de-profil-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Profil API
  slug: kessen-maschinenbau-de-profil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-profil-api-openapi.yml
- filename: kessen-maschinenbau-de-status-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Status API
  slug: kessen-maschinenbau-de-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kessen Maschinenbau Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/anfrage
operation_count: 4
overview: 'Kessen Maschinenbau exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kessen Maschinenbau
provider_slug: kessen-maschinenbau-de
slug: kessen-maschinenbau-de-agentic-access
source_filename: kessen-maschinenbau-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kessen-maschinenbau-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/profil\n  method: get\n  operationId: get_company_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maschinen\n  method: get\n  operationId: search_machines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/anfrage\n\
  \  method: post\n  operationId: send_inquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kessen-maschinenbau-de/agentic-access/kessen-maschinenbau-de-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Manufacturing
- Food Industry
- Machinery
- Engineering
- Custom Solutions
---
