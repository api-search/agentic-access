---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: n9t2-com-agent-api-openapi.yml
  format: yaml
  label: N9T2 Agent API
  slug: n9t2-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-agent-api-openapi.yml
- filename: n9t2-com-bridge-api-openapi.yml
  format: yaml
  label: N9T2 Bridge API
  slug: n9t2-com-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-bridge-api-openapi.yml
- filename: n9t2-com-gateway-api-openapi.yml
  format: yaml
  label: N9T2 Gateway API
  slug: n9t2-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-gateway-api-openapi.yml
- filename: n9t2-com-health-api-openapi.yml
  format: yaml
  label: N9T2 Health API
  slug: n9t2-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-health-api-openapi.yml
- filename: n9t2-com-pricing-api-openapi.yml
  format: yaml
  label: N9T2 Pricing API
  slug: n9t2-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-pricing-api-openapi.yml
- filename: n9t2-com-stats-api-openapi.yml
  format: yaml
  label: N9T2 Stats API
  slug: n9t2-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-stats-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: N9T2 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bridge/payment
operation_count: 12
overview: 'N9T2 exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: N9T2
provider_slug: n9t2-com
slug: n9t2-com-agentic-access
source_filename: n9t2-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/n9t2-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    physical: 1\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: pricing_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n\
  \  operationId: stats_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/receipt/{quote_id}\n  method: get\n  operationId: commercial_receipt_bridge_receipt__quote_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/payment\n  method: post\n  operationId: bridge_payment_bridge_payment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bridge/quote\n  method: post\n  operationId: bridge_quote_bridge_quote_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bridge/execute\n  method: post\n  operationId: bridge_execute_bridge_execute_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/manifest\n  method: get\n  operationId: agent_manifest_agent_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/resolve\n  method: post\n  operationId: agent_resolve_agent_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway/execute\n  method: post\n  operationId: gateway_execute_gateway_execute_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway/route\n  method: post\n  operationId: gateway_route_gateway_route_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gateway/search\n  method: post\n  operationId: gateway_search_gateway_search_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/n9t2-com/agentic-access/n9t2-com-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Music
- Blockchain
- Creator Economy
- XRP
- Decentralized Finance
---
