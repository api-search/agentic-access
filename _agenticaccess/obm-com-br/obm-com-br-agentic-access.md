---
acting_count: 0
action_class_counts:
  connected: 42
api_specs:
- filename: obm-com-br-a-es-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Ações API
  slug: obm-com-br-a-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-a-es-api-openapi.yml
- filename: obm-com-br-bdrs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market BDRs API
  slug: obm-com-br-bdrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-bdrs-api-openapi.yml
- filename: obm-com-br-busca-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Busca API
  slug: obm-com-br-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-busca-api-openapi.yml
- filename: obm-com-br-conta-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Conta API
  slug: obm-com-br-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-conta-api-openapi.yml
- filename: obm-com-br-etfs-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market ETFs API
  slug: obm-com-br-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-etfs-api-openapi.yml
- filename: obm-com-br-fiis-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market FIIs API
  slug: obm-com-br-fiis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fiis-api-openapi.yml
- filename: obm-com-br-fontes-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fontes API
  slug: obm-com-br-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fontes-api-openapi.yml
- filename: obm-com-br-fundos-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Fundos API
  slug: obm-com-br-fundos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-fundos-api-openapi.yml
- filename: obm-com-br-ndices-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Índices API
  slug: obm-com-br-ndices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-ndices-api-openapi.yml
- filename: obm-com-br-renda-fixa-api-openapi.yml
  format: yaml
  label: OBM - Open Brazil Market Renda fixa API
  slug: obm-com-br-renda-fixa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obm-com-br/openapi/obm-com-br-renda-fixa-api-openapi.yml
consequence_counts:
  read: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OBM - Open Brazil Market Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'OBM - Open Brazil Market exposes 42 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OBM - Open Brazil Market
provider_slug: obm-com-br
slug: obm-com-br-agentic-access
source_filename: obm-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/obm-com-br-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 42\n  by_consequence:\n    read: 42\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: account_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indices\n  method: get\n  operationId: indices_list\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indices/{code}\n  method: get\n  operationId: indices_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indices/{code}/prices\n  method: get\n  operationId: indices_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indices/{code}/components\n  method: get\n  operationId: indices_components\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indices/{code}/movers\n  method: get\n  operationId: indices_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/equities\n  method: get\n  operationId: equities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}\n  method: get\n  operationId: equities_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}/prices\n  method: get\n  operationId: equities_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}/total-return\n  method: get\n  operationId: equities_total_return\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}/fundamentals\n  method:\
  \ get\n  operationId: equities_fundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}/corporate-events\n  method: get\n  operationId: equities_corporate_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equities/{ticker}/statements\n  method: get\n  operationId: equities_statements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bdrs\n  method: get\n  operationId: bdrs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bdrs/{ticker}\n  method: get\n  operationId: bdrs_detail\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bdrs/{ticker}/prices\n  method: get\n  operationId: bdrs_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis\n  method: get\n  operationId: fiis_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis/{ticker}\n  method: get\n  operationId: fiis_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis/{ticker}/prices\n  method: get\n  operationId: fiis_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis/{ticker}/distributions\n\
  \  method: get\n  operationId: fiis_distributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis/{ticker}/properties\n  method: get\n  operationId: fiis_properties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiis/{ticker}/reports\n  method: get\n  operationId: fiis_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/etfs\n  method: get\n  operationId: etfs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/etfs/{ticker}\n  method: get\n  operationId: etfs_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/etfs/{ticker}/prices\n  method: get\n  operationId: etfs_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/etfs/{ticker}/portfolio\n  method: get\n  operationId: etfs_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonds\n  method: get\n  operationId: bonds_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonds/{code}\n  method: get\n  operationId: bonds_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonds/{code}/events\n  method: get\n  operationId:\
  \ bonds_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonds/{code}/prices\n  method: get\n  operationId: bonds_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: sources_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds\n  method: get\n  operationId: funds_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/funds/ranking\n  method: get\n  operationId: funds_ranking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}\n  method: get\n  operationId: funds_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/nav\n  method: get\n  operationId: funds_nav\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/metrics\n  method: get\n  operationId: funds_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/monthly-returns\n  method: get\n  operationId: funds_monthly_returns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/classes\n  method: get\n  operationId: funds_classes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/classes/{class_cnpj}/series\n  method: get\n  operationId: funds_classes_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funds/{cnpj}/documents\n  method: get\n  operationId: funds_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/obm-com-br/agentic-access/obm-com-br-agentic-access.yml
summary_line: 42 operations
tags:
- Company
- Finance
- Data
- Brazil
---
