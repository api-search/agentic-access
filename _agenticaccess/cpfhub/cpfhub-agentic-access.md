---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 13
api_specs:
- filename: cpfhub-assinatura-eletronica-api-openapi.yml
  format: yaml
  label: CPFHub Assinatura Eletrônica API
  slug: cpfhub-assinatura-eletronica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-assinatura-eletronica-api-openapi.yml
- filename: cpfhub-cnpj-api-openapi.yml
  format: yaml
  label: CPFHub CNPJ API
  slug: cpfhub-cnpj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cnpj-api-openapi.yml
- filename: cpfhub-consulta-em-lote-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Lote API
  slug: cpfhub-consulta-em-lote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-lote-api-openapi.yml
- filename: cpfhub-consulta-em-tempo-real-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Tempo Real API
  slug: cpfhub-consulta-em-tempo-real-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-tempo-real-api-openapi.yml
- filename: cpfhub-cpf-api-openapi.yml
  format: yaml
  label: CPFHub CPF API
  slug: cpfhub-cpf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cpf-api-openapi.yml
- filename: cpfhub-quota-api-openapi.yml
  format: yaml
  label: CPFHub Quota API
  slug: cpfhub-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-quota-api-openapi.yml
- filename: cpfhub-verificacao-de-identidade-api-openapi.yml
  format: yaml
  label: CPFHub Verificação de Identidade API
  slug: cpfhub-verificacao-de-identidade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-verificacao-de-identidade-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: CPFHub Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /sign/documents/{id}/signatarios/{sid}/revogar-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sign/documents/{id}/enviar
operation_count: 24
overview: 'CPFHub exposes 24 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CPFHub
provider_slug: cpfhub
slug: cpfhub-agentic-access
source_filename: cpfhub-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cpfhub-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 11\n    connected: 13\n  by_consequence:\n    write: 9\n    read: 13\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /cpf/bulk\n  method: post\n  operationId: submitBulkCpf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cpf/bulk/realtime\n  method: post\n  operationId: submitBulkRealtimeCpf\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cpf/bulk/{jobId}\n  method: get\n  operationId: getBulkStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cpf/realtime\n  method: post\n  operationId: getCpfRealtime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cpf/{cpf}\n  method: get\n  operationId: getCpf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quota\n  method: get\n  operationId: getQuota\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cnpj/{cnpj}\n  method: get\n  operationId: getCnpj\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cnpj/bulk\n  method: post\n  operationId: createCnpjBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cnpj/bulk/{jobId}\n  method: get\n  operationId: getCnpjBulkStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kyc/links\n  method: post\n  operationId: createKycLink\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/links/{id}\n  method: get\n  operationId: getKycLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/documents\n  method: post\n  operationId: createSignDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign/documents\n  method: get\n  operationId: listSignDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /sign/documents/{id}\n  method: get\n  operationId: getSignDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/documents/{id}/enviar\n  method: post\n  operationId: sendSignDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign/documents/{id}/cancelar\n  method: post\n  operationId: cancelSignDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sign/documents/{id}/documento\n  method: get\n  operationId: downloadSignDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/documents/{id}/eventos\n  method: get\n  operationId: listSignDocumentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/documents/{id}/signatarios/{sid}/reenviar\n  method: post\n  operationId: resendSignInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign/documents/{id}/signatarios/{sid}/revogar-link\n  method: post\n  operationId: revokeSignLink\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sign/documents/{id}/signatarios/{sid}/nova-tentativa\n  method: post\n  operationId: retrySignCpfCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cpf/proof/{cpf}/{timestamp}\n  method: get\n  operationId: getCpfProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/configuracoes\n  method: get\n  operationId: getSignSettings\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign/configuracoes\n  method: put\n  operationId: updateSignSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cpfhub/agentic-access/cpfhub-agentic-access.yml
summary_line: 24 operations · 11 acting · 1 human-in-the-loop
tags:
- Identity Verification
- CPF
- CNPJ
- Brazil
- KYC
- Fraud Prevention
- E-Signature
- Age Verification
- DATA LOOKUP
- MCP
- Public APIs
---
