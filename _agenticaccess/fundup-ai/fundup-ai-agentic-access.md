---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 22
api_specs:
- filename: fundup-ai-account-api-openapi.yml
  format: yaml
  label: Fundup AI Account API
  slug: fundup-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-account-api-openapi.yml
- filename: fundup-ai-companies-api-openapi.yml
  format: yaml
  label: Fundup AI Companies API
  slug: fundup-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-companies-api-openapi.yml
- filename: fundup-ai-legacy-api-openapi.yml
  format: yaml
  label: Fundup AI Legacy API
  slug: fundup-ai-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-legacy-api-openapi.yml
- filename: fundup-ai-signals-api-openapi.yml
  format: yaml
  label: Fundup AI Signals API
  slug: fundup-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-signals-api-openapi.yml
- filename: fundup-ai-webhooks-api-openapi.yml
  format: yaml
  label: Fundup AI Webhooks API
  slug: fundup-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fundup AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/test
operation_count: 23
overview: 'Fundup AI exposes 23 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fundup AI
provider_slug: fundup-ai
slug: fundup-ai-agentic-access
source_filename: fundup-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fundup-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 22\n    acting: 1\n  by_consequence:\n    read: 22\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fundings\n  method: get\n  operationId: searchFundings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/similar\n  method:\
  \ get\n  operationId: similarToSeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/contacts\n  method: get\n  operationId: getCompanyContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/similar\n  method: get\n  operationId: similarCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/outreach-context\n  method: get\n  operationId: getOutreachContext\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icp-matches\n  method: get\n  operationId: icpMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/triggers\n  method: get\n  operationId: listTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filters\n  method: get\n  operationId: getFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/companies\n  method: get\n  operationId: legacy__api_v1_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{id}\n  method: get\n  operationId: legacy__api_v1_companies_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{id}/contacts\n  method: get\n  operationId: legacy__api_v1_companies_id_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{id}/tech-stack\n  method: get\n  operationId: legacy__api_v1_companies_id_tech_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundings\n\
  \  method: get\n  operationId: legacy__api_v1_fundings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filters\n  method: get\n  operationId: legacy__api_v1_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: legacy__api_v1_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: legacy__api_v1_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fundup-ai/agentic-access/fundup-ai-agentic-access.yml
summary_line: 23 operations · 1 acting
tags:
- Company
- Funding Data
- Sales Intelligence
- Lead Generation
- B2B Data
- MCP
- Webhook
- Startups
---
