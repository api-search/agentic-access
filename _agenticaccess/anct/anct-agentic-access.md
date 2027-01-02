---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 22
api_specs:
- filename: anct-aides-api-openapi.yml
  format: yaml
  label: ANCT Aides API
  slug: anct-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-aides-api-openapi.yml
- filename: anct-connexion-api-openapi.yml
  format: yaml
  label: ANCT Connexion API
  slug: anct-connexion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-connexion-api-openapi.yml
- filename: anct-mots-cl-s-obsolete-api-openapi.yml
  format: yaml
  label: ANCT Mots clés (obsolete) API
  slug: anct-mots-cl-s-obsolete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-mots-cl-s-obsolete-api-openapi.yml
- filename: anct-p-rim-tres-api-openapi.yml
  format: yaml
  label: ANCT Périmètres API
  slug: anct-p-rim-tres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-p-rim-tres-api-openapi.yml
- filename: anct-porteurs-d-aides-api-openapi.yml
  format: yaml
  label: ANCT Porteurs d'aides API
  slug: anct-porteurs-d-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-porteurs-d-aides-api-openapi.yml
- filename: anct-programmes-d-aide-api-openapi.yml
  format: yaml
  label: ANCT Programmes d'aide API
  slug: anct-programmes-d-aide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-programmes-d-aide-api-openapi.yml
- filename: anct-th-matiques-api-openapi.yml
  format: yaml
  label: ANCT Thématiques API
  slug: anct-th-matiques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-th-matiques-api-openapi.yml
- filename: anct-types-de-projet-api-openapi.yml
  format: yaml
  label: ANCT Types de projet API
  slug: anct-types-de-projet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anct/openapi/anct-types-de-projet-api-openapi.yml
consequence_counts:
  read: 22
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ANCT Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'ANCT exposes 23 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ANCT
provider_slug: anct
slug: anct-agentic-access
source_filename: anct-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/anct-aides-territoires-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 22\n    acting: 1\n  by_consequence:\n    read: 22\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/aids/\n  method: get\n  operationId: api_aids_published\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/all/\n  method: get\n  operationId: api_aids_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/audiences/\n\
  \  method: get\n  operationId: api_aidsaudiences_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/by-id/{id}/\n  method: get\n  operationId: api_aid_get_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/destinations/\n  method: get\n  operationId: api_aidsdestinations_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/recurrences/\n  method: get\n  operationId: api_aidsrecurrences_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/steps/\n  method: get\n  operationId: api_aidssteps_get_collection\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/types/\n  method: get\n  operationId: api_aidstypes_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aids/{slug}/\n  method: get\n  operationId: api_aid_get_by_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/connexion/\n  method: post\n  operationId: security_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/synonymlists/\n  method: get\n  operationId:\
  \ api_synonymlists_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/synonymlists/classic-list/\n  method: get\n  operationId: keywordsynonymlist:list_classic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/backer-groups/\n  method: get\n  operationId: api_backer-groups_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/backers/\n  method: get\n  operationId: api_backers_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/programs/\n  method: get\n  operationId: api_programs_get_collection\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/perimeters/\n  method: get\n  operationId: api_perimeters_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/perimeters/data/\n  method: get\n  operationId: perimeter_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/perimeters/scales/\n  method: get\n  operationId: perimeter_scales_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/perimeters/{id}/\n  method: get\n  operationId: api_perimeters_id_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/categories/\n  method: get\n  operationId: api_categories_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/themes/\n  method: get\n  operationId: api_themes_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/project-reference-categories/\n  method: get\n  operationId: api_project-reference-categories_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/project-references/\n  method: get\n  operationId: api_project-references_get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n"
source_yaml_url: https://artifacts.apis.io/anct/agentic-access/anct-agentic-access.yml
summary_line: 23 operations · 1 acting
tags:
- Company
- Government
- France
- Public Sector
- Local Government
- Grants
- Open Data
---
