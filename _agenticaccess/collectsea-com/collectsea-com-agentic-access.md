---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: collectsea-com-analyze-api-openapi.yml
  format: yaml
  label: CollectSEA Analyze API
  slug: collectsea-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-analyze-api-openapi.yml
- filename: collectsea-com-app-context-api-openapi.yml
  format: yaml
  label: CollectSEA App Context API
  slug: collectsea-com-app-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-app-context-api-openapi.yml
- filename: collectsea-com-benchmark-api-openapi.yml
  format: yaml
  label: CollectSEA Benchmark API
  slug: collectsea-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-benchmark-api-openapi.yml
- filename: collectsea-com-feedback-api-openapi.yml
  format: yaml
  label: CollectSEA Feedback API
  slug: collectsea-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-feedback-api-openapi.yml
- filename: collectsea-com-frameworks-api-openapi.yml
  format: yaml
  label: CollectSEA Frameworks API
  slug: collectsea-com-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-frameworks-api-openapi.yml
- filename: collectsea-com-health-api-openapi.yml
  format: yaml
  label: CollectSEA Health API
  slug: collectsea-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-health-api-openapi.yml
- filename: collectsea-com-impact-api-openapi.yml
  format: yaml
  label: CollectSEA Impact API
  slug: collectsea-com-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-impact-api-openapi.yml
- filename: collectsea-com-incidents-api-openapi.yml
  format: yaml
  label: CollectSEA Incidents API
  slug: collectsea-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-incidents-api-openapi.yml
- filename: collectsea-com-patterns-api-openapi.yml
  format: yaml
  label: CollectSEA Patterns API
  slug: collectsea-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-patterns-api-openapi.yml
- filename: collectsea-com-stats-api-openapi.yml
  format: yaml
  label: CollectSEA Stats API
  slug: collectsea-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collectsea-com/openapi/collectsea-com-stats-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CollectSEA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback
operation_count: 11
overview: 'CollectSEA exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CollectSEA
provider_slug: collectsea-com
slug: collectsea-com-agentic-access
source_filename: collectsea-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/collectsea-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 3\n    connected: 8\n  by_consequence:\n    write: 2\n    read: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/app-context\n  method: post\n  operationId: importAppContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analyze\n  method: post\n  operationId: analyzeDesign\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incidents/{id}\n  method: get\n  operationId: getIncident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/patterns\n  method: get\n  operationId: listFailurePatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/frameworks\n  method: get\n  operationId: listFrameworks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/impact\n  method: get\n  operationId: getImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/benchmark\n  method: get\n  operationId: getBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feedback\n  method: post\n  operationId: sendFeedback\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/collectsea-com/agentic-access/collectsea-com-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- Software Reliability
- Security
- Incident Analysis
- AI Agents
- Secure By Design
- MCP
- Open Data
---
