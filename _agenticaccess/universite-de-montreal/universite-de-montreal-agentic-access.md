---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: universite-de-montreal-identifiants-api-openapi.yml
  format: yaml
  label: Université de Montréal Identifiants API
  slug: universite-de-montreal-identifiants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universite-de-montreal/openapi/universite-de-montreal-identifiants-api-openapi.yml
- filename: universite-de-montreal-informations-api-openapi.yml
  format: yaml
  label: Université de Montréal Informations API
  slug: universite-de-montreal-informations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universite-de-montreal/openapi/universite-de-montreal-informations-api-openapi.yml
- filename: universite-de-montreal-recherche-api-openapi.yml
  format: yaml
  label: Université de Montréal Recherche API
  slug: universite-de-montreal-recherche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universite-de-montreal/openapi/universite-de-montreal-recherche-api-openapi.yml
- filename: universite-de-montreal-ressources-api-openapi.yml
  format: yaml
  label: Université de Montréal Ressources API
  slug: universite-de-montreal-ressources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universite-de-montreal/openapi/universite-de-montreal-ressources-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Université de Montréal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Université de Montréal exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Université de Montréal
provider_slug: universite-de-montreal
slug: universite-de-montreal-agentic-access
source_filename: universite-de-montreal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/universite-de-montreal-identifiants-api-openapi.yml, openapi/universite-de-montreal-informations-api-openapi.yml,\n  openapi/universite-de-montreal-recherche-api-openapi.yml, openapi/universite-de-montreal-ressources-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /id/individu\n  method: get\n  operationId: findIndividuIdentifiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /id/uniterech\n  method: get\n  operationId: findUniteRechercheIdentifiers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idext/individu\n  method: get\n  operationId: findIndividuIdentifiersExtended\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/individu\n  method: get\n  operationId: getIndividu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info/uniterech\n  method: get\n  operationId: getUniteRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recherche/professeur/select\n  method: get\n  operationId: searchProfesseurs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /recherche/uniterech/select\n  method: get\n  operationId: searchUnitesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recherche/expertmedia/select\n  method: get\n  operationId: searchExpertsMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/faculte\n  method: get\n  operationId: listFacultes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/departement\n  method: get\n  operationId: listDepartements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/uniteadmin\n  method:\
  \ get\n  operationId: listUnitesAdministratives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/fonction\n  method: get\n  operationId: listFonctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/programme\n  method: get\n  operationId: listProgrammes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/domaineetude\n  method: get\n  operationId: listDomainesEtude\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/discipline\n  method: get\n  operationId: listDisciplines\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/typeuniterech\n  method: get\n  operationId: listTypesUniteRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/langue\n  method: get\n  operationId: listLangues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ressource/expertiserech\n  method: get\n  operationId: listExpertisesRecherche\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/universite-de-montreal/agentic-access/universite-de-montreal-agentic-access.yml
summary_line: 18 operations
tags:
- University
- Higher Education
- Education
- Canada
- Québec
- French Language
- U15
- Public Research University
- Research
- Research Data
- Research Expertise
- Identity Federation
- Institutional Repository
- Library
- Open Access
- OAI-PMH
- Shibboleth
- SAML
---
