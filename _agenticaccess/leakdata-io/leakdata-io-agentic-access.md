---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: leakdata-io-alerts-api-openapi.yml
  format: yaml
  label: LeakData Alerts API
  slug: leakdata-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-alerts-api-openapi.yml
- filename: leakdata-io-domains-api-openapi.yml
  format: yaml
  label: LeakData Domains API
  slug: leakdata-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-domains-api-openapi.yml
- filename: leakdata-io-easm-api-openapi.yml
  format: yaml
  label: LeakData EASM API
  slug: leakdata-io-easm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-easm-api-openapi.yml
- filename: leakdata-io-password-api-openapi.yml
  format: yaml
  label: LeakData Password API
  slug: leakdata-io-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-password-api-openapi.yml
- filename: leakdata-io-search-api-openapi.yml
  format: yaml
  label: LeakData Search API
  slug: leakdata-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-search-api-openapi.yml
- filename: leakdata-io-social-api-openapi.yml
  format: yaml
  label: LeakData Social API
  slug: leakdata-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leakdata-io/openapi/leakdata-io-social-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LeakData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'LeakData exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LeakData
provider_slug: leakdata-io
slug: leakdata-io-agentic-access
source_filename: leakdata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/leakdata-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /easm/assets\n  method: get\n  operationId: listEasmAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /easm/findings\n  method: get\n  operationId: listEasmFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/candidates\n  method: get\n  operationId: listSocialCandidates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchBreachExposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /password/check/{prefix}\n  method: get\n  operationId: checkPasswordHashPrefix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gripar/password/check/{prefix}\n  method: get\n  operationId: checkGriparPasswordHashPrefix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: get\n  operationId: listVerifiedDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId: listSecurityAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leakdata-io/agentic-access/leakdata-io-agentic-access.yml
summary_line: 8 operations
tags:
- Data Breaches
- Digital Risk
- Cybersecurity
- Monitoring
- Intelligence
---
