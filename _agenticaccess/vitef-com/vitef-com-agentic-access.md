---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 14
api_specs:
- filename: vitef-com-b2b-v1-api-openapi.yml
  format: yaml
  label: Vitef B2B (v1) API
  slug: vitef-com-b2b-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitef-com/openapi/vitef-com-b2b-v1-api-openapi.yml
consequence_counts:
  read: 14
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vitef Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Vitef exposes 25 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vitef
provider_slug: vitef-com
slug: vitef-com-agentic-access
source_filename: vitef-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vitef-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 11\n    connected: 14\n  by_consequence:\n    write: 11\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ai/fill\n  method: post\n  operationId: v1AiFill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ai:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/letters\n  method: post\n  operationId: v1AiLetters\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - ai:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/tools/{slug}\n  method: post\n  operationId: v1AiTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ai:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calculators/{slug}/compute\n  method: post\n  operationId: v1Compute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalogue:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/catalogue\n  method: get\n  operationId: v1GetCatalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalogue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: v1SearchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{siret}\n  method: get\n  operationId: v1GetCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/expenses/settle\n  method: post\n  operationId: v1SettleExpenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalogue:read\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fuel/prices\n  method: get\n  operationId: v1GetFuelPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel/stations\n  method: get\n  operationId: v1SearchFuelStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/addresses\n  method: get\n  operationId: v1SearchAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/cities\n  method: get\n  operationId: v1SearchCities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/letters/{slug}\n  method: get\n  operationId: v1GetLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalogue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/letters/{slug}/pdf\n  method: post\n  operationId: v1LetterPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - letters:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/letters/{slug}/render\n  method: post\n  operationId: v1RenderLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalogue:read\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailings\n  method: post\n  operationId: v1CreateMailing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mailings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailings\n  method: get\n  operationId: v1ListMailings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mailings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailings/{id}\n  method: get\n  operationId: v1GetMailing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mailings:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailings/{id}/proofs/{kind}\n  method: get\n  operationId: v1GetMailingProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - mailings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes/{slug}/estimate\n  method: post\n  operationId: v1EstimateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalogue:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: post\n  operationId: v1CreateServiceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - requests:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: get\n  operationId: v1ListServiceRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/routes\n  method: get\n  operationId: v1ComputeRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: v1Search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalogue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test/mailings/{id}/advance\n  method: post\n  operationId: v1TestAdvanceMailing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - mailings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vitef-com/agentic-access/vitef-com-agentic-access.yml
summary_line: 25 operations · 11 acting
tags:
- Company
---
