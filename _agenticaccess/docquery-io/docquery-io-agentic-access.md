---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 9
api_specs:
- filename: docquery-io-example-customers-api-openapi.yml
  format: yaml
  label: DocQuery Example Customers API
  slug: docquery-io-example-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-customers-api-openapi.yml
- filename: docquery-io-example-invoices-api-openapi.yml
  format: yaml
  label: DocQuery Example Invoices API
  slug: docquery-io-example-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-invoices-api-openapi.yml
- filename: docquery-io-schema-api-openapi.yml
  format: yaml
  label: DocQuery Schema API
  slug: docquery-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-schema-api-openapi.yml
consequence_counts:
  physical: 3
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DocQuery Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tables/example_invoices/rows
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /tables/example_invoices/rows/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /tables/example_invoices/rows/{id}
operation_count: 15
overview: 'DocQuery exposes 15 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DocQuery
provider_slug: docquery-io
slug: docquery-io-agentic-access
source_filename: docquery-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/docquery-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 9\n    acting: 6\n  by_consequence:\n    read: 9\n    write: 3\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /relations\n  method: get\n  operationId: listRelations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schema\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables\n  method: get\n  operationId:\
  \ listTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_customers\n  method: get\n  operationId: describe_example_customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_customers/rows\n  method: get\n  operationId: list_example_customers_rows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_customers/rows\n  method: post\n  operationId: create_example_customers_row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tables/example_customers/rows/{id}\n  method: get\n  operationId: show_example_customers_row\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_customers/rows/{id}\n  method: delete\n  operationId: delete_example_customers_row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/example_customers/rows/{id}\n  method: patch\n  operationId: update_example_customers_row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /tables/example_invoices\n  method: get\n  operationId: describe_example_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_invoices/rows\n  method: get\n  operationId: list_example_invoices_rows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_invoices/rows\n  method: post\n  operationId: create_example_invoices_row\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/example_invoices/rows/{id}\n  method:\
  \ get\n  operationId: show_example_invoices_row\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables/example_invoices/rows/{id}\n  method: delete\n  operationId: delete_example_invoices_row\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/example_invoices/rows/{id}\n  method: patch\n  operationId: update_example_invoices_row\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/docquery-io/agentic-access/docquery-io-agentic-access.yml
summary_line: 15 operations · 6 acting
tags:
- Company
- Document Extraction
- Spreadsheets
- PDF
- REST
- GraphQL
- MCP
- Airtable
- Excel
- AI Agents
---
