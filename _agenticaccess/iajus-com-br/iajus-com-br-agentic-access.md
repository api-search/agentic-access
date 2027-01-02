---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: iajus-com-br-decision-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Decision API
  slug: iajus-com-br-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-decision-api-openapi.yml
- filename: iajus-com-br-legislacao-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Legislacao API
  slug: iajus-com-br-legislacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-legislacao-api-openapi.yml
- filename: iajus-com-br-search-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Search API
  slug: iajus-com-br-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-search-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IAJUS Direito Brasileiro Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'IAJUS Direito Brasileiro exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IAJUS Direito Brasileiro
provider_slug: iajus-com-br
slug: iajus-com-br-agentic-access
source_filename: iajus-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/iajus-com-br-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 1\n    connected: 3\n  by_consequence:\n    write: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /search/{modalidade}\n  method: post\n  operationId: busca_v1_search__modalidade__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decision/{entity_id}\n  method: get\n  operationId: decisao_v1_decision__entity_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decision/{entity_id}/ocorrencias\n  method: get\n  operationId: ocorrencias_v1_decision__entity_id__ocorrencias_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislacao\n  method: get\n  operationId: legislacao_v1_legislacao_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iajus-com-br/agentic-access/iajus-com-br-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Company
- LegalTech
- AI
- Brazil
- Law
---
