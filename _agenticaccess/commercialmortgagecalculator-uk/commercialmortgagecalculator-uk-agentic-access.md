---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: commercialmortgagecalculator-uk-calculator-api-openapi.yml
  format: yaml
  label: Commercial Mortgage Calculator Calculator API
  slug: commercialmortgagecalculator-uk-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialmortgagecalculator-uk/openapi/commercialmortgagecalculator-uk-calculator-api-openapi.yml
- filename: commercialmortgagecalculator-uk-enquiry-api-openapi.yml
  format: yaml
  label: Commercial Mortgage Calculator Enquiry API
  slug: commercialmortgagecalculator-uk-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialmortgagecalculator-uk/openapi/commercialmortgagecalculator-uk-enquiry-api-openapi.yml
- filename: commercialmortgagecalculator-uk-mcp-api-openapi.yml
  format: yaml
  label: Commercial Mortgage Calculator MCP API
  slug: commercialmortgagecalculator-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialmortgagecalculator-uk/openapi/commercialmortgagecalculator-uk-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Commercial Mortgage Calculator Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/tools/enquiry_describe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/tools/submit_enquiry
operation_count: 7
overview: 'Commercial Mortgage Calculator exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Commercial Mortgage Calculator
provider_slug: commercialmortgagecalculator-uk
slug: commercialmortgagecalculator-uk-agentic-access
source_filename: commercialmortgagecalculator-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/commercialmortgagecalculator-uk-calculator-api-openapi.yml, openapi/commercialmortgagecalculator-uk-enquiry-api-openapi.yml,\n  openapi/commercialmortgagecalculator-uk-mcp-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp/tools/calculator_describe\n  method: post\n  operationId: calculator_describe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/calculate\n  method: post\n  operationId: calculate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/tools/enquiry_describe\n  method: post\n  operationId: enquiry_describe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/enquiry_fields\n  method: post\n  operationId: enquiry_fields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/submit_enquiry\n  method: post\n  operationId: submit_enquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n"
source_yaml_url: https://artifacts.apis.io/commercialmortgagecalculator-uk/agentic-access/commercialmortgagecalculator-uk-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Company
- Commercial Mortgages
- Mortgage Calculator
- Commercial Property
- United Kingdom
- Finance
- Lending
- MCP
---
