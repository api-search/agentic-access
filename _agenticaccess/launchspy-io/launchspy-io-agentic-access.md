---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: launchspy-io-ads-api-openapi.yml
  format: yaml
  label: LaunchSpy Ads API
  slug: launchspy-io-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-ads-api-openapi.yml
- filename: launchspy-io-analysis-api-openapi.yml
  format: yaml
  label: LaunchSpy Analysis API
  slug: launchspy-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-analysis-api-openapi.yml
- filename: launchspy-io-creators-api-openapi.yml
  format: yaml
  label: LaunchSpy Creators API
  slug: launchspy-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-creators-api-openapi.yml
- filename: launchspy-io-funnels-api-openapi.yml
  format: yaml
  label: LaunchSpy Funnels API
  slug: launchspy-io-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-funnels-api-openapi.yml
- filename: launchspy-io-markets-api-openapi.yml
  format: yaml
  label: LaunchSpy Markets API
  slug: launchspy-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-markets-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LaunchSpy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'LaunchSpy exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LaunchSpy
provider_slug: launchspy-io
slug: launchspy-io-agentic-access
source_filename: launchspy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/launchspy-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /creators\n  method: get\n  operationId: searchCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{slug}\n  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads\n  method: get\n  operationId: searchAds\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funnels\n  method: get\n  operationId: searchFunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funnels/{funnel_id}\n  method: get\n  operationId: getFunnel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{slug}/strategy\n  method: get\n  operationId: getCreatorStrategy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rising-creators\n  method: get\n  operationId: listRisingCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /top-ads\n  method: get\n  operationId: listTopAds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyze\n  method: get\n  operationId: analyzeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/launchspy-io/agentic-access/launchspy-io-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Creator Economy
- Funnels
- MCP
---
