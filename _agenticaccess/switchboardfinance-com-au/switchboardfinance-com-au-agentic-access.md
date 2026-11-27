---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: switchboardfinance-com-au-a2a-api-openapi.yml
  format: yaml
  label: Switchboard Finance A2a API
  slug: switchboardfinance-com-au-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-a2a-api-openapi.yml
- filename: switchboardfinance-com-au-documents-api-openapi.yml
  format: yaml
  label: Switchboard Finance Documents API
  slug: switchboardfinance-com-au-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-documents-api-openapi.yml
- filename: switchboardfinance-com-au-eligibility-api-openapi.yml
  format: yaml
  label: Switchboard Finance Eligibility API
  slug: switchboardfinance-com-au-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-eligibility-api-openapi.yml
- filename: switchboardfinance-com-au-enquiry-api-openapi.yml
  format: yaml
  label: Switchboard Finance Enquiry API
  slug: switchboardfinance-com-au-enquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-enquiry-api-openapi.yml
- filename: switchboardfinance-com-au-health-api-openapi.yml
  format: yaml
  label: Switchboard Finance Health API
  slug: switchboardfinance-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-health-api-openapi.yml
- filename: switchboardfinance-com-au-mcp-api-openapi.yml
  format: yaml
  label: Switchboard Finance MCP API
  slug: switchboardfinance-com-au-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-mcp-api-openapi.yml
- filename: switchboardfinance-com-au-products-api-openapi.yml
  format: yaml
  label: Switchboard Finance Products API
  slug: switchboardfinance-com-au-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-products-api-openapi.yml
- filename: switchboardfinance-com-au-search-api-openapi.yml
  format: yaml
  label: Switchboard Finance Search API
  slug: switchboardfinance-com-au-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboardfinance-com-au/openapi/switchboardfinance-com-au-search-api-openapi.yml
consequence_counts:
  physical: 2
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Switchboard Finance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/enquiry
operation_count: 8
overview: 'Switchboard Finance exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Switchboard Finance
provider_slug: switchboardfinance-com-au
slug: switchboardfinance-com-au-agentic-access
source_filename: switchboardfinance-com-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/switchboardfinance-com-au-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility\n  method: post\n  operationId: checkFit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{id}\n  method: get\n  operationId: fetchDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enquiry\n  method: post\n  operationId: requestCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/switchboardfinance-com-au/agentic-access/switchboardfinance-com-au-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Non‑Bank Lending
- Business Loans
- Equipment Finance
- Invoice Finance
- Property Finance
- Self‑Employed
- Broker
---
