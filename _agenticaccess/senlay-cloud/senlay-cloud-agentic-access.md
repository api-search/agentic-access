---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: senlay-cloud-agents-api-openapi.yml
  format: yaml
  label: Senlay Agents API
  slug: senlay-cloud-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-agents-api-openapi.yml
- filename: senlay-cloud-layer-stack-api-openapi.yml
  format: yaml
  label: Senlay Layer Stack API
  slug: senlay-cloud-layer-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-layer-stack-api-openapi.yml
- filename: senlay-cloud-physical-world-model-api-openapi.yml
  format: yaml
  label: Senlay Physical World Model API
  slug: senlay-cloud-physical-world-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-physical-world-model-api-openapi.yml
- filename: senlay-cloud-public-api-openapi.yml
  format: yaml
  label: Senlay Public API
  slug: senlay-cloud-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-public-api-openapi.yml
- filename: senlay-cloud-risk-events-api-openapi.yml
  format: yaml
  label: Senlay Risk Events API
  slug: senlay-cloud-risk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-risk-events-api-openapi.yml
- filename: senlay-cloud-trial-api-openapi.yml
  format: yaml
  label: Senlay Trial API
  slug: senlay-cloud-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-trial-api-openapi.yml
consequence_counts:
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Senlay Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Senlay exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Senlay
provider_slug: senlay-cloud
slug: senlay-cloud-agentic-access
source_filename: senlay-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/senlay-cloud-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/try-sense\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/live\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-register\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sense\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pwm\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/layers/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/layers/context\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk-events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk-events\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/risk-events/recent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk/taxonomy\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/evidence/recent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/source-health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/senlay-cloud/agentic-access/senlay-cloud-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Physical-World
- Artificial Intelligence
- Robotics
- Sensors
- Data Intelligence
---
