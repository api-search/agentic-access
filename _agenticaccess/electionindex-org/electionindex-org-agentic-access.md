---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: electionindex-org-authorities-api-openapi.yml
  format: yaml
  label: Global Election Index Authorities API
  slug: electionindex-org-authorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-authorities-api-openapi.yml
- filename: electionindex-org-check-api-openapi.yml
  format: yaml
  label: Global Election Index Check API
  slug: electionindex-org-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-check-api-openapi.yml
- filename: electionindex-org-corrections-api-openapi.yml
  format: yaml
  label: Global Election Index Corrections API
  slug: electionindex-org-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-corrections-api-openapi.yml
- filename: electionindex-org-countries-api-openapi.yml
  format: yaml
  label: Global Election Index Countries API
  slug: electionindex-org-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-countries-api-openapi.yml
- filename: electionindex-org-discovered-api-openapi.yml
  format: yaml
  label: Global Election Index Discovered API
  slug: electionindex-org-discovered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-discovered-api-openapi.yml
- filename: electionindex-org-elections-api-openapi.yml
  format: yaml
  label: Global Election Index Elections API
  slug: electionindex-org-elections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-elections-api-openapi.yml
- filename: electionindex-org-health-api-openapi.yml
  format: yaml
  label: Global Election Index Health API
  slug: electionindex-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-health-api-openapi.yml
- filename: electionindex-org-poll-blackouts-api-openapi.yml
  format: yaml
  label: Global Election Index Poll Blackouts API
  slug: electionindex-org-poll-blackouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-poll-blackouts-api-openapi.yml
- filename: electionindex-org-pollsters-api-openapi.yml
  format: yaml
  label: Global Election Index Pollsters API
  slug: electionindex-org-pollsters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/electionindex-org/openapi/electionindex-org-pollsters-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Global Election Index Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Global Election Index exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Global Election Index
provider_slug: electionindex-org
slug: electionindex-org-agentic-access
source_filename: electionindex-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/electionindex-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/elections\n  method: get\n  operationId: listElections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/elections/{id}\n  method: get\n  operationId: getElection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/elections/{id}/races/{race}\n\
  \  method: get\n  operationId: getRace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/elections/{id}/races/{race}/when\n  method: get\n  operationId: stageWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/elections/{id}/races/{race}/sources\n  method: get\n  operationId: raceSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  operationId: checkQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/authorities\n  method: get\n  operationId: listAuthorities\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discovered\n  method: get\n  operationId: listDiscovered\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pollsters\n  method: get\n  operationId: listPollsters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pollsters/{id}\n  method: get\n  operationId: getPollster\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/poll-blackouts\n  method: get\n  operationId: pollBlackouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corrections\n  method: get\n  operationId: listCorrections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corrections\n  method: post\n  operationId: submitCorrection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/electionindex-org/agentic-access/electionindex-org-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Data
- Elections
- Transparency
- Open Data
---
