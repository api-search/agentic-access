---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 2
api_specs:
- filename: commercialrefinancequotes-com-dataset-api-openapi.yml
  format: yaml
  label: Commercial Refinance Quotes Dataset API
  slug: commercialrefinancequotes-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialrefinancequotes-com/openapi/commercialrefinancequotes-com-dataset-api-openapi.yml
- filename: commercialrefinancequotes-com-enquiry-api-openapi.yml
  format: yaml
  label: Commercial Refinance Quotes Enquiry API
  slug: commercialrefinancequotes-com-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialrefinancequotes-com/openapi/commercialrefinancequotes-com-enquiry-api-openapi.yml
- filename: commercialrefinancequotes-com-mcp-api-openapi.yml
  format: yaml
  label: Commercial Refinance Quotes MCP API
  slug: commercialrefinancequotes-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commercialrefinancequotes-com/openapi/commercialrefinancequotes-com-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Commercial Refinance Quotes Agentic Access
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
operation_count: 12
overview: 'Commercial Refinance Quotes exposes 12 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 8 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Commercial Refinance Quotes
provider_slug: commercialrefinancequotes-com
slug: commercialrefinancequotes-com-agentic-access
source_filename: commercialrefinancequotes-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/commercialrefinancequotes-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 10\n    connected: 2\n  by_consequence:\n    write: 8\n    read: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp/tools/dataset_columns\n  method: post\n  operationId: dataset_columns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/dataset_search\n  method: post\n  operationId: dataset_search\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/tools/dataset_row\n  method: post\n  operationId: dataset_row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/dataset_compare\n  method: post\n  operationId: dataset_compare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/dataset_stats\n  method: post\n  operationId: dataset_stats\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/dataset_top\n  method: post\n  operationId: dataset_top\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/dataset_provenance\n  method: post\n  operationId: dataset_provenance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/enquiry_describe\n  method: post\n  operationId:\
  \ enquiry_describe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/enquiry_fields\n  method: post\n  operationId: enquiry_fields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools/submit_enquiry\n  method: post\n  operationId: submit_enquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/commercialrefinancequotes-com/agentic-access/commercialrefinancequotes-com-agentic-access.yml
summary_line: 12 operations · 10 acting
tags:
- Company
- Commercial Real Estate
- Refinance
- Lending
- Mortgage
- Financial Data
- Datasets
---
