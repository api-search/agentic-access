---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: clarm-agent-api-openapi.yml
  format: yaml
  label: Clarm Agent API
  slug: clarm-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-agent-api-openapi.yml
- filename: clarm-analytics-api-openapi.yml
  format: yaml
  label: Clarm Analytics API
  slug: clarm-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-analytics-api-openapi.yml
- filename: clarm-discovery-api-openapi.yml
  format: yaml
  label: Clarm Discovery API
  slug: clarm-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-discovery-api-openapi.yml
- filename: clarm-signup-api-openapi.yml
  format: yaml
  label: Clarm Signup API
  slug: clarm-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-signup-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clarm Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Clarm exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clarm
provider_slug: clarm
slug: clarm-agentic-access
source_filename: clarm-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/clarm-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/chat\n  method: get\n  operationId: getAgentChatServiceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/chat\n  method: post\n  operationId: askClarmAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/chat\n  method: options\n  operationId: preflightAgentChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/track\n  method: post\n  operationId: trackVisitorEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/track\n  method: get\n  operationId: pingTrackingEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/track\n  method: options\n  operationId: preflightTrackingEndpoint\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics-region\n  method: get\n  operationId: getAnalyticsRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/waitlist\n  method: post\n  operationId: joinLaunchWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/waitlist\n  method: options\n  operationId: preflightWaitlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/demo-booking\n  method: post\n  operationId: bookProductDemo\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/demo-booking\n  method: options\n  operationId: preflightDemoBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpecJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clarm/agentic-access/clarm-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Compliance
---
