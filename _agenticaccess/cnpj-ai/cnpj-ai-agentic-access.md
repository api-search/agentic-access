---
acting_count: 0
action_class_counts:
  connected: 36
api_specs:
- filename: cnpj-ai-cat-logo-api-openapi.yml
  format: yaml
  label: cnpj.ai Catálogo API
  slug: cnpj-ai-cat-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-cat-logo-api-openapi.yml
- filename: cnpj-ai-consulta-de-cnpj-api-openapi.yml
  format: yaml
  label: cnpj.ai Consulta de CNPJ API
  slug: cnpj-ai-consulta-de-cnpj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-consulta-de-cnpj-api-openapi.yml
- filename: cnpj-ai-empresas-api-openapi.yml
  format: yaml
  label: cnpj.ai Empresas API
  slug: cnpj-ai-empresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-empresas-api-openapi.yml
- filename: cnpj-ai-empresas-fontes-api-openapi.yml
  format: yaml
  label: cnpj.ai empresas — fontes API
  slug: cnpj-ai-empresas-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-empresas-fontes-api-openapi.yml
- filename: cnpj-ai-estabelecimentos-api-openapi.yml
  format: yaml
  label: cnpj.ai Estabelecimentos API
  slug: cnpj-ai-estabelecimentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-estabelecimentos-api-openapi.yml
- filename: cnpj-ai-estabelecimentos-fontes-api-openapi.yml
  format: yaml
  label: cnpj.ai estabelecimentos — fontes API
  slug: cnpj-ai-estabelecimentos-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-estabelecimentos-fontes-api-openapi.yml
consequence_counts:
  read: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: cnpj.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'cnpj.ai exposes 36 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: cnpj.ai
provider_slug: cnpj-ai
slug: cnpj-ai-agentic-access
source_filename: cnpj-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cnpj-ai-v1-openapi.yml, openapi/cnpj-ai-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 36\n  by_consequence:\n    read: 36\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cnpj/{cnpj}\n  method: get\n  operationId: consultar_v1_cnpj__cnpj__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/socios\n  method: get\n  operationId: empresas_socios_v2_v2_empresas__documento__socios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/estabelecimentos\n  method: get\n  operationId: empresas_estabelecimentos_v2_v2_empresas__documento__estabelecimentos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/basic\n  method: get\n  operationId: empresas_basic_v2_v2_empresas__documento__basic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/full\n  method: get\n  operationId: empresas_full_v2_v2_empresas__documento__full_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/pgfn\n  method: get\n  operationId: empresas_pgfn_v2_v2_empresas__documento__fontes_pgfn_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/ceis\n  method: get\n  operationId: empresas_ceis_v2_v2_empresas__documento__fontes_ceis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/cnep\n  method: get\n  operationId: empresas_cnep_v2_v2_empresas__documento__fontes_cnep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/cepim\n  method: get\n  operationId: empresas_cepim_v2_v2_empresas__documento__fontes_cepim_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/acordos_leniencia\n\
  \  method: get\n  operationId: empresas_acordos_leniencia_v2_v2_empresas__documento__fontes_acordos_leniencia_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/mte_empregadores\n  method: get\n  operationId: empresas_mte_empregadores_v2_v2_empresas__documento__fontes_mte_empregadores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/mte_ceac\n  method: get\n  operationId: empresas_mte_ceac_v2_v2_empresas__documento__fontes_mte_ceac_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/habilitacao_aduaneira\n  method: get\n  operationId: empresas_habilitacao_aduaneira_v2_v2_empresas__documento__fontes_habilitacao_aduaneira_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/ibama_autos\n  method: get\n  operationId: empresas_ibama_autos_v2_v2_empresas__documento__fontes_ibama_autos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/ibama_embargos\n  method: get\n  operationId: empresas_ibama_embargos_v2_v2_empresas__documento__fontes_ibama_embargos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/rntrc\n  method: get\n  operationId: empresas_rntrc_v2_v2_empresas__documento__fontes_rntrc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/pncp\n  method: get\n  operationId: empresas_pncp_v2_v2_empresas__documento__fontes_pncp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/pncp_orgao\n  method: get\n  operationId: empresas_pncp_orgao_v2_v2_empresas__documento__fontes_pncp_orgao_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/empresas/{documento}/fontes/bndes\n  method: get\n  operationId: empresas_bndes_v2_v2_empresas__documento__fontes_bndes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/basic\n  method: get\n  operationId: estabelecimentos_basic_v2_v2_estabelecimentos__documento__basic_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/full\n  method: get\n  operationId: estabelecimentos_full_v2_v2_estabelecimentos__documento__full_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/pgfn\n  method: get\n  operationId: estabelecimentos_pgfn_v2_v2_estabelecimentos__documento__fontes_pgfn_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/ceis\n  method: get\n  operationId: estabelecimentos_ceis_v2_v2_estabelecimentos__documento__fontes_ceis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/cnep\n  method: get\n  operationId: estabelecimentos_cnep_v2_v2_estabelecimentos__documento__fontes_cnep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/cepim\n  method: get\n  operationId: estabelecimentos_cepim_v2_v2_estabelecimentos__documento__fontes_cepim_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/acordos_leniencia\n  method: get\n  operationId: estabelecimentos_acordos_leniencia_v2_v2_estabelecimentos__documento__fontes_acordos_leniencia_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/estabelecimentos/{documento}/fontes/mte_empregadores\n  method: get\n  operationId: estabelecimentos_mte_empregadores_v2_v2_estabelecimentos__documento__fontes_mte_empregadores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/mte_ceac\n  method: get\n  operationId: estabelecimentos_mte_ceac_v2_v2_estabelecimentos__documento__fontes_mte_ceac_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/habilitacao_aduaneira\n  method: get\n  operationId: estabelecimentos_habilitacao_aduaneira_v2_v2_estabelecimentos__documento__fontes_habilitacao_aduaneira_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v2/estabelecimentos/{documento}/fontes/ibama_autos\n  method: get\n  operationId: estabelecimentos_ibama_autos_v2_v2_estabelecimentos__documento__fontes_ibama_autos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/ibama_embargos\n  method: get\n  operationId: estabelecimentos_ibama_embargos_v2_v2_estabelecimentos__documento__fontes_ibama_embargos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/rntrc\n  method: get\n  operationId: estabelecimentos_rntrc_v2_v2_estabelecimentos__documento__fontes_rntrc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/pncp\n\
  \  method: get\n  operationId: estabelecimentos_pncp_v2_v2_estabelecimentos__documento__fontes_pncp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/pncp_orgao\n  method: get\n  operationId: estabelecimentos_pncp_orgao_v2_v2_estabelecimentos__documento__fontes_pncp_orgao_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/estabelecimentos/{documento}/fontes/bndes\n  method: get\n  operationId: estabelecimentos_bndes_v2_v2_estabelecimentos__documento__fontes_bndes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/fontes\n  method: get\n  operationId: catalogo_fontes_v2_fontes_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cnpj-ai/agentic-access/cnpj-ai-agentic-access.yml
summary_line: 36 operations
tags:
- Company
- Company Data
- Brazil
- CNPJ
- Open Data
- Public Records
- Business Registry
- Compliance
- MCP
---
