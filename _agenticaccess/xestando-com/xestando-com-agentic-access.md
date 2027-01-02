---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 21
api_specs:
- filename: xestando-com-accounting-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Accounting V 1 Controller API
  slug: xestando-com-accounting-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-accounting-v-1-controller-api-openapi.yml
- filename: xestando-com-capabilities-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Capabilities V 1 Controller API
  slug: xestando-com-capabilities-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-capabilities-v-1-controller-api-openapi.yml
- filename: xestando-com-documents-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Documents V 1 Controller API
  slug: xestando-com-documents-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-documents-v-1-controller-api-openapi.yml
- filename: xestando-com-expenses-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Expenses V 1 Controller API
  slug: xestando-com-expenses-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-expenses-v-1-controller-api-openapi.yml
- filename: xestando-com-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Invoices V 1 Controller API
  slug: xestando-com-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-operations-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Operations V 1 Controller API
  slug: xestando-com-operations-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-operations-v-1-controller-api-openapi.yml
- filename: xestando-com-parties-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Parties V 1 Controller API
  slug: xestando-com-parties-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-parties-v-1-controller-api-openapi.yml
- filename: xestando-com-signatures-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Signatures V 1 Controller API
  slug: xestando-com-signatures-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-signatures-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-invoices-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Invoices V 1 Controller API
  slug: xestando-com-usage-invoices-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-invoices-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-plans-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Plans V 1 Controller API
  slug: xestando-com-usage-plans-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-plans-v-1-controller-api-openapi.yml
- filename: xestando-com-usage-records-v-1-controller-api-openapi.yml
  format: yaml
  label: Xestando Usage Records V 1 Controller API
  slug: xestando-com-usage-records-v-1-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xestando-com/openapi/xestando-com-usage-records-v-1-controller-api-openapi.yml
consequence_counts:
  physical: 5
  read: 21
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Xestando Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/usage-plans/{id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{id}/annul
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{id}/issue
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/usage-invoices
operation_count: 37
overview: 'Xestando exposes 37 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 10 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Xestando
provider_slug: xestando-com
slug: xestando-com-agentic-access
source_filename: xestando-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xestando-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 21\n    acting: 16\n  by_consequence:\n    read: 21\n    write: 10\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/accounting/summary\n  method: get\n  operationId: summary_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/customers\n  method: get\n  operationId: customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{id}\n  method: get\n  operationId: customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: get\n  operationId: list_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n\
  \  method: post\n  operationId: upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/content\n  method: get\n  operationId: content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/expenses\n  method: get\n  operationId: search_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/expenses\n  method: post\n  operationId: create_3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/expenses/{id}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/expenses/{id}\n  method: get\n  operationId: get_5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n  operationId: search_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: post\n  operationId: create_2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{id}\n  method: get\n  operationId: get_4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{id}/annul\n  method: post\n  operationId: annul\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{id}/compliance\n  method: get\n  operationId: compliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{id}/issue\n  method: post\n  operationId: issue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{id}/send\n  method: post\n  operationId: send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations\n  method: get\n  operationId: list_2\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{id}\n  method: get\n  operationId: get_3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signatures/requests\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signatures/requests\n  method: post\n  operationId: request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signatures/requests/{id}\n  method: get\n  operationId: get_2\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppliers\n  method: get\n  operationId: suppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppliers\n  method: post\n  operationId: createSupplier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppliers/{id}\n  method: get\n  operationId: supplier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-invoices\n  method: post\n  operationId: create_1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-invoices/{operationId}\n  method: get\n  operationId: get_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-plans\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-plans\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/usage-plans/{id}\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-plans/{id}/pause\n  method: post\n  operationId: pause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-plans/{id}/resume\n  method: post\n  operationId: resume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-plans/{id}/revoke\n  method: post\n  operationId:\
  \ revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/usage-records\n  method: post\n  operationId: record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-records/summary\n  method: get\n  operationId: summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xestando-com/agentic-access/xestando-com-agentic-access.yml
summary_line: 37 operations · 16 acting · 1 human-in-the-loop
tags:
- Company
- Software-as-a-Service
- Business Management
- Invoicing
- Time Tracking
---
