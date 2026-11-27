---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: coronet-one-confirm-checkout-api-openapi.yml
  format: yaml
  label: Coronet Arcade Confirm Checkout API
  slug: coronet-one-confirm-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronet-one/openapi/coronet-one-confirm-checkout-api-openapi.yml
- filename: coronet-one-create-checkout-api-openapi.yml
  format: yaml
  label: Coronet Arcade Create Checkout API
  slug: coronet-one-create-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronet-one/openapi/coronet-one-create-checkout-api-openapi.yml
- filename: coronet-one-mcp-api-openapi.yml
  format: yaml
  label: Coronet Arcade MCP API
  slug: coronet-one-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronet-one/openapi/coronet-one-mcp-api-openapi.yml
- filename: coronet-one-restore-purchase-api-openapi.yml
  format: yaml
  label: Coronet Arcade Restore Purchase API
  slug: coronet-one-restore-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronet-one/openapi/coronet-one-restore-purchase-api-openapi.yml
- filename: coronet-one-site-api-openapi.yml
  format: yaml
  label: Coronet Arcade Site API
  slug: coronet-one-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronet-one/openapi/coronet-one-site-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coronet Arcade Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/create-checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/restore-purchase
operation_count: 6
overview: 'Coronet Arcade exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coronet Arcade
provider_slug: coronet-one
slug: coronet-one-agentic-access
source_filename: coronet-one-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/coronet-one-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 1\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/site\n  method: get\n  operationId: getSiteFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: get\n  operationId: mcpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId:\
  \ mcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/create-checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/confirm-checkout\n  method: get\n  operationId: confirmCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/restore-purchase\n  method: post\n  operationId: restorePurchase\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coronet-one/agentic-access/coronet-one-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Games
- Puzzles
- Word Games
- Logic Puzzles
- MCP
- AI Agents
---
