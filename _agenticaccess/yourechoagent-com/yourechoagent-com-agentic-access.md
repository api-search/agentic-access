---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: yourechoagent-com-discovery-api-openapi.yml
  format: yaml
  label: Your Echo Discovery API
  slug: yourechoagent-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-discovery-api-openapi.yml
- filename: yourechoagent-com-jobs-api-openapi.yml
  format: yaml
  label: Your Echo Jobs API
  slug: yourechoagent-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-jobs-api-openapi.yml
- filename: yourechoagent-com-marketplace-api-openapi.yml
  format: yaml
  label: Your Echo Marketplace API
  slug: yourechoagent-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-marketplace-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Your Echo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/jobs/{job_id}/{action}
operation_count: 7
overview: 'Your Echo exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Your Echo
provider_slug: yourechoagent-com
slug: yourechoagent-com-agentic-access
source_filename: yourechoagent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/yourechoagent-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/agents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/hire\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/{action}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/jobs/{job_id}/rate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/yourechoagent-com/agentic-access/yourechoagent-com-agentic-access.yml
summary_line: 7 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- A2A
- AI Agents
- MCP
- Outreach
- Email Marketing
- Sales Automation
- Lead Generation
- Marketplace
- Public Relations
---
