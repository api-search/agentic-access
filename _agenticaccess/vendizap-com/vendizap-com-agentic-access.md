---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 19
api_specs:
- filename: vendizap-com-categorias-api-openapi.yml
  format: yaml
  label: Vendizap Categorias API
  slug: vendizap-com-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-categorias-api-openapi.yml
- filename: vendizap-com-descontos-progressivos-api-openapi.yml
  format: yaml
  label: Vendizap Descontos Progressivos API
  slug: vendizap-com-descontos-progressivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-descontos-progressivos-api-openapi.yml
- filename: vendizap-com-estoque-api-openapi.yml
  format: yaml
  label: Vendizap Estoque API
  slug: vendizap-com-estoque-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-estoque-api-openapi.yml
- filename: vendizap-com-pedidos-api-openapi.yml
  format: yaml
  label: Vendizap Pedidos API
  slug: vendizap-com-pedidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-pedidos-api-openapi.yml
- filename: vendizap-com-produto-combinacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Combinações API
  slug: vendizap-com-produto-combinacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-combinacoes-api-openapi.yml
- filename: vendizap-com-produto-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variações API
  slug: vendizap-com-produto-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variacoes-api-openapi.yml
- filename: vendizap-com-produto-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variáveis API
  slug: vendizap-com-produto-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variaveis-api-openapi.yml
- filename: vendizap-com-produtos-api-openapi.yml
  format: yaml
  label: Vendizap Produtos API
  slug: vendizap-com-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produtos-api-openapi.yml
- filename: vendizap-com-usuario-api-openapi.yml
  format: yaml
  label: Vendizap Usuário API
  slug: vendizap-com-usuario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-usuario-api-openapi.yml
- filename: vendizap-com-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Variações API
  slug: vendizap-com-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variacoes-api-openapi.yml
- filename: vendizap-com-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Variáveis API
  slug: vendizap-com-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variaveis-api-openapi.yml
consequence_counts:
  physical: 2
  read: 19
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vendizap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /pedidos/{pedidoId}/nota
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /pedidos/{pedidoId}/status
operation_count: 45
overview: 'Vendizap exposes 45 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 24 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vendizap
provider_slug: vendizap-com
slug: vendizap-com-agentic-access
source_filename: vendizap-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vendizap-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    acting: 26\n    connected: 19\n  by_consequence:\n    write: 24\n    read: 19\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /categorias\n  method: post\n  operationId: create_category\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categorias\n  method: get\n  operationId: list_categories\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categorias/{categoriaId}\n  method: put\n  operationId: update_category\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categorias/{categoriaId}\n  method: get\n  operationId: get_category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variacoes\n  method: post\n  operationId: create_variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /variacoes\n  method: get\n  operationId: list_variations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variacoes/{variacaoId}\n  method: put\n  operationId: update_variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variacoes/{variacaoId}\n  method: patch\n  operationId: update_variation_partial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variacoes/{variacaoId}\n\
  \  method: get\n  operationId: get_variation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variaveis/{variacaoId}\n  method: post\n  operationId: create_variation_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variaveis/{variacaoId}\n  method: get\n  operationId: list_variation_values\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /variaveis/{variacaoId}/{variavelId}\n  method: put\n  operationId: update_variation_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variaveis/{variacaoId}/{variavelId}\n  method: get\n  operationId: get_variation_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtos\n  method: post\n  operationId: create_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtos\n  method: get\n  operationId: list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtos/{produtoId}\n  method:\
  \ put\n  operationId: update_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtos/{produtoId}\n  method: patch\n  operationId: update_product_partial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtos/{produtoId}\n  method: get\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estoque/{produtoId}\n  method: put\n  operationId: update_product_stock\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estoque/{produtoId}\n  method: get\n  operationId: get_product_stock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pedidos\n  method: get\n  operationId: list_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pedidos/{pedidoId}\n  method: get\n  operationId: get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pedidos/{pedidoId}/status\n  method: patch\n  operationId: update_order_status\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pedidos/{pedidoId}/nota\n  method: patch\n  operationId: update_order_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariacoes/{produtoId}\n  method: post\n  operationId: create_product_variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariacoes/{produtoId}\n  method: get\n  operationId: list_product_variations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtoVariacoes/{produtoId}/{variacaoId}\n  method: put\n  operationId: update_product_variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariacoes/{produtoId}/{variacaoId}\n  method: patch\n  operationId: update_product_variation_partial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariacoes/{produtoId}/{variacaoId}\n  method: get\n  operationId: get_product_variation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtoVariacoes/{produtoId}/{variacaoId}\n  method: delete\n  operationId: delete_product_variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariaveis/{produtoId}/{variacaoId}\n  method: post\n  operationId: create_product_variation_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariaveis/{produtoId}/{variacaoId}\n  method: get\n  operationId: list_product_variation_values\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtoVariaveis/{produtoId}/{variacaoId}/{variavelId}\n  method: put\n  operationId: update_product_variation_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoVariaveis/{produtoId}/{variacaoId}/{variavelId}\n  method: get\n  operationId: get_product_variation_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtoVariaveis/{produtoId}/{variacaoId}/{variavelId}\n  method: delete\n  operationId: delete_product_variation_value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoCombinacoes/{produtoId}\n  method: post\n  operationId: create_product_combinations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /produtoCombinacoes/{produtoId}\n  method: get\n  operationId: list_product_combinations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produtoCombinacoes/{produtoId}/{combinacaoId_Codigo}\n  method: patch\n  operationId: update_product_combination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usuario\n  method: get\n  operationId: get_current_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /descontosProgressivos\n  method: post\n  operationId: create_progressive_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /descontosProgressivos\n  method: get\n  operationId: list_progressive_discounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /descontosProgressivos/{descontoProgressivoId}\n  method: get\n  operationId: get_progressive_discount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /descontosProgressivos/{descontoProgressivoId}\n  method: put\n  operationId: update_progressive_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /descontosProgressivos/{descontoProgressivoId}\n\
  \  method: patch\n  operationId: update_progressive_discount_partial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /descontosProgressivos/{descontoProgressivoId}\n  method: delete\n  operationId: delete_progressive_discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vendizap-com/agentic-access/vendizap-com-agentic-access.yml
summary_line: 45 operations · 26 acting
tags:
- E-Commerce
- WhatsApp commerce
- digital catalog
---
