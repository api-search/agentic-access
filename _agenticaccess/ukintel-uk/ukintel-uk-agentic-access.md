---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: ukintel-uk-free-api-openapi.yml
  format: yaml
  label: ukintel.uk Free API
  slug: ukintel-uk-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-free-api-openapi.yml
- filename: ukintel-uk-wing-1-api-openapi.yml
  format: yaml
  label: ukintel.uk Wing 1 API
  slug: ukintel-uk-wing-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-wing-1-api-openapi.yml
- filename: ukintel-uk-wing-3-api-openapi.yml
  format: yaml
  label: ukintel.uk Wing 3 API
  slug: ukintel-uk-wing-3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukintel-uk/openapi/ukintel-uk-wing-3-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ukintel.uk Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'ukintel.uk exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ukintel.uk
provider_slug: ukintel-uk
slug: ukintel-uk-agentic-access
source_filename: ukintel-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/ukintel-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/company/search\n  method: get\n  operationId: companySearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{number}\n  method: get\n  operationId: companyProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{number}/verdict\n\
  \  method: get\n  operationId: companyVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{number}/fca\n  method: get\n  operationId: companyFca\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/search\n  method: get\n  operationId: grantsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/match\n  method: post\n  operationId: grantsMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/{id}/eligibility\n\
  \  method: get\n  operationId: grantEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funders/{name}\n  method: get\n  operationId: funderDossier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/preview\n  method: get\n  operationId: preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ukintel-uk/agentic-access/ukintel-uk-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Grant Eligibility
- Pay-per-call
- UK Intelligence
---
