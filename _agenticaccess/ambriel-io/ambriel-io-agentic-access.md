---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: ambriel-io-aml-api-openapi.yml
  format: yaml
  label: Ambriel Aml API
  slug: ambriel-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-aml-api-openapi.yml
- filename: ambriel-io-fraud-api-openapi.yml
  format: yaml
  label: Ambriel Fraud API
  slug: ambriel-io-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-fraud-api-openapi.yml
- filename: ambriel-io-kyb-api-openapi.yml
  format: yaml
  label: Ambriel Kyb API
  slug: ambriel-io-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyb-api-openapi.yml
- filename: ambriel-io-kyc-api-openapi.yml
  format: yaml
  label: Ambriel Kyc API
  slug: ambriel-io-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyc-api-openapi.yml
- filename: ambriel-io-lookup-api-api-openapi.yml
  format: yaml
  label: Ambriel Lookup API
  slug: ambriel-io-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-lookup-api-api-openapi.yml
consequence_counts:
  read: 10
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ambriel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Ambriel exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ambriel
provider_slug: ambriel-io
slug: ambriel-io-agentic-access
source_filename: ambriel-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ambriel-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 11\n    connected: 10\n  by_consequence:\n    write: 11\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/transactions\n  method: post\n  operationId: scoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/:id\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/:id/actions\n  method: post\n  operationId: transactionAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kyc/workflows\n  method: get\n  operationId: listKycWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kyc/sessions/:id\n  method: get\n  operationId: getKycSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kyc/sessions\n  method: post\n  operationId: createKycSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kyb/search\n  method: get\n  operationId: 01SearchCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kyb/company/:countryCode/number/:value\n  method: get\n  operationId: 02GetCompanyByNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kyb/company/:countryCode/vat/:value\n  method: get\n  operationId: 03GetCompanyByVat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kyb/evaulate\n  method:\
  \ post\n  operationId: 04Evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kyb/assessment/:id/report\n  method: get\n  operationId: 05GetAssessmentReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aml/screen\n  method: post\n  operationId: entityScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/aml/screen\n  method: put\n  operationId: updateAmlEntity\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/aml/entities/:id\n  method: get\n  operationId: getAmlEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aml/entities/:id\n  method: put\n  operationId: updateAmlEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/aml/entities\n  method: get\n  operationId: getAmlEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/aml/entities\n  method: post\n  operationId: createAmlEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email\n  method: post\n  operationId: checkEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone\n  method: post\n  operationId: checkPhone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ip\n  method: post\n  operationId: checkIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bin\n  method: post\n  operationId: checkBin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ambriel-io/agentic-access/ambriel-io-agentic-access.yml
summary_line: 21 operations · 11 acting
tags:
- Company
- Fraud Prevention
- AML
- KYC
- KYB
- Identity Verification
- Compliance
- Sanctions Screening
- MCP
---
