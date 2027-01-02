---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 13
api_specs:
- filename: qrflow-codes-account-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Account API
  slug: qrflow-codes-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-account-api-openapi.yml
- filename: qrflow-codes-analytics-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Analytics API
  slug: qrflow-codes-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-analytics-api-openapi.yml
- filename: qrflow-codes-catalog-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Catalog API
  slug: qrflow-codes-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-catalog-api-openapi.yml
- filename: qrflow-codes-codes-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Codes API
  slug: qrflow-codes-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-codes-api-openapi.yml
- filename: qrflow-codes-domains-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Domains API
  slug: qrflow-codes-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-domains-api-openapi.yml
- filename: qrflow-codes-products-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Products API
  slug: qrflow-codes-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-products-api-openapi.yml
- filename: qrflow-codes-webhooks-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Webhooks API
  slug: qrflow-codes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 13
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QRFLOW.codes Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /codes/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}
operation_count: 23
overview: 'QRFLOW.codes exposes 23 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 8 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QRFLOW.codes
provider_slug: qrflow-codes
slug: qrflow-codes-agentic-access
source_filename: qrflow-codes-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/qrflow-codes-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 13\n    acting: 10\n  by_consequence:\n    read: 13\n    write: 8\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames\n  method: get\n  operationId:\
  \ getFrames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes\n  method: get\n  operationId: listCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes\n  method: post\n  operationId: createCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}\n  method: get\n  operationId: getCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/{id}\n  method: patch\n  operationId: updateCode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}\n  method: delete\n  operationId: deleteCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}/dynamic\n  method: post\n  operationId: makeDynamic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /codes/{id}/image.png\n\
  \  method: get\n  operationId: getImagePng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/{id}/image.svg\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/{id}/scans\n  method: get\n  operationId: getScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /codes/bulk\n  method: post\n  operationId: bulkCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains\n  method: get\n  operationId:\
  \ listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{gtin}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{gtin}/links\n  method: put\n  operationId: setProductLink\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{gtin}/scans\n  method: get\n  operationId: getProductScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/qrflow-codes/agentic-access/qrflow-codes-agentic-access.yml
summary_line: 23 operations · 10 acting
tags:
- QR Codes
- Dynamic QR
- Software-as-a-Service
---
