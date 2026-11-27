---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 2
api_specs:
- filename: employercostcalculator-co-uk-calculator-api-openapi.yml
  format: yaml
  label: Employer Cost Calculator Calculator API
  slug: employercostcalculator-co-uk-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employercostcalculator-co-uk/openapi/employercostcalculator-co-uk-calculator-api-openapi.yml
- filename: employercostcalculator-co-uk-enquiry-api-openapi.yml
  format: yaml
  label: Employer Cost Calculator Enquiry API
  slug: employercostcalculator-co-uk-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employercostcalculator-co-uk/openapi/employercostcalculator-co-uk-enquiry-api-openapi.yml
- filename: employercostcalculator-co-uk-mcp-api-openapi.yml
  format: yaml
  label: Employer Cost Calculator MCP API
  slug: employercostcalculator-co-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/employercostcalculator-co-uk/openapi/employercostcalculator-co-uk-mcp-api-openapi.yml
consequence_counts:
  physical: 3
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Employer Cost Calculator Agentic Access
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
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/tools/submit_enquiry
operation_count: 8
overview: 'Employer Cost Calculator exposes 8 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Employer Cost Calculator
provider_slug: employercostcalculator-co-uk
slug: employercostcalculator-co-uk-agentic-access
source_filename: employercostcalculator-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/employercostcalculator-co-uk-calculator-api-openapi.yml, openapi/employercostcalculator-co-uk-enquiry-api-openapi.yml,\n  openapi/employercostcalculator-co-uk-mcp-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 6\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp/tools/calculator_describe\n  method: post\n  operationId: calculator_describe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/calculate\n  method: post\n  operationId: calculate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/tools/enquiry_describe\n  method: post\n  operationId: enquiry_describe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/enquiry_fields\n  method: post\n  operationId: enquiry_fields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/submit_enquiry\n  method: post\n  operationId: submit_enquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /mcp/tools/submit_enquiry\n  method: post\n  operationId: submit_enquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/employercostcalculator-co-uk/agentic-access/employercostcalculator-co-uk-agentic-access.yml
summary_line: 8 operations · 6 acting
tags:
- Finance
- Calculator
- United Kingdom
- Employer
- Payroll
- Cost
---
