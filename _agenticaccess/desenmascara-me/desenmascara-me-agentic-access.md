---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: desenmascara-me-domain-check-api-openapi.yml
  format: yaml
  label: Desenmascara.me Domain Check API
  slug: desenmascara-me-domain-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-domain-check-api-openapi.yml
- filename: desenmascara-me-fraud-feed-api-openapi.yml
  format: yaml
  label: Desenmascara.me Fraud Feed API
  slug: desenmascara-me-fraud-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-fraud-feed-api-openapi.yml
- filename: desenmascara-me-public-api-openapi.yml
  format: yaml
  label: Desenmascara.me Public API
  slug: desenmascara-me-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-public-api-openapi.yml
- filename: desenmascara-me-search-api-openapi.yml
  format: yaml
  label: Desenmascara.me Search API
  slug: desenmascara-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-search-api-openapi.yml
- filename: desenmascara-me-threat-intel-api-openapi.yml
  format: yaml
  label: Desenmascara.me Threat Intel API
  slug: desenmascara-me-threat-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/desenmascara-me/openapi/desenmascara-me-threat-intel-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Desenmascara.me Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Desenmascara.me exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Desenmascara.me
provider_slug: desenmascara-me
slug: desenmascara-me-agentic-access
source_filename: desenmascara-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/desenmascara-me-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 1\n    connected: 5\n  by_consequence:\n    write: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/unmask/\n  method: post\n  operationId: unmaskDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/fraud-feed/\n  method: get\n  operationId: fraudFeed\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/domain-search/\n  method: get\n  operationId: domainSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/fraud-type-search/\n  method: get\n  operationId: fraudTypeSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/actors/{actor_id}/\n  method: get\n  operationId: actorClusterDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/desenmascara-me/agentic-access/desenmascara-me-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Fraud Prevention
- Scam Prevention
- Security
- Risk Intelligence
---
