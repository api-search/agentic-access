---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: privatesuperintelligence-si-assessment-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Assessment API
  slug: privatesuperintelligence-si-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-assessment-api-openapi.yml
- filename: privatesuperintelligence-si-public-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Public API
  slug: privatesuperintelligence-si-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-public-api-openapi.yml
- filename: privatesuperintelligence-si-registration-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Registration API
  slug: privatesuperintelligence-si-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-registration-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Private SuperIntelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Private SuperIntelligence exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Private SuperIntelligence
provider_slug: privatesuperintelligence-si
slug: privatesuperintelligence-si-agentic-access
source_filename: privatesuperintelligence-si-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/privatesuperintelligence-si-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /service\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /definition\n  method: get\n  operationId: getDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy-layers\n  method:\
  \ get\n  operationId: listPrivacyLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benchmarks\n  method: get\n  operationId: getBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /faq\n  method: get\n  operationId: listFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revenue-bands\n  method: get\n  operationId: listRevenueBands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-exposure-check\n  method: get\n  operationId: getAiExposureQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-exposure-check\n  method: post\n  operationId: assessAiExposure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interest\n  method: post\n  operationId: registerInterest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/privatesuperintelligence-si/agentic-access/privatesuperintelligence-si-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Private
- Enterprise
- Security
---
