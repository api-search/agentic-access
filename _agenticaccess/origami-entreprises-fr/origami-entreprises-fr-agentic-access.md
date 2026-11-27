---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: origami-entreprises-fr-alertes-webhooks-api-openapi.yml
  format: yaml
  label: Origami Entreprises Alertes (webhooks) API
  slug: origami-entreprises-fr-alertes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-alertes-webhooks-api-openapi.yml
- filename: origami-entreprises-fr-dirigeant-api-openapi.yml
  format: yaml
  label: Origami Entreprises Dirigeant API
  slug: origami-entreprises-fr-dirigeant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-dirigeant-api-openapi.yml
- filename: origami-entreprises-fr-entreprise-api-openapi.yml
  format: yaml
  label: Origami Entreprises Entreprise API
  slug: origami-entreprises-fr-entreprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-entreprise-api-openapi.yml
- filename: origami-entreprises-fr-entreprises-api-openapi.yml
  format: yaml
  label: Origami Entreprises Entreprises API
  slug: origami-entreprises-fr-entreprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-entreprises-api-openapi.yml
- filename: origami-entreprises-fr-suggestions-api-openapi.yml
  format: yaml
  label: Origami Entreprises Suggestions API
  slug: origami-entreprises-fr-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-entreprises-fr/openapi/origami-entreprises-fr-suggestions-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Origami Entreprises Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Origami Entreprises exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Origami Entreprises
provider_slug: origami-entreprises-fr
slug: origami-entreprises-fr-agentic-access
source_filename: origami-entreprises-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/origami-entreprises-fr-openapi.yaml, openapi/origami-entreprises-fr.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/suggestions\n  method: get\n  operationId: getSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise\n  method: get\n  operationId: getEntreprise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/entreprise/cartographie\n  method: get\n  operationId: getCartographie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprises/adresse\n  method: get\n  operationId: getEntreprisesParAdresse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/donnees-actes\n  method: get\n  operationId: getEntrepriseDonneesActes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/documents\n  method: get\n  operationId: getEntrepriseDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/document\n  method: get\n\
  \  operationId: getEntrepriseDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dirigeant\n  method: get\n  operationId: getDirigeant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suggestions\n  method: get\n  operationId: getSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise\n  method: get\n  operationId: getEntreprise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/cartographie\n  method: get\n  operationId: getCartographie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprises/adresse\n  method: get\n  operationId: getEntreprisesParAdresse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/donnees-actes\n  method: get\n  operationId: getEntrepriseDonneesActes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/documents\n  method: get\n  operationId: getEntrepriseDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entreprise/document\n  method: get\n  operationId: getEntrepriseDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/dirigeant\n  method: get\n  operationId: getDirigeant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/origami-entreprises-fr/agentic-access/origami-entreprises-fr-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- Data
- French
- Business
---
