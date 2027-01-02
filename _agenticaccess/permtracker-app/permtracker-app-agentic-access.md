---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 18
api_specs:
- filename: permtracker-app-account-api-openapi.yml
  format: yaml
  label: PERM Tracker Account API
  slug: permtracker-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-account-api-openapi.yml
- filename: permtracker-app-cases-api-openapi.yml
  format: yaml
  label: PERM Tracker Cases API
  slug: permtracker-app-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-cases-api-openapi.yml
- filename: permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
  format: yaml
  label: PERM Tracker Employers, law firms and occupations API
  slug: permtracker-app-employers-law-firms-and-occupations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
- filename: permtracker-app-exports-api-openapi.yml
  format: yaml
  label: PERM Tracker Exports API
  slug: permtracker-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-exports-api-openapi.yml
- filename: permtracker-app-lookups-api-openapi.yml
  format: yaml
  label: PERM Tracker Lookups API
  slug: permtracker-app-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-lookups-api-openapi.yml
- filename: permtracker-app-timing-api-openapi.yml
  format: yaml
  label: PERM Tracker Timing API
  slug: permtracker-app-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-timing-api-openapi.yml
- filename: permtracker-app-visa-bulletin-api-openapi.yml
  format: yaml
  label: PERM Tracker Visa bulletin API
  slug: permtracker-app-visa-bulletin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-visa-bulletin-api-openapi.yml
- filename: permtracker-app-webhooks-api-openapi.yml
  format: yaml
  label: PERM Tracker Webhooks API
  slug: permtracker-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-webhooks-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PERM Tracker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /watches/{target}
operation_count: 22
overview: 'PERM Tracker exposes 22 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PERM Tracker
provider_slug: permtracker-app
slug: permtracker-app-agentic-access
source_filename: permtracker-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/permtracker-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 18\n    acting: 4\n  by_consequence:\n    read: 18\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /cases/{caseNumber}\n  method: get\n  operationId: getCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases\n  method: get\n  operationId: findCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimate\n  method:\
  \ get\n  operationId: estimateDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queue\n  method: get\n  operationId: getQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visa-bulletin\n  method: get\n  operationId: getVisaBulletin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employers\n  method: get\n  operationId: searchEmployers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employers/{slug}\n  method: get\n  operationId: getEmployer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /law-firms\n  method: get\n  operationId: searchLawFirms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /law-firms/{slug}\n  method: get\n  operationId: getLawFirm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /occupations\n  method: get\n  operationId: searchOccupations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /occupations/{slug}\n  method: get\n  operationId: getOccupation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup/employer\n  method: get\n  operationId: lookupEmployer\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup/soc\n  method: get\n  operationId: lookupSoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{kind}\n  method: get\n  operationId: exportRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches\n  method: get\n  operationId: listWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watches\n  method: post\n  operationId: createWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches/{target}\n\
  \  method: delete\n  operationId: deleteWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/permtracker-app/agentic-access/permtracker-app-agentic-access.yml
summary_line: 22 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Immigration
- Tools
- Free
- Data
---
