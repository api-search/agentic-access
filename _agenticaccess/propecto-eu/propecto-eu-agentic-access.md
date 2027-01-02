---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 22
api_specs:
- filename: propecto-eu-aides-api-openapi.yml
  format: yaml
  label: Propecto Aides API
  slug: propecto-eu-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-aides-api-openapi.yml
- filename: propecto-eu-documents-api-openapi.yml
  format: yaml
  label: Propecto Documents API
  slug: propecto-eu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-documents-api-openapi.yml
- filename: propecto-eu-march-s-publics-api-openapi.yml
  format: yaml
  label: Propecto Marchés publics API
  slug: propecto-eu-march-s-publics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-march-s-publics-api-openapi.yml
- filename: propecto-eu-marques-api-openapi.yml
  format: yaml
  label: Propecto Marques API
  slug: propecto-eu-marques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-marques-api-openapi.yml
- filename: propecto-eu-service-api-openapi.yml
  format: yaml
  label: Propecto Service API
  slug: propecto-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-service-api-openapi.yml
- filename: propecto-eu-soci-t-s-api-openapi.yml
  format: yaml
  label: Propecto Sociétés API
  slug: propecto-eu-soci-t-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-soci-t-s-api-openapi.yml
consequence_counts:
  read: 22
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Propecto Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Propecto exposes 23 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Propecto
provider_slug: propecto-eu
slug: propecto-eu-agentic-access
source_filename: propecto-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/prospecto-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 22\n    acting: 1\n  by_consequence:\n    read: 22\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: racine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: specificationOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi-v2.json\n  method: get\n  operationId:\
  \ specificationSwagger2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: documentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /moi\n  method: get\n  operationId: moi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes\n  method: get\n  operationId: societesSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/{siren}\n  method: get\n  operationId: societeAnalyse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /societes/{siren}/dirigeants\n  method: get\n  operationId: societeDirigeants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/{siren}/finances\n  method: get\n  operationId: societeFinances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/{siren}/positionnement\n  method: get\n  operationId: societePositionnement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/{identifiant}/resume\n  method: get\n  operationId: societeResume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/{identifiant}/badges\n  method: get\n  operationId:\
  \ societeBadges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/par-domaine\n  method: get\n  operationId: societesParDomaine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/recherche\n  method: get\n  operationId: societesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /societes/lot\n  method: post\n  operationId: societesLot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marches\n  method: get\n  operationId:\
  \ marchesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marches/{id}\n  method: get\n  operationId: marcheAvis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marches/{id}/documents\n  method: get\n  operationId: marcheDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: get\n  operationId: documentsListe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}\n  method: get\n  operationId: documentDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /documents/{id}/fichier\n  method: get\n  operationId: documentFichier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aides\n  method: get\n  operationId: aidesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marques\n  method: get\n  operationId: marquesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/propecto-eu/agentic-access/propecto-eu-agentic-access.yml
summary_line: 23 operations · 1 acting
tags:
- Business Intelligence
- Directory
- Market Data
- French
- B2B
---
