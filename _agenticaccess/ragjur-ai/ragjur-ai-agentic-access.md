---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 26
api_specs:
- filename: ragjur-ai-alertas-api-openapi.yml
  format: yaml
  label: RAGJur Alertas API
  slug: ragjur-ai-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-alertas-api-openapi.yml
- filename: ragjur-ai-busca-api-openapi.yml
  format: yaml
  label: RAGJur Busca API
  slug: ragjur-ai-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-busca-api-openapi.yml
- filename: ragjur-ai-classifica-o-api-openapi.yml
  format: yaml
  label: RAGJur Classificação API
  slug: ragjur-ai-classifica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-classifica-o-api-openapi.yml
- filename: ragjur-ai-djen-api-openapi.yml
  format: yaml
  label: RAGJur DJEN API
  slug: ragjur-ai-djen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-djen-api-openapi.yml
- filename: ragjur-ai-ia-api-openapi.yml
  format: yaml
  label: RAGJur IA API
  slug: ragjur-ai-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-ia-api-openapi.yml
- filename: ragjur-ai-jurimetria-api-openapi.yml
  format: yaml
  label: RAGJur Jurimetria API
  slug: ragjur-ai-jurimetria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-jurimetria-api-openapi.yml
- filename: ragjur-ai-sistema-api-openapi.yml
  format: yaml
  label: RAGJur Sistema API
  slug: ragjur-ai-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-sistema-api-openapi.yml
consequence_counts:
  read: 26
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RAGJur Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'RAGJur exposes 38 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RAGJur
provider_slug: ragjur-ai
slug: ragjur-ai-agentic-access
source_filename: ragjur-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/ragjur-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 26\n    acting: 12\n  by_consequence:\n    read: 26\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - ragjur:read\n- path: /api/v1/filtros\n  method: get\n  operationId: listarFiltros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/busca\n  method: get\n  operationId: buscarJurisprudencia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/documento\n  method: get\n  operationId: obterDocumento\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/similaridade\n  method: get\n  operationId: similaridadeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - ragjur:read\n- path: /api/v1/similaridade\n  method: post\n  operationId: similaridade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/clusters\n  method: get\n  operationId: clustersTematicos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/panorama\n  method: get\n  operationId: panorama\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/relator\n  method: get\n  operationId: perfilRelator\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/divergencia\n  method: get\n  operationId: divergenciaTurmas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/evolucao\n  method: get\n  operationId: evolucaoJurisprudencial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/mudanca\n  method: get\n  operationId: mudancaEntendimento\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/breakpoints\n  method: get\n  operationId: breakpoints\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/previsao\n  method: get\n  operationId: previsao\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/previsao-temporal\n  method: get\n  operationId: previsaoTemporal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/predicao\n  method: get\n  operationId: predicaoResultado\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/argumentos\n  method: get\n  operationId: argumentosDiferenciais\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/dna\n  method: get\n  operationId: dnaTurma\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/rigor\n  method: get\n  operationId: indiceRigor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/radar\n  method: get\n  operationId: radarIdeologico\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/taxa-reforma\n  method: get\n  operationId: taxaReforma\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/tempo-tramitacao\n  method: get\n  operationId: tempoTramitacao\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/estrategia-juiz\n  method: post\n  operationId: estrategiaJuiz\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/verificar-citacao\n  method: post\n  operationId: verificarCitacao\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/chat\n  method: post\n  operationId: chatJuridico\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/chat-estrategia\n  method: post\n  operationId: chatEstrategia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/gerar-peca\n  method: post\n  operationId: gerarPeca\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/batch-classify\n  method: post\n  operationId: batchClassify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/batch-classify/status\n  method: get\n  operationId: batchClassifyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/alertas\n  method: get\n  operationId: listarAlertas\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/alertas\n  method: post\n  operationId: criarAlerta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/alertas\n  method: delete\n  operationId: removerAlerta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/alertas/check\n  method: post\n  operationId: checarAlertas\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/djen\n  method: get\n  operationId: listarMonitoresDjen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n- path: /api/v1/djen\n  method: post\n  operationId: criarMonitorDjen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/djen\n  method: delete\n  operationId: removerMonitorDjen\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - ragjur:read\n- path: /api/v1/djen/publicacoes\n  method: get\n  operationId: listarPublicacoesDjen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - ragjur:read\n"
source_yaml_url: https://artifacts.apis.io/ragjur-ai/agentic-access/ragjur-ai-agentic-access.yml
summary_line: 38 operations · 12 acting
tags:
- Legal Tech
- Artificial Intelligence
- Search
- Brazil
- Jurimetria
---
