---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: sendafax-ai-coverage-api-openapi.yml
  format: yaml
  label: SendaFax.ai Coverage API
  slug: sendafax-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-coverage-api-openapi.yml
- filename: sendafax-ai-faxes-api-openapi.yml
  format: yaml
  label: SendaFax.ai Faxes API
  slug: sendafax-ai-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-faxes-api-openapi.yml
- filename: sendafax-ai-invoices-api-openapi.yml
  format: yaml
  label: SendaFax.ai Invoices API
  slug: sendafax-ai-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-invoices-api-openapi.yml
- filename: sendafax-ai-mcp-api-openapi.yml
  format: yaml
  label: SendaFax.ai MCP API
  slug: sendafax-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendafax-ai/openapi/sendafax-ai-mcp-api-openapi.yml
consequence_counts:
  physical: 4
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SendaFax.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/faxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/faxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/invoices/{id}/pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/invoices/{id}/pay
operation_count: 14
overview: 'SendaFax.ai exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SendaFax.ai
provider_slug: sendafax-ai
slug: sendafax-ai-agentic-access
source_filename: sendafax-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/openapi.yaml, openapi/sendafax-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    physical: 4\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/faxes\n  method: post\n  operationId: sendFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/faxes/{id}\n  method: get\n\
  \  operationId: getFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faxes/{id}/refresh\n  method: post\n  operationId: refreshFax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invoices/{id}/pay\n  method: post\n  operationId: payInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/faxes\n  method: post\n  operationId: sendFax\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/faxes/{id}\n  method: get\n  operationId: getFax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/faxes/{id}/refresh\n  method: post\n  operationId: refreshFax\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invoices/{id}/pay\n  method: post\n  operationId: payInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sendafax-ai/agentic-access/sendafax-ai-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Fax
- Artificial Intelligence
- Payments
- Messaging
---
