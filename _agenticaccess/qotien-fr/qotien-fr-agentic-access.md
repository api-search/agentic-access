---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 1
api_specs:
- filename: qotien-fr-d-couverte-api-openapi.yml
  format: yaml
  label: Qotien Découverte API
  slug: qotien-fr-d-couverte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-d-couverte-api-openapi.yml
- filename: qotien-fr-fiscal-api-openapi.yml
  format: yaml
  label: Qotien Fiscal API
  slug: qotien-fr-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-fiscal-api-openapi.yml
- filename: qotien-fr-qotien-api-openapi.yml
  format: yaml
  label: Qotien Qotien API
  slug: qotien-fr-qotien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-qotien-api-openapi.yml
- filename: qotien-fr-referentiel-api-openapi.yml
  format: yaml
  label: Qotien Referentiel API
  slug: qotien-fr-referentiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-referentiel-api-openapi.yml
- filename: qotien-fr-retraite-api-openapi.yml
  format: yaml
  label: Qotien Retraite API
  slug: qotien-fr-retraite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-retraite-api-openapi.yml
- filename: qotien-fr-simulateurs-api-openapi.yml
  format: yaml
  label: Qotien Simulateurs API
  slug: qotien-fr-simulateurs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotien-fr/openapi/qotien-fr-simulateurs-api-openapi.yml
consequence_counts:
  read: 1
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Qotien Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Qotien exposes 40 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 39 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Qotien
provider_slug: qotien-fr
slug: qotien-fr-agentic-access
source_filename: qotien-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/qotien-fr-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 39\n    connected: 1\n  by_consequence:\n    write: 39\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/fiscal/v1/calc/impot_revenu\n  method: post\n  operationId: calc_impot_revenu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/tmi\n  method: post\n  operationId: calc_tmi\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/cehr\n  method: post\n  operationId: calc_cehr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/prelevements_sociaux\n  method: post\n  operationId: calc_prelevements_sociaux\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/surtaxe_pv_immobiliere\n\
  \  method: post\n  operationId: calc_surtaxe_pv_immobiliere\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/plus_value_immobiliere\n  method: post\n  operationId: calc_plus_value_immobiliere\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/per_plafond\n  method: post\n  operationId: calc_per_plafond\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/ifi\n  method: post\n  operationId: calc_ifi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/foncier_regime\n  method: post\n  operationId: calc_foncier_regime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/lmnp_regime\n  method: post\n  operationId: calc_lmnp_regime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/succession\n  method: post\n  operationId: calc_succession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/cdhr\n  method: post\n  operationId: calc_cdhr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/per_gain\n  method: post\n  operationId: calc_per_gain\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/niches_plafond\n  method: post\n  operationId: calc_niches_plafond\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/flat_tax_vs_bareme\n  method: post\n  operationId: calc_flat_tax_vs_bareme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/fiscal/v1/calc/jeanbrun\n  method: post\n  operationId: calc_jeanbrun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/ps_pension\n  method: post\n  operationId: calc_ps_pension\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/estimation\n  method: post\n  operationId: calc_estimation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/pension_regime\n  method: post\n  operationId: calc_pension_regime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/pension_annuites\n  method: post\n  operationId: calc_pension_annuites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/pension_totale\n  method: post\n  operationId: calc_pension_totale\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/regimes\n  method: post\n  operationId: calc_regimes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/optimisation\n  method: post\n  operationId: calc_optimisation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/rachat\n  method: post\n  operationId:\
  \ calc_rachat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/surcote_parentale\n  method: post\n  operationId: calc_surcote_parentale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/progressive\n  method: post\n  operationId: calc_progressive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/valeur\n  method: post\n  operationId: calc_valeur\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/recherche\n  method: post\n  operationId: calc_recherche\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/versions\n  method: post\n  operationId: calc_versions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/scpi\n  method: post\n  operationId: calc_scpi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/scpi_credit\n  method: post\n  operationId: calc_scpi_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/demembrement_scpi\n  method: post\n  operationId: calc_demembrement_scpi\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/apport_credit\n  method: post\n  operationId: calc_apport_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/rentabilite_reelle\n  method: post\n  operationId: calc_rentabilite_reelle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/girardin\n\
  \  method: post\n  operationId: calc_girardin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/rente_viagere\n  method: post\n  operationId: calc_rente_viagere\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/private_equity\n  method: post\n  operationId: calc_private_equity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/calc/capacites\n  method: post\n  operationId: calc_capacites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fiscal/v1/manifest\n  method: get\n  operationId: manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fiscal/v1/essai\n  method: post\n  operationId: essai\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/qotien-fr/agentic-access/qotien-fr-agentic-access.yml
summary_line: 40 operations · 39 acting
tags:
- Finance
- Software-as-a-Service
- CGP
- Investment
- Retirement
---
