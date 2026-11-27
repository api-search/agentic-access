---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 10
api_specs:
- filename: lazaretto-dev-attestations-api-openapi.yml
  format: yaml
  label: Lazaretto Attestations API
  slug: lazaretto-dev-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-attestations-api-openapi.yml
- filename: lazaretto-dev-benchmark-json-api-openapi.yml
  format: yaml
  label: Lazaretto Benchmark.json API
  slug: lazaretto-dev-benchmark-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-benchmark-json-api-openapi.yml
- filename: lazaretto-dev-check-api-openapi.yml
  format: yaml
  label: Lazaretto Check API
  slug: lazaretto-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-check-api-openapi.yml
- filename: lazaretto-dev-checkout-api-openapi.yml
  format: yaml
  label: Lazaretto Checkout API
  slug: lazaretto-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-checkout-api-openapi.yml
- filename: lazaretto-dev-credits-api-openapi.yml
  format: yaml
  label: Lazaretto Credits API
  slug: lazaretto-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-credits-api-openapi.yml
- filename: lazaretto-dev-health-api-openapi.yml
  format: yaml
  label: Lazaretto Health API
  slug: lazaretto-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-health-api-openapi.yml
- filename: lazaretto-dev-known-bad-api-openapi.yml
  format: yaml
  label: Lazaretto Known Bad API
  slug: lazaretto-dev-known-bad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-known-bad-api-openapi.yml
- filename: lazaretto-dev-lockfile-api-openapi.yml
  format: yaml
  label: Lazaretto Lockfile API
  slug: lazaretto-dev-lockfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-lockfile-api-openapi.yml
- filename: lazaretto-dev-mcp-api-openapi.yml
  format: yaml
  label: Lazaretto MCP API
  slug: lazaretto-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-mcp-api-openapi.yml
- filename: lazaretto-dev-rules-api-openapi.yml
  format: yaml
  label: Lazaretto Rules API
  slug: lazaretto-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-rules-api-openapi.yml
- filename: lazaretto-dev-scan-api-openapi.yml
  format: yaml
  label: Lazaretto Scan API
  slug: lazaretto-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-scan-api-openapi.yml
- filename: lazaretto-dev-trial-api-openapi.yml
  format: yaml
  label: Lazaretto Trial API
  slug: lazaretto-dev-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-trial-api-openapi.yml
- filename: lazaretto-dev-usage-api-openapi.yml
  format: yaml
  label: Lazaretto Usage API
  slug: lazaretto-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-usage-api-openapi.yml
- filename: lazaretto-dev-verify-api-openapi.yml
  format: yaml
  label: Lazaretto Verify API
  slug: lazaretto-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-verify-api-openapi.yml
- filename: lazaretto-dev-watch-api-openapi.yml
  format: yaml
  label: Lazaretto Watch API
  slug: lazaretto-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-watch-api-openapi.yml
- filename: lazaretto-dev-well-known-api-openapi.yml
  format: yaml
  label: Lazaretto .well Known API
  slug: lazaretto-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazaretto-dev/openapi/lazaretto-dev-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Lazaretto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/watch/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trial
operation_count: 22
overview: 'Lazaretto exposes 22 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 9 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lazaretto
provider_slug: lazaretto-dev
slug: lazaretto-dev-agentic-access
source_filename: lazaretto-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lazaretto-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 12\n    connected: 10\n  by_consequence:\n    write: 9\n    read: 10\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scan/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/known-bad/{sha256}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockfile\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockfile/diff\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/watch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/attestations/{subject}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benchmark.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/topup\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lazaretto-dev/agentic-access/lazaretto-dev-agentic-access.yml
summary_line: 22 operations · 12 acting · 1 human-in-the-loop
tags:
- Company
- Security
- npm
- Malware
- Open Source
---
