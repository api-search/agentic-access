---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 11
api_specs:
- filename: gemot-dev-a2a-api-openapi.yml
  format: yaml
  label: Gemot A2a API
  slug: gemot-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-a2a-api-openapi.yml
- filename: gemot-dev-balance-api-openapi.yml
  format: yaml
  label: Gemot Balance API
  slug: gemot-dev-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-balance-api-openapi.yml
- filename: gemot-dev-checkout-api-openapi.yml
  format: yaml
  label: Gemot Checkout API
  slug: gemot-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-checkout-api-openapi.yml
- filename: gemot-dev-events-api-openapi.yml
  format: yaml
  label: Gemot Events API
  slug: gemot-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-events-api-openapi.yml
- filename: gemot-dev-export-api-openapi.yml
  format: yaml
  label: Gemot Export API
  slug: gemot-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-export-api-openapi.yml
- filename: gemot-dev-health-api-openapi.yml
  format: yaml
  label: Gemot Health API
  slug: gemot-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-health-api-openapi.yml
- filename: gemot-dev-join-api-openapi.yml
  format: yaml
  label: Gemot Join API
  slug: gemot-dev-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-join-api-openapi.yml
- filename: gemot-dev-oauth-api-openapi.yml
  format: yaml
  label: Gemot OAuth API
  slug: gemot-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-oauth-api-openapi.yml
- filename: gemot-dev-try-api-openapi.yml
  format: yaml
  label: Gemot Try API
  slug: gemot-dev-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-try-api-openapi.yml
- filename: gemot-dev-well-known-api-openapi.yml
  format: yaml
  label: Gemot .well Known API
  slug: gemot-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gemot-dev/openapi/gemot-dev-well-known-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Gemot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /a2a
operation_count: 14
overview: 'Gemot exposes 14 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 2 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gemot
provider_slug: gemot-dev
slug: gemot-dev-agentic-access
source_filename: gemot-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gemot-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 11\n    acting: 3\n  by_consequence:\n    read: 11\n    write: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n\
  \  method: get\n  operationId: getOAuthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: postOAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: postA2ACall\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n  \
  \    exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /events\n  method: get\n  operationId: getEventStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  operationId: exportDeliberationCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout\n  method: get\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /try\n  method: get\n  operationId: createSandboxDeliberationForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /try\n  method: post\n  operationId: createSandboxDeliberation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /try/{code}\n  method: get\n  operationId: getSandboxDeliberation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /join/{code}\n  method: get\n  operationId: getJoinCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/gemot-dev/agentic-access/gemot-dev-agentic-access.yml
summary_line: 14 operations · 3 acting · 1 human-in-the-loop
tags:
- Governance
- Decentralization
- Autonomous Organizations
- Coordination
- Open Protocol
---
