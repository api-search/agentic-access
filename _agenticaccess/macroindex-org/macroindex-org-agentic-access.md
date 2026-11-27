---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: macroindex-org-auctions-api-openapi.yml
  format: yaml
  label: Macro Index Auctions API
  slug: macroindex-org-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-auctions-api-openapi.yml
- filename: macroindex-org-bank-api-openapi.yml
  format: yaml
  label: Macro Index Bank API
  slug: macroindex-org-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-bank-api-openapi.yml
- filename: macroindex-org-banks-api-openapi.yml
  format: yaml
  label: Macro Index Banks API
  slug: macroindex-org-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-banks-api-openapi.yml
- filename: macroindex-org-corrections-api-openapi.yml
  format: yaml
  label: Macro Index Corrections API
  slug: macroindex-org-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-corrections-api-openapi.yml
- filename: macroindex-org-data-api-openapi.yml
  format: yaml
  label: Macro Index Data API
  slug: macroindex-org-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-data-api-openapi.yml
- filename: macroindex-org-health-api-openapi.yml
  format: yaml
  label: Macro Index Health API
  slug: macroindex-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-health-api-openapi.yml
- filename: macroindex-org-releases-api-openapi.yml
  format: yaml
  label: Macro Index Releases API
  slug: macroindex-org-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-releases-api-openapi.yml
- filename: macroindex-org-upcoming-api-openapi.yml
  format: yaml
  label: Macro Index Upcoming API
  slug: macroindex-org-upcoming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macroindex-org/openapi/macroindex-org-upcoming-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Macro Index Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Macro Index exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Macro Index
provider_slug: macroindex-org
slug: macroindex-org-agentic-access
source_filename: macroindex-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/macroindex-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/upcoming\n  method: get\n  operationId: upcoming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banks\n  method: get\n  operationId: banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank/{id}\n  method: get\n  operationId: bank\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank/{id}/decision/{date}\n  method: get\n  operationId: bankDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank/{id}/sources\n  method: get\n  operationId: bankSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/releases\n  method: get\n  operationId: releases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auctions\n  method: get\n  operationId: auctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/auctions/history\n  method: get\n  operationId: auctionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corrections\n  method: get\n  operationId: listCorrections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corrections\n  method: post\n  operationId: submitCorrection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /data/dataset.json\n  method: get\n  operationId: dataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/macroindex-org/agentic-access/macroindex-org-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Finance
- Central Bank
- Data
- Open Source
---
