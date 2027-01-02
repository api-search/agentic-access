---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 31
api_specs:
- filename: normato-io-account-api-openapi.yml
  format: yaml
  label: Normato Account API
  slug: normato-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-account-api-openapi.yml
- filename: normato-io-billing-api-openapi.yml
  format: yaml
  label: Normato Billing API
  slug: normato-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-billing-api-openapi.yml
- filename: normato-io-catalog-api-openapi.yml
  format: yaml
  label: Normato Catalog API
  slug: normato-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-catalog-api-openapi.yml
- filename: normato-io-econ-api-openapi.yml
  format: yaml
  label: Normato Econ API
  slug: normato-io-econ-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-econ-api-openapi.yml
- filename: normato-io-fiscal-api-openapi.yml
  format: yaml
  label: Normato Fiscal API
  slug: normato-io-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-fiscal-api-openapi.yml
- filename: normato-io-geo-api-openapi.yml
  format: yaml
  label: Normato Geo API
  slug: normato-io-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-geo-api-openapi.yml
- filename: normato-io-leis-api-openapi.yml
  format: yaml
  label: Normato Leis API
  slug: normato-io-leis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-leis-api-openapi.yml
- filename: normato-io-mcp-api-openapi.yml
  format: yaml
  label: Normato MCP API
  slug: normato-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-mcp-api-openapi.yml
- filename: normato-io-mercado-api-openapi.yml
  format: yaml
  label: Normato Mercado API
  slug: normato-io-mercado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-mercado-api-openapi.yml
- filename: normato-io-pj-api-openapi.yml
  format: yaml
  label: Normato Pj API
  slug: normato-io-pj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-pj-api-openapi.yml
- filename: normato-io-privacidade-api-openapi.yml
  format: yaml
  label: Normato Privacidade API
  slug: normato-io-privacidade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-privacidade-api-openapi.yml
- filename: normato-io-radar-api-openapi.yml
  format: yaml
  label: Normato Radar API
  slug: normato-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-radar-api-openapi.yml
- filename: normato-io-sandbox-api-openapi.yml
  format: yaml
  label: Normato Sandbox API
  slug: normato-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-sandbox-api-openapi.yml
- filename: normato-io-support-api-openapi.yml
  format: yaml
  label: Normato Support API
  slug: normato-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-support-api-openapi.yml
- filename: normato-io-sync-api-openapi.yml
  format: yaml
  label: Normato Sync API
  slug: normato-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normato-io/openapi/normato-io-sync-api-openapi.yml
consequence_counts:
  read: 31
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Normato Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 59
overview: 'Normato exposes 59 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read and 28 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Normato
provider_slug: normato-io
slug: normato-io-agentic-access
source_filename: normato-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/normato-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    acting: 28\n    connected: 31\n  by_consequence:\n    write: 28\n    read: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcp_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/csrf\n  method: get\n  operationId: v1_account_csrf_retrieve\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/keys\n  method: get\n  operationId: v1_account_keys_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/keys\n  method: post\n  operationId: v1_account_keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/keys/{key_id}\n  method: delete\n  operationId: v1_account_keys_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/login\n  method: post\n  operationId: v1_account_login_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/logout\n  method: post\n  operationId: v1_account_logout_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/promo/claim\n  method: post\n  operationId: v1_account_promo_claim_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/register\n  method: post\n  operationId: v1_account_register_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/topups/pix\n  method: post\n  operationId: v1_account_topups_pix_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/verify-email\n  method: post\n  operationId: v1_account_verify_email_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/wallet\n  method: get\n  operationId: v1_account_wallet_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/wallet\n  method: patch\n  operationId: v1_account_wallet_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/webhooks\n  method: get\n  operationId: v1_account_webhooks_retrieve\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/webhooks\n  method: post\n  operationId: v1_account_webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/webhooks/{endpoint_id}\n  method: delete\n  operationId: v1_account_webhooks_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/topups/agent\n  method: post\n  operationId: v1_billing_topups_agent_create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/topups/agent/{order_id}\n  method: get\n  operationId: v1_billing_topups_agent_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/webhooks/efi\n  method: post\n  operationId: v1_billing_webhooks_efi_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog/coverage\n  method: get\n  operationId: v1_catalog_coverage_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/datasets\n  method: get\n  operationId: v1_catalog_datasets_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/econ/caged/municipios\n  method: get\n  operationId: v1_econ_caged_municipios_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiscal/cnaes\n  method: get\n  operationId: v1_fiscal_cnaes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiscal/ncm/buscar\n  method: get\n  operationId: v1_fiscal_ncm_buscar_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/fiscal/ncms\n  method: get\n  operationId: v1_fiscal_ncms_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fiscal/reforma/classificar-lote\n  method: post\n  operationId: v1_fiscal_reforma_classificar_lote_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fiscal/reforma/simular\n  method: post\n  operationId: v1_fiscal_reforma_simular_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/fiscal/simples/calcular\n  method: post\n  operationId: v1_fiscal_simples_calcular_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fiscal/versao\n  method: get\n  operationId: v1_fiscal_versao_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/cep/{cep}\n  method: get\n  operationId: v1_geo_cep_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/cep/lote\n  method: post\n  operationId: v1_geo_cep_lote_create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/geo/demografia/bairros\n  method: get\n  operationId: v1_geo_demografia_bairros_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/demografia/setores\n  method: get\n  operationId: v1_geo_demografia_setores_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/google/geocode\n  method: post\n  operationId: v1_geo_google_geocode_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/geo/mapas/exportar\n  method: post\n  operationId: v1_geo_mapas_exportar_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/geo/mapas/malha/{uf}\n  method: get\n  operationId: v1_geo_mapas_malha_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/mapas/malha/{uf}/municipios\n  method: get\n  operationId: v1_geo_mapas_malha_municipios_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/mapas/malha/brasil\n  method: get\n \
  \ operationId: v1_geo_mapas_malha_brasil_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/mercado/concorrentes\n  method: get\n  operationId: v1_geo_mercado_concorrentes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/raio\n  method: get\n  operationId: v1_geo_raio_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/raio/mercado\n  method: get\n  operationId: v1_geo_raio_mercado_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leis/buscar\n  method: get\n  operationId: v1_leis_buscar_retrieve\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leis/conferir-contrato\n  method: post\n  operationId: v1_leis_conferir_contrato_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leis/cruzar-perfil\n  method: post\n  operationId: v1_leis_cruzar_perfil_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leis/pncp/cruzar-fornecedor\n  method: post\n  operationId: v1_leis_pncp_cruzar_fornecedor_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leis/pncp/licitacoes\n  method: get\n  operationId: v1_leis_pncp_licitacoes_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mercado/clima\n  method: get\n  operationId: v1_mercado_clima_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mercado/indicadores\n  method: get\n  operationId: v1_mercado_indicadores_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mercado/series\n\
  \  method: get\n  operationId: v1_mercado_series_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pj/{cnpj}\n  method: get\n  operationId: v1_pj_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pj/carteira\n  method: post\n  operationId: v1_pj_carteira_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pj/carteira/diff\n  method: get\n  operationId: v1_pj_carteira_diff_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/privacidade/remover\n  method: post\n  operationId: v1_privacidade_remover_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/radar/kyb/{cnpj}\n  method: get\n  operationId: v1_radar_kyb_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/radar/kyb/lote\n  method: post\n  operationId: v1_radar_kyb_lote_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/ping\n  method:\
  \ get\n  operationId: v1_sandbox_ping_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/support/tickets\n  method: post\n  operationId: v1_support_tickets_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/support/triage\n  method: post\n  operationId: v1_support_triage_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sync/manifests/{dataset}\n  method: get\n  operationId: v1_sync_manifests_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/normato-io/agentic-access/normato-io-agentic-access.yml
summary_line: 59 operations · 28 acting
tags:
- Company
- Brazil
- Public Data
- Company Data
- KYB
- Tax
- Compliance
- Geolocation
- MCP
- Government Data
---
