---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 10
api_specs:
- filename: apibase-lt-account-api-openapi.yml
  format: yaml
  label: apibase.lt Account API
  slug: apibase-lt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-account-api-openapi.yml
- filename: apibase-lt-kreipinys-api-openapi.yml
  format: yaml
  label: apibase.lt Kreipinys API
  slug: apibase-lt-kreipinys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-kreipinys-api-openapi.yml
- filename: apibase-lt-linksniai-api-openapi.yml
  format: yaml
  label: apibase.lt Linksniai API
  slug: apibase-lt-linksniai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-linksniai-api-openapi.yml
- filename: apibase-lt-masinis-api-openapi.yml
  format: yaml
  label: apibase.lt Masinis API
  slug: apibase-lt-masinis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-masinis-api-openapi.yml
- filename: apibase-lt-raktas-api-openapi.yml
  format: yaml
  label: apibase.lt Raktas API
  slug: apibase-lt-raktas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-raktas-api-openapi.yml
- filename: apibase-lt-reference-api-openapi.yml
  format: yaml
  label: apibase.lt Reference API
  slug: apibase-lt-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-reference-api-openapi.yml
- filename: apibase-lt-status-api-openapi.yml
  format: yaml
  label: apibase.lt Status API
  slug: apibase-lt-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-status-api-openapi.yml
- filename: apibase-lt-tenders-api-openapi.yml
  format: yaml
  label: apibase.lt Tenders API
  slug: apibase-lt-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-tenders-api-openapi.yml
- filename: apibase-lt-tikrinti-api-openapi.yml
  format: yaml
  label: apibase.lt Tikrinti API
  slug: apibase-lt-tikrinti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibase-lt/openapi/apibase-lt-tikrinti-api-openapi.yml
consequence_counts:
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: apibase.lt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'apibase.lt exposes 12 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: apibase.lt
provider_slug: apibase-lt
slug: apibase-lt-agentic-access
source_filename: apibase-lt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/apibase-lt-pirkimai-openapi.yml, openapi/apibase-lt-vardai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 10\n    acting: 2\n  by_consequence:\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /tenders\n  method: get\n  operationId: searchTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{id}\n  method: get\n  operationId: getTender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /changes\n  method: get\n  operationId: changesSince\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cpv\n  method: get\n  operationId: listCpv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /key\n  method: get\n  operationId: keyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /linksniai\n  method: get\n  operationId: linksniai\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /kreipinys\n  method: get\n  operationId: kreipinys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /masinis\n  method: post\n  operationId: masinis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tikrinti\n  method: post\n  operationId: tikrinti\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /raktas\n  method: get\n  operationId: raktas\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apibase-lt/agentic-access/apibase-lt-agentic-access.yml
summary_line: 12 operations · 2 acting
tags:
- Company
- Public Procurement
- Tenders
- Government Data
- Lithuania
- Natural Language Processing
- Company Data
- MCP
- Open Data
---
