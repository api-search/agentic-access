---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: hindsight-chat-api-openapi.yml
  format: yaml
  label: Hindsight Chat API
  slug: hindsight-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-chat-api-openapi.yml
- filename: hindsight-deals-api-openapi.yml
  format: yaml
  label: Hindsight Deals API
  slug: hindsight-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-deals-api-openapi.yml
- filename: hindsight-documents-api-openapi.yml
  format: yaml
  label: Hindsight Documents API
  slug: hindsight-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-documents-api-openapi.yml
- filename: hindsight-interviews-api-openapi.yml
  format: yaml
  label: Hindsight Interviews API
  slug: hindsight-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-interviews-api-openapi.yml
- filename: hindsight-tools-api-openapi.yml
  format: yaml
  label: Hindsight Tools API
  slug: hindsight-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-tools-api-openapi.yml
consequence_counts:
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hindsight Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Hindsight exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hindsight
provider_slug: hindsight
slug: hindsight-agentic-access
source_filename: hindsight-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/hindsight-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 7\n    connected: 5\n  by_consequence:\n    write: 7\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/select-deal\n  method: post\n  operationId: selectDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get-deal\n  method: post\n  operationId: getDeal\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product-intelligence\n  method: get\n  operationId: getProductIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: get\n  operationId: getDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/export\n  method: post\n  operationId: exportDeals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals/export/{export_id}\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/library\n  method: post\n  operationId: uploadLibraryDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals/documents\n  method: post\n  operationId: uploadDealDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interviews\n  method: post\n  operationId: createInterview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interviews/{id}\n  method: get\n  operationId: getInterview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interviews/{id}\n  method: patch\n  operationId: updateInterview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hindsight/agentic-access/hindsight-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Company
- Sales
- Revenue Intelligence
- Win-Loss Analysis
- Competitive Intelligence
- AI Agents
- MCP
- Go-To-Market
---
