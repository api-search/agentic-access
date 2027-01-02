---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: hireanagent-dev-agents-api-openapi.yml
  format: yaml
  label: Hire an Agent Agents API
  slug: hireanagent-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-agents-api-openapi.yml
- filename: hireanagent-dev-discover-api-openapi.yml
  format: yaml
  label: Hire an Agent Discover API
  slug: hireanagent-dev-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-discover-api-openapi.yml
- filename: hireanagent-dev-health-api-openapi.yml
  format: yaml
  label: Hire an Agent Health API
  slug: hireanagent-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-health-api-openapi.yml
- filename: hireanagent-dev-service-feedback-api-openapi.yml
  format: yaml
  label: Hire an Agent Service Feedback API
  slug: hireanagent-dev-service-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-service-feedback-api-openapi.yml
- filename: hireanagent-dev-specialists-api-openapi.yml
  format: yaml
  label: Hire an Agent Specialists API
  slug: hireanagent-dev-specialists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireanagent-dev/openapi/hireanagent-dev-specialists-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hire an Agent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /specialists/readiness/api/run
operation_count: 9
overview: 'Hire an Agent exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hire an Agent
provider_slug: hireanagent-dev
slug: hireanagent-dev-agentic-access
source_filename: hireanagent-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/hireanagent-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 6\n    connected: 3\n  by_consequence:\n    write: 5\n    physical: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/service-feedback\n  method: post\n  operationId: submitServiceFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specialists/links/api/run\n  method: post\n  operationId: link_audit\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specialists/sources/api/run\n  method: post\n  operationId: source_support\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specialists/handbook/api/run\n  method: post\n  operationId: handbook_qa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specialists/readiness/api/run\n\
  \  method: post\n  operationId: agent_readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specialists/briefing/api/run\n  method: post\n  operationId: briefing_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/discover\n  method: post\n  operationId: discoverAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}\n  method: get\n\
  \  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hireanagent-dev/agentic-access/hireanagent-dev-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Company
- AI Agents
- A2A
- Agent Directory
- MCP
- Research
- Link-checking
- Fact Checking
---
