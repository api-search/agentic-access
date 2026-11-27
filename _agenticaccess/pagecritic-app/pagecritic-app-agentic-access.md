---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: pagecritic-app-audit-api-openapi.yml
  format: yaml
  label: PageCritic Audit API
  slug: pagecritic-app-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-audit-api-openapi.yml
- filename: pagecritic-app-credits-api-openapi.yml
  format: yaml
  label: PageCritic Credits API
  slug: pagecritic-app-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-credits-api-openapi.yml
- filename: pagecritic-app-keys-api-openapi.yml
  format: yaml
  label: PageCritic Keys API
  slug: pagecritic-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-keys-api-openapi.yml
- filename: pagecritic-app-readiness-api-openapi.yml
  format: yaml
  label: PageCritic Readiness API
  slug: pagecritic-app-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-readiness-api-openapi.yml
- filename: pagecritic-app-recheck-api-openapi.yml
  format: yaml
  label: PageCritic Recheck API
  slug: pagecritic-app-recheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagecritic-app/openapi/pagecritic-app-recheck-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PageCritic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/credits
operation_count: 7
overview: 'PageCritic exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PageCritic
provider_slug: pagecritic-app
slug: pagecritic-app-agentic-access
source_filename: pagecritic-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pagecritic-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/audit\n  method: post\n  operationId: auditLandingPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audit/{id}\n  method: get\n  operationId: getAudit\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/readiness\n  method: get\n  operationId: checkAiReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/me\n  method: get\n  operationId: getApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: post\n  operationId: buyCredits\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/recheck\n  method: post\n  operationId: recheckLandingPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pagecritic-app/agentic-access/pagecritic-app-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Artificial Intelligence
- Landing Pages
- Audit
- Software-as-a-Service
---
