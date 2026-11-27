---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 6
api_specs:
- filename: gnosem-dev-auth-api-openapi.yml
  format: yaml
  label: Gnosem Auth API
  slug: gnosem-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-auth-api-openapi.yml
- filename: gnosem-dev-demo-api-openapi.yml
  format: yaml
  label: Gnosem Demo API
  slug: gnosem-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-demo-api-openapi.yml
- filename: gnosem-dev-export-api-openapi.yml
  format: yaml
  label: Gnosem Export API
  slug: gnosem-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-export-api-openapi.yml
- filename: gnosem-dev-health-api-openapi.yml
  format: yaml
  label: Gnosem Health API
  slug: gnosem-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-health-api-openapi.yml
- filename: gnosem-dev-keys-api-openapi.yml
  format: yaml
  label: Gnosem Keys API
  slug: gnosem-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-keys-api-openapi.yml
- filename: gnosem-dev-mcp-api-openapi.yml
  format: yaml
  label: Gnosem MCP API
  slug: gnosem-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-mcp-api-openapi.yml
- filename: gnosem-dev-me-api-openapi.yml
  format: yaml
  label: Gnosem Me API
  slug: gnosem-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-me-api-openapi.yml
- filename: gnosem-dev-signup-api-openapi.yml
  format: yaml
  label: Gnosem Signup API
  slug: gnosem-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-signup-api-openapi.yml
- filename: gnosem-dev-stripe-api-openapi.yml
  format: yaml
  label: Gnosem Stripe API
  slug: gnosem-dev-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-stripe-api-openapi.yml
- filename: gnosem-dev-upgrade-api-openapi.yml
  format: yaml
  label: Gnosem Upgrade API
  slug: gnosem-dev-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosem-dev/openapi/gnosem-dev-upgrade-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Gnosem Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys/rotate
operation_count: 13
overview: 'Gnosem exposes 13 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gnosem
provider_slug: gnosem-dev
slug: gnosem-dev-agentic-access
source_filename: gnosem-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gnosem-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 7\n    connected: 6\n  by_consequence:\n    write: 6\n    read: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /signup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/rotate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/request\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo/search\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /demo/list\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upgrade\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe/webhook\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gnosem-dev/agentic-access/gnosem-dev-agentic-access.yml
summary_line: 13 operations · 7 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Memory
- MCP
- Cross-vendor
- Cloud
---
