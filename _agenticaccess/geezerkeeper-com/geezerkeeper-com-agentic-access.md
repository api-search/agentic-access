---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: geezerkeeper-com-reference-data-api-openapi.yml
  format: yaml
  label: GeezerKeeper Reference data API
  slug: geezerkeeper-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geezerkeeper-com/openapi/geezerkeeper-com-reference-data-api-openapi.yml
- filename: geezerkeeper-com-reported-numbers-json-api-openapi.yml
  format: yaml
  label: GeezerKeeper Reported Numbers.json API
  slug: geezerkeeper-com-reported-numbers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geezerkeeper-com/openapi/geezerkeeper-com-reported-numbers-json-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GeezerKeeper Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'GeezerKeeper exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GeezerKeeper
provider_slug: geezerkeeper-com
slug: geezerkeeper-com-agentic-access
source_filename: geezerkeeper-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/geezerkeeper-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /routes.json\n  method: get\n  operationId: getReferralExitRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referral-deadlines.json\n  method: get\n  operationId: getDuplicateReferralDeadlines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reported-numbers.json\n\
  \  method: get\n  operationId: getReportedNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reported-numbers.csv\n  method: get\n  operationId: getReportedNumbersCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.json\n  method: get\n  operationId: getReportedNumberJsonFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getReportedNumberAtomFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-templates.json\n  method: get\n  operationId: getPrivacySafeRequestTemplates\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offer.json\n  method: get\n  operationId: getGeezerKeeperOfferFit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geezerkeeper-com/agentic-access/geezerkeeper-com-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Senior Care
- Privacy
- Software
- Automation
---
