---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 29
api_specs:
- filename: conta-azul-categorias-api-openapi.yml
  format: yaml
  label: Conta Azul Categorias API
  slug: conta-azul-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-categorias-api-openapi.yml
- filename: conta-azul-centro-de-custo-api-openapi.yml
  format: yaml
  label: Conta Azul Centro De Custo API
  slug: conta-azul-centro-de-custo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-centro-de-custo-api-openapi.yml
- filename: conta-azul-conta-financeira-api-openapi.yml
  format: yaml
  label: Conta Azul Conta Financeira API
  slug: conta-azul-conta-financeira-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-conta-financeira-api-openapi.yml
- filename: conta-azul-contratos-api-openapi.yml
  format: yaml
  label: Conta Azul Contratos API
  slug: conta-azul-contratos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-contratos-api-openapi.yml
- filename: conta-azul-financeiro-api-openapi.yml
  format: yaml
  label: Conta Azul Financeiro API
  slug: conta-azul-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-financeiro-api-openapi.yml
- filename: conta-azul-orcamentos-api-openapi.yml
  format: yaml
  label: Conta Azul Orcamentos API
  slug: conta-azul-orcamentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-orcamentos-api-openapi.yml
- filename: conta-azul-produto-api-openapi.yml
  format: yaml
  label: Conta Azul Produto API
  slug: conta-azul-produto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-produto-api-openapi.yml
- filename: conta-azul-protocolo-api-openapi.yml
  format: yaml
  label: Conta Azul Protocolo API
  slug: conta-azul-protocolo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-protocolo-api-openapi.yml
- filename: conta-azul-venda-api-openapi.yml
  format: yaml
  label: Conta Azul Venda API
  slug: conta-azul-venda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conta-azul/openapi/conta-azul-venda-api-openapi.yml
consequence_counts:
  read: 29
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Conta Azul Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 49
overview: 'Conta Azul exposes 49 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Conta Azul
provider_slug: conta-azul
slug: conta-azul-agentic-access
source_filename: conta-azul-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/conta-azul-categorias-api-openapi.yml, openapi/conta-azul-centro-de-custo-api-openapi.yml,\n  openapi/conta-azul-conta-financeira-api-openapi.yml, openapi/conta-azul-contratos-api-openapi.yml,\n  openapi/conta-azul-financeiro-api-openapi.yml, openapi/conta-azul-orcamentos-api-openapi.yml,\n  openapi/conta-azul-produto-api-openapi.yml, openapi/conta-azul-protocolo-api-openapi.yml,\n  openapi/conta-azul-venda-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 29\n    acting: 20\n  by_consequence:\n    read: 29\n    write: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/categorias\n  method: get\n  operationId: searchCategories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categorias/configuracao-padrao\n  method: get\n  operationId: getDefaultCategoryConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/centro-de-custo\n  method: get\n  operationId: searchCostCenters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/centro-de-custo\n  method: post\n  operationId: createCostCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conta-financeira\n\
  \  method: get\n  operationId: searchFinancialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conta-financeira/{id_conta_financeira}/saldo-atual\n  method: get\n  operationId: searchBalanceByFinancialAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contratos\n  method: get\n  operationId: listarContratos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contratos\n  method: post\n  operationId: criarContrato\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v1/contratos/proximo-numero\n  method: get\n  operationId: obterProximoNumeroContrato\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contratos/{id}\n  method: get\n  operationId: obterContratoPorID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contratos/{id}\n  method: delete\n  operationId: removerContrato\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contratos/{id}/encerrar\n  method: post\n  operationId: encerrarContrato\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/parcelas/{parcela_id}/baixa\n  method: post\n  operationId: criarBaixa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/parcelas/{parcela_id}/baixa\n  method: get\n  operationId: listarBaixas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/parcelas/baixa/{baixa_id}\n  method: patch\n  operationId: atualizarBaixa\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/parcelas/baixa/{baixa_id}\n  method: delete\n  operationId: deletarBaixa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/parcelas/baixa/{baixa_id}\n  method: get\n  operationId: buscarBaixa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/contas-a-receber/cobranca/{id_cobranca}\n  method:\
  \ get\n  operationId: buscarCobrancaPorId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/contas-a-receber/cobranca/{id_cobranca}\n  method: delete\n  operationId: deletarCobrancaPorId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/contas-a-receber/gerar-cobranca\n  method: post\n  operationId: criarCobranca\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/financeiro/eventos-financeiros/{id_evento}/parcelas\n  method: get\n  operationId: getInstallmentsByEventId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/categorias-dre\n  method: get\n  operationId: searchDreCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/transferencias\n  method: get\n  operationId: searchAccountingExportTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/contas-a-receber\n  method: post\n  operationId: createReceivableFinancialEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/contas-a-receber/buscar\n  method: get\n  operationId: searchInstallmentsToReceiveByFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/contas-a-pagar\n  method: post\n  operationId: createPayableFinancialEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/contas-a-pagar/buscar\n  method: get\n  operationId: searchInstallmentsToPayByFilter\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/parcelas/{id}\n  method: get\n  operationId: getInstallmentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financeiro/eventos-financeiros/parcelas/{id}\n  method: patch\n  operationId: updateInstallment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/financeiro/eventos-financeiros/alteracoes\n  method: get\n  operationId: getAlteredFinancialEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/financeiro/eventos-financeiros/saldo-inicial\n  method: get\n  operationId: getInitialBalancesOfFinancialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orcamentos\n  method: get\n  operationId: listarOrcamentosPorFiltros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orcamentos\n  method: post\n  operationId: criarOrcamento\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orcamentos\n  method: delete\n  operationId: excluirOrcamentosEmLote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orcamentos/{id}\n  method: get\n  operationId: obterOrcamentoPorID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/produto/busca\n  method: get\n  operationId: getProductsByFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/produto\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/produto/{id}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/produto/desativar\n  method: post\n  operationId: deactivateProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/protocolo/{id}\n  method: get\n  operationId: buscarProtocoloPorId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda/vendedores\n  method: get\n  operationId: listVendedores\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda/{id}\n  method: get\n  operationId: getVendaById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda/{id}\n  method: put\n  operationId: editSale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/venda/busca\n  method: get\n  operationId: searchVendas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda\n  method: post\n  operationId: createVenda\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/venda/{id}/imprimir\n  method: get\n  operationId: printVendaPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda/exclusao-lote\n  method: post\n  operationId: deleteVendasBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/venda/{id_venda}/itens\n  method: get\n  operationId: getVendaItens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venda/proximo-numero\n  method: get\n  operationId: getNextVendaNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/conta-azul/agentic-access/conta-azul-agentic-access.yml
summary_line: 49 operations · 20 acting
tags:
- Company
- Fintech
- Accounting
- ERP
- Brazil
- Small Business
- Financial Management
- Invoicing
- Payments
---
