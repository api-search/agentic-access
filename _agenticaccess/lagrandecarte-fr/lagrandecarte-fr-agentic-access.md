---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: lagrandecarte-fr-adresses-api-openapi.yml
  format: yaml
  label: La Grande Carte Adresses API
  slug: lagrandecarte-fr-adresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-adresses-api-openapi.yml
- filename: lagrandecarte-fr-communes-api-openapi.yml
  format: yaml
  label: La Grande Carte Communes API
  slug: lagrandecarte-fr-communes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-communes-api-openapi.yml
- filename: lagrandecarte-fr-departements-api-openapi.yml
  format: yaml
  label: La Grande Carte Départements API
  slug: lagrandecarte-fr-departements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-departements-api-openapi.yml
- filename: lagrandecarte-fr-parcelles-api-openapi.yml
  format: yaml
  label: La Grande Carte Parcelles API
  slug: lagrandecarte-fr-parcelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-parcelles-api-openapi.yml
- filename: lagrandecarte-fr-regions-api-openapi.yml
  format: yaml
  label: La Grande Carte Régions API
  slug: lagrandecarte-fr-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-regions-api-openapi.yml
- filename: lagrandecarte-fr-service-api-openapi.yml
  format: yaml
  label: La Grande Carte Service API
  slug: lagrandecarte-fr-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lagrandecarte-fr/openapi/lagrandecarte-fr-service-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: La Grande Carte Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'La Grande Carte exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: La Grande Carte
provider_slug: lagrandecarte-fr
slug: lagrandecarte-fr-agentic-access
source_filename: lagrandecarte-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regions/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/departements\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/departements/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/communes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/communes/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/adresses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/parcelles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/parcelles/{idu}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/parcelles/{idu}/enrichments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rapports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lagrandecarte-fr/agentic-access/lagrandecarte-fr-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Open Data
- France
- Geospatial
- Real Estate
- Environment
---
