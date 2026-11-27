---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: journeyed-org-agents-api-openapi.yml
  format: yaml
  label: journeyed-org Agents API
  slug: journeyed-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-agents-api-openapi.yml
- filename: journeyed-org-answers-json-api-openapi.yml
  format: yaml
  label: journeyed-org Answers.json API
  slug: journeyed-org-answers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-answers-json-api-openapi.yml
- filename: journeyed-org-hotel-api-openapi.yml
  format: yaml
  label: journeyed-org Hotel API
  slug: journeyed-org-hotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-hotel-api-openapi.yml
- filename: journeyed-org-hotels-api-openapi.yml
  format: yaml
  label: journeyed-org Hotels API
  slug: journeyed-org-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-hotels-api-openapi.yml
- filename: journeyed-org-llms-full-txt-api-openapi.yml
  format: yaml
  label: journeyed-org Llms Full.txt API
  slug: journeyed-org-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-llms-full-txt-api-openapi.yml
- filename: journeyed-org-llms-txt-api-openapi.yml
  format: yaml
  label: journeyed-org Llms.txt API
  slug: journeyed-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/journeyed-org/openapi/journeyed-org-llms-txt-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: journeyed-org Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'journeyed-org exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: journeyed-org
provider_slug: journeyed-org
slug: journeyed-org-agentic-access
source_filename: journeyed-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/journeyed-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /answers.json\n  method: get\n  operationId: listAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{market}.json\n  method: get\n  operationId: getHotelsMarketHub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/hotels/{market}/anchors.json\n  method:\
  \ get\n  operationId: getHotelsAnchorIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/hotels/{market}/facts/{anchor}.json\n  method: get\n  operationId: getHotelsAnchorFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/hotels/{market}/facts.json\n  method: get\n  operationId: getHotelsFactIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/hotels/{market}/places.json\n  method: get\n  operationId: getHotelsPlaceDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{market}/questions.json\n  method: get\n  operationId: getHotelsQuestionIndex\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{market}/{question}.json\n  method: get\n  operationId: getHotelsQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{market}/{question}.md\n  method: get\n  operationId: getHotelsQuestionMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{market}/anchors/{anchor}.json\n  method: get\n  operationId: getHotelsAnchorHub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotel/{place}.json\n  method: get\n  operationId: getHotel\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotel/{place}.md\n  method: get\n  operationId: getHotelMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/journeyed-org/agentic-access/journeyed-org-agentic-access.yml
summary_line: 14 operations
tags:
- Hotels
- Travel Guides
- Neighborhood Guides
- Data Reports
---
