---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: versium-account-base-list-abm-api-openapi.yml
  format: yaml
  label: Account Based List (ABM) API
  slug: account-based-list-abm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versium/openapi/versium-account-base-list-abm-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Versium Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Versium exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Versium
provider_slug: versium
slug: versium-agentic-access
source_filename: versium-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/versium-account-base-list-abm-api-openapi.yml, openapi/versium-b2b2c-crosswalk-append-api-openapi.yml,\n  openapi/versium-consumer-to-business-record-append-api-openapi.yml, openapi/versium-contact-append-api-openapi.yml,\n  openapi/versium-demographic-append-api-openapi.yml, openapi/versium-firmographic-append-api-openapi.yml,\n  openapi/versium-hem-to-business-domain-hem2bizdomain-api-openapi.yml, openapi/versium-ip-to-domain-ip2domain-api-openapi.yml,\n  openapi/versium-online-audience-append-api-openapi.yml, openapi/versium-predictive-scores-api-openapi.yml,\n  openapi/versium-suppression-lists-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n\
  \    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: try-the-api\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: b2b2cCrosswalkAppend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-it-2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: customer-contact-lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: consumerinfo\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-it\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-the-api-2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-the-api-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: get_new-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-the-api-copy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: try-the-api-3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/versium/agentic-access/versium-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Data Enrichment
- Identity Resolution
- Marketing Data
- B2B Data
- Consumer Data
- Audience Targeting
- MCP
---
