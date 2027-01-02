---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: clonelyapp-com-copies-api-openapi.yml
  format: yaml
  label: Clonely Shopify App Copies API
  slug: clonelyapp-com-copies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clonelyapp-com/openapi/clonelyapp-com-copies-api-openapi.yml
- filename: clonelyapp-com-products-api-openapi.yml
  format: yaml
  label: Clonely Shopify App Products API
  slug: clonelyapp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clonelyapp-com/openapi/clonelyapp-com-products-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clonely Shopify App Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Clonely Shopify App exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clonely Shopify App
provider_slug: clonelyapp-com
slug: clonelyapp-com-agentic-access
source_filename: clonelyapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/clonelyapp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /copies\n  method: post\n  operationId: startCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /copies\n  method: get\n  operationId: listCopies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copies/{id}\n  method: get\n  operationId: getCopy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copies/{id}/products\n  method: get\n  operationId: listCopyProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copies/{id}/cancel\n  method: post\n  operationId: cancelCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/copy\n  method: post\n  operationId: copyProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: listCopiedProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clonelyapp-com/agentic-access/clonelyapp-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Shopify
- E-Commerce
- Bulk‑copy
- Product‑cloning
- Automation
---
