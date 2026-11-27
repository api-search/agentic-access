---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 34
api_specs:
- filename: odei-ai-agent-access-api-openapi.yml
  format: yaml
  label: ODEI Agent Access API
  slug: odei-ai-agent-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-agent-access-api-openapi.yml
- filename: odei-ai-bidwall-api-openapi.yml
  format: yaml
  label: ODEI Bidwall API
  slug: odei-ai-bidwall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-bidwall-api-openapi.yml
- filename: odei-ai-blink-api-openapi.yml
  format: yaml
  label: ODEI Blink API
  slug: odei-ai-blink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-blink-api-openapi.yml
- filename: odei-ai-context-api-openapi.yml
  format: yaml
  label: ODEI Context API
  slug: odei-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-context-api-openapi.yml
- filename: odei-ai-health-api-openapi.yml
  format: yaml
  label: ODEI Health API
  slug: odei-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-health-api-openapi.yml
- filename: odei-ai-intake-api-openapi.yml
  format: yaml
  label: ODEI Intake API
  slug: odei-ai-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-intake-api-openapi.yml
- filename: odei-ai-integrations-api-openapi.yml
  format: yaml
  label: ODEI Integrations API
  slug: odei-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-integrations-api-openapi.yml
- filename: odei-ai-mcp-api-openapi.yml
  format: yaml
  label: ODEI MCP API
  slug: odei-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-mcp-api-openapi.yml
- filename: odei-ai-openapi-json-api-openapi.yml
  format: yaml
  label: ODEI Openapi.json API
  slug: odei-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-openapi-json-api-openapi.yml
- filename: odei-ai-openapi-v2-yaml-api-openapi.yml
  format: yaml
  label: ODEI Openapi V2.yaml API
  slug: odei-ai-openapi-v2-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-openapi-v2-yaml-api-openapi.yml
- filename: odei-ai-revenue-api-openapi.yml
  format: yaml
  label: ODEI Revenue API
  slug: odei-ai-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-revenue-api-openapi.yml
- filename: odei-ai-site-metrics-api-openapi.yml
  format: yaml
  label: ODEI Site Metrics API
  slug: odei-ai-site-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-site-metrics-api-openapi.yml
- filename: odei-ai-token-api-openapi.yml
  format: yaml
  label: ODEI Token API
  slug: odei-ai-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-token-api-openapi.yml
- filename: odei-ai-well-known-api-openapi.yml
  format: yaml
  label: ODEI .well Known API
  slug: odei-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-well-known-api-openapi.yml
- filename: odei-ai-worldmodel-api-openapi.yml
  format: yaml
  label: ODEI Worldmodel API
  slug: odei-ai-worldmodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odei-ai/openapi/odei-ai-worldmodel-api-openapi.yml
consequence_counts:
  physical: 1
  read: 34
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ODEI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-access/claim
operation_count: 39
overview: 'ODEI exposes 39 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ODEI
provider_slug: odei-ai
slug: odei-ai-agentic-access
source_filename: odei-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/odei-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 34\n    acting: 5\n  by_consequence:\n    read: 34\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi-v2.yaml\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/odei-base-capabilities.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-access/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-access/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-access/claim\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-access/claims/{claimId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/context\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/site-metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/worldmodel\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/worldmodel/public-projection\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/worldmodel/live\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/worldmodel/render\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/worldmodel/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intake/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intake/recent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intake/{intakeId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intake/{intakeId}/capsule\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intake\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/token/price\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/holders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/holders-map\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/holder-status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/holders-map-temporal\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/giza/base-snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/moltlaunch\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blink/guardrail\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blink/worldmodel\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bidwall/balance\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bidwall/eth-price\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bidwall/snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bidwall/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/odei-ai/agentic-access/odei-ai-agentic-access.yml
summary_line: 39 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- Personal Data
- Platform
- Cloud
- Desktop
---
