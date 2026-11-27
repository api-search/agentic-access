---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: lance-app-lance-appicon-api-openapi.yml
  format: yaml
  label: Lance Lance.appicon API
  slug: lance-app-lance-appicon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-appicon-api-openapi.yml
- filename: lance-app-lance-appstore-api-openapi.yml
  format: yaml
  label: Lance Lance.appstore API
  slug: lance-app-lance-appstore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-appstore-api-openapi.yml
- filename: lance-app-lance-artifacts-api-openapi.yml
  format: yaml
  label: Lance Lance.artifacts API
  slug: lance-app-lance-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-artifacts-api-openapi.yml
- filename: lance-app-lance-chat-api-openapi.yml
  format: yaml
  label: Lance Lance.chat API
  slug: lance-app-lance-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-chat-api-openapi.yml
- filename: lance-app-lance-health-api-openapi.yml
  format: yaml
  label: Lance Lance.health API
  slug: lance-app-lance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-health-api-openapi.yml
- filename: lance-app-lance-history-api-openapi.yml
  format: yaml
  label: Lance Lance.history API
  slug: lance-app-lance-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-history-api-openapi.yml
- filename: lance-app-lance-status-api-openapi.yml
  format: yaml
  label: Lance Lance.status API
  slug: lance-app-lance-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-status-api-openapi.yml
- filename: lance-app-lance-token-api-openapi.yml
  format: yaml
  label: Lance Lance.token API
  slug: lance-app-lance-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lance-app/openapi/lance-app-lance-token-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/appicon/checkout
operation_count: 16
overview: 'Lance exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lance
provider_slug: lance-app
slug: lance-app-agentic-access
source_filename: lance-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/lance-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: health.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/chat\n  method: post\n  operationId: lance.chat.chat.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/org/{org_id}/chat_history\n  method: get\n  operationId: lance.history.history.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/agent_status\n  method: get\n  operationId: lance.status.status.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/appstore_teams\n  method: get\n  operationId: lance.appstore.appstore.teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/asc_team/{team_id}/bundles\n  method: get\n  operationId: lance.appstore.appstore.bundles\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/asc_team/{team_id}/bundles/{bundle_id}/status\n  method: get\n  operationId: lance.appstore.appstore.bundleStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/asc_team/{team_id}/jwt\n  method: get\n  operationId: lance.appstore.appstore.jwt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org/{org_id}/artifacts\n  method: post\n  operationId: lance.artifacts.artifacts.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/token/{id}\n  method: get\n  operationId: token.fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appicon/quota\n  method: get\n  operationId: appicon.quota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appicon/register-email\n  method: post\n  operationId: appicon.registerEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appicon/claim-signup-credits\n  method: post\n  operationId: appicon.claimSignupCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appicon/checkout\n  method: post\n  operationId: appicon.checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appicon/jobs\n  method: post\n  operationId: appicon.jobCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appicon/jobs/{job_id}\n  method:\
  \ get\n  operationId: appicon.jobGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lance-app/agentic-access/lance-app-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Artificial Intelligence
- App Store
- Automation
- iOS
- MCP
---
