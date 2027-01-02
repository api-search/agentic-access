---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 14
api_specs:
- filename: chaintraced-batch-api-openapi.yml
  format: yaml
  label: ChainTraced Batch API
  slug: chaintraced-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-batch-api-openapi.yml
- filename: chaintraced-callback-api-openapi.yml
  format: yaml
  label: ChainTraced Callback API
  slug: chaintraced-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-callback-api-openapi.yml
- filename: chaintraced-certificate-templates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificate Templates API
  slug: chaintraced-certificate-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificate-templates-api-openapi.yml
- filename: chaintraced-certificates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificates API
  slug: chaintraced-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificates-api-openapi.yml
- filename: chaintraced-class-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Class Standard API
  slug: chaintraced-class-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-class-standard-api-openapi.yml
- filename: chaintraced-custom-characteristics-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Characteristics API
  slug: chaintraced-custom-characteristics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-characteristics-api-openapi.yml
- filename: chaintraced-custom-fields-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Fields API
  slug: chaintraced-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-fields-api-openapi.yml
- filename: chaintraced-manufacturing-lot-api-openapi.yml
  format: yaml
  label: ChainTraced Manufacturing Lot API
  slug: chaintraced-manufacturing-lot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-manufacturing-lot-api-openapi.yml
- filename: chaintraced-material-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Material Standard API
  slug: chaintraced-material-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-material-standard-api-openapi.yml
- filename: chaintraced-part-approvals-api-openapi.yml
  format: yaml
  label: ChainTraced Part Approvals API
  slug: chaintraced-part-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-part-approvals-api-openapi.yml
- filename: chaintraced-product-branding-api-openapi.yml
  format: yaml
  label: ChainTraced Product Branding API
  slug: chaintraced-product-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-product-branding-api-openapi.yml
- filename: chaintraced-products-api-openapi.yml
  format: yaml
  label: ChainTraced Products API
  slug: chaintraced-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-products-api-openapi.yml
- filename: chaintraced-traceback-api-openapi.yml
  format: yaml
  label: ChainTraced Traceback API
  slug: chaintraced-traceback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-traceback-api-openapi.yml
consequence_counts:
  physical: 2
  read: 14
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChainTraced Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/certificates/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/part-approvals/{id}
operation_count: 33
overview: 'ChainTraced exposes 33 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 17 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChainTraced
provider_slug: chaintraced
slug: chaintraced-agentic-access
source_filename: chaintraced-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/chaintraced-demo-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 19\n    connected: 14\n  by_consequence:\n    write: 17\n    read: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /callbacks/certificate-created/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /callbacks/certificate-status-change/\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /callbacks/lot-status-change/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /callbacks/lot-update/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/batches/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/certificate-templates/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/certificates/inbound/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/certificates/inbound/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/certificates/inbound/batch/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/certificates/outbound/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/certificates/outbound/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/certificates/outbound/batch/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v2/certificates/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/certificates/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/class-standards/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custom-characteristics/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custom-fields/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/manufacturing-lots/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/manufacturing-lots/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/manufacturing-lots/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/material-standards/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/part-approvals/inbound/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/part-approvals/inbound/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/part-approvals/outbound/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v2/part-approvals/outbound/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/part-approvals/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/part-approvals/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/product-brandings/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/products/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/products/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/products/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/products/{id}/copy-specifications\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/trace/pcf\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chaintraced/agentic-access/chaintraced-agentic-access.yml
summary_line: 33 operations · 19 acting
tags:
- Supply Chain
- Traceability
- Sustainability
- Metals
- Platform
---
