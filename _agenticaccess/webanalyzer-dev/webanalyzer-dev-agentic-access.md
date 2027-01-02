---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: webanalyzer-dev-analyses-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyses API
  slug: webanalyzer-dev-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyses-api-openapi.yml
- filename: webanalyzer-dev-analyze-api-openapi.yml
  format: yaml
  label: WebAnalyzer Analyze API
  slug: webanalyzer-dev-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-analyze-api-openapi.yml
- filename: webanalyzer-dev-leaderboard-api-openapi.yml
  format: yaml
  label: WebAnalyzer Leaderboard API
  slug: webanalyzer-dev-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-leaderboard-api-openapi.yml
- filename: webanalyzer-dev-sandbox-api-openapi.yml
  format: yaml
  label: WebAnalyzer Sandbox API
  slug: webanalyzer-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-sandbox-api-openapi.yml
- filename: webanalyzer-dev-webanalyzer-api-api-openapi.yml
  format: yaml
  label: WebAnalyzer WebAnalyzer API
  slug: webanalyzer-dev-webanalyzer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanalyzer-dev/openapi/webanalyzer-dev-webanalyzer-api-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WebAnalyzer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'WebAnalyzer exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WebAnalyzer
provider_slug: webanalyzer-dev
slug: webanalyzer-dev-agentic-access
source_filename: webanalyzer-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/webanalyzer-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analyze\n  method: post\n  operationId: analyzeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyses\n  method: post\n  operationId: startAnalysisJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyses/{id}\n  method: get\n  operationId: getAnalysisJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analyses/batch\n  method: post\n  operationId: startAnalysisJobsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/sandbox/analyze\n  method: post\n  operationId: sandboxAnalyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/webanalyzer-dev/agentic-access/webanalyzer-dev-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Web Analytics
- SEO
- Performance
- Accessibility
- AI Readiness
---
