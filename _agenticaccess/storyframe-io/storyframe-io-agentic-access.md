---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: storyframe-io-agent-api-api-openapi.yml
  format: yaml
  label: StoryFrame Agent API
  slug: storyframe-io-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyframe-io/openapi/storyframe-io-agent-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StoryFrame Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/jobs/{job_id}/retry
operation_count: 9
overview: 'StoryFrame exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StoryFrame
provider_slug: storyframe-io
slug: storyframe-io-agentic-access
source_filename: storyframe-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/storyframe-io-openapi-agent.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 7\n    connected: 2\n  by_consequence:\n    write: 6\n    read: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent/quick-analyze\n  method: post\n  operationId: quick_analyze_api_v1_agent_quick_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/r/{analysis_id}\n  method: get\n\
  \  operationId: follow_cta_api_v1_agent_r__analysis_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/generate-plan\n  method: post\n  operationId: generate_plan_api_v1_agent_generate_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/generate-prompt\n  method: post\n  operationId: generate_prompt_api_v1_agent_generate_prompt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/agent/jobs/{job_id}\n  method: get\n  operationId: fetch_job_api_v1_agent_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/paid/quick-analyze\n  method: post\n  operationId: paid_quick_analyze_api_v1_agent_paid_quick_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/paid/generate-plan\n  method: post\n  operationId: paid_generate_plan_api_v1_agent_paid_generate_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/paid/generate-prompt\n  method: post\n  operationId: paid_generate_prompt_api_v1_agent_paid_generate_prompt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/jobs/{job_id}/retry\n  method: post\n  operationId: retry_job_api_v1_agent_jobs__job_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/storyframe-io/agentic-access/storyframe-io-agentic-access.yml
summary_line: 9 operations · 7 acting
tags:
- Market Signals
- Startup Resources
- Credit Pricing
---
