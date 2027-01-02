---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: untitledfinancial-com-compliance-api-openapi.yml
  format: yaml
  label: Untitled Compliance API
  slug: untitledfinancial-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untitledfinancial-com/openapi/untitledfinancial-com-compliance-api-openapi.yml
- filename: untitledfinancial-com-intelligence-api-openapi.yml
  format: yaml
  label: Untitled Intelligence API
  slug: untitledfinancial-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untitledfinancial-com/openapi/untitledfinancial-com-intelligence-api-openapi.yml
- filename: untitledfinancial-com-oracle-api-openapi.yml
  format: yaml
  label: Untitled Oracle API
  slug: untitledfinancial-com-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untitledfinancial-com/openapi/untitledfinancial-com-oracle-api-openapi.yml
- filename: untitledfinancial-com-payments-api-openapi.yml
  format: yaml
  label: Untitled Payments API
  slug: untitledfinancial-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untitledfinancial-com/openapi/untitledfinancial-com-payments-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Untitled Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /prepare-settle
operation_count: 13
overview: 'Untitled exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Untitled
provider_slug: untitledfinancial-com
slug: untitledfinancial-com-agentic-access
source_filename: untitledfinancial-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/untitledfinancial-com-api-openapi.json, openapi/untitledfinancial-com-wellknown-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /esg-score\n  method: get\n  operationId: getEsgScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /reliability\n  method: get\n  operationId: getReliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prepare-settle\n  method: post\n  operationId: prepareSettle\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /settle-status\n  method: get\n  operationId: getSettleStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence\n  method: post\n  operationId: getIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reliability\n  method: get\n  operationId: getReliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: get\n  operationId: getFeeQuote\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /esg-score\n  method: get\n  operationId: getEsgScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/untitledfinancial-com/agentic-access/untitledfinancial-com-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Finance
- Artificial Intelligence
- Stablecoins
- ESG
- Compliance
---
