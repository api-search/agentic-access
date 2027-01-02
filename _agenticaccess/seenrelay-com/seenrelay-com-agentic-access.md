---
acting_count: 5
action_class_counts:
  acting: 5
api_specs:
- filename: seenrelay-com-adoption-report-api-openapi.yml
  format: yaml
  label: SeenRelay Adoption Report API
  slug: seenrelay-com-adoption-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenrelay-com/openapi/seenrelay-com-adoption-report-api-openapi.yml
- filename: seenrelay-com-check-api-openapi.yml
  format: yaml
  label: SeenRelay Check API
  slug: seenrelay-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenrelay-com/openapi/seenrelay-com-check-api-openapi.yml
- filename: seenrelay-com-observe-api-openapi.yml
  format: yaml
  label: SeenRelay Observe API
  slug: seenrelay-com-observe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenrelay-com/openapi/seenrelay-com-observe-api-openapi.yml
- filename: seenrelay-com-readiness-api-openapi.yml
  format: yaml
  label: SeenRelay Readiness API
  slug: seenrelay-com-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenrelay-com/openapi/seenrelay-com-readiness-api-openapi.yml
consequence_counts:
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SeenRelay Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'SeenRelay exposes 5 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SeenRelay
provider_slug: seenrelay-com
slug: seenrelay-com-agentic-access
source_filename: seenrelay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/seenrelay-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 5\n  by_consequence:\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check\n  method: post\n  operationId: checkFactFreshness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/observe\n  method: post\n  operationId: observeFact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/adoption-report\n  method: post\n  operationId: shareAdoptionReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /readiness/audit\n  method: post\n  operationId: auditAiVisitReadiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /readiness/audit/v2\n  method: post\n  operationId: auditAiSiteReadinessV2\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/seenrelay-com/agentic-access/seenrelay-com-agentic-access.yml
summary_line: 5 operations · 5 acting
tags:
- Machine Learning
- Data Validation
- OpenAPI
- MCP
- Free
---
