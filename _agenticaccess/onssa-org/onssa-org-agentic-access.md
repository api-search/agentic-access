---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: onssa-org-agent-api-openapi.yml
  format: yaml
  label: Onça Agent API
  slug: onssa-org-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onssa-org/openapi/onssa-org-agent-api-openapi.yml
- filename: onssa-org-ask-api-openapi.yml
  format: yaml
  label: Onça Ask API
  slug: onssa-org-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onssa-org/openapi/onssa-org-ask-api-openapi.yml
- filename: onssa-org-feed-api-openapi.yml
  format: yaml
  label: Onça Feed API
  slug: onssa-org-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onssa-org/openapi/onssa-org-feed-api-openapi.yml
consequence_counts:
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Onça Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Onça exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Onça
provider_slug: onssa-org
slug: onssa-org-agentic-access
source_filename: onssa-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/onssa-org-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 2\n    connected: 1\n  by_consequence:\n    write: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent/ask\n  method: post\n  operationId: v1_agent_ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ask\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feed\n  method: get\n  operationId: feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/onssa-org/agentic-access/onssa-org-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Finance
- Software-as-a-Service
- Competitive Intelligence
- Brazil
- B2B
---
