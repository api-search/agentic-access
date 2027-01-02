---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: google-admob-accounts-api-openapi.yml
  format: yaml
  label: Google AdMob Accounts API
  slug: google-admob-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-admob/openapi/google-admob-accounts-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google AdMob Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Google AdMob exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google AdMob
provider_slug: google-admob
slug: google-admob-agentic-access
source_filename: google-admob-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-admob-accounts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts/{accountsId}\n  method: get\n  operationId: admob.accounts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n    - https://www.googleapis.com/auth/admob.report\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: admob.accounts.list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n    - https://www.googleapis.com/auth/admob.report\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}/mediationReport:generate\n  method: post\n  operationId: admob.accounts.mediationReport.generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n    - https://www.googleapis.com/auth/admob.report\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/networkReport:generate\n  method: post\n  operationId: admob.accounts.networkReport.generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n\
  \    - https://www.googleapis.com/auth/admob.report\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountsId}/adUnits\n  method: get\n  operationId: admob.accounts.adUnits.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountsId}/apps\n  method: get\n  operationId: admob.accounts.apps.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/admob.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-admob/agentic-access/google-admob-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Ad Mediation
- AdMob
- Advertising
- App Monetization
- Mobile Advertising
- Mobile App
- Reports
- Reporting
---
