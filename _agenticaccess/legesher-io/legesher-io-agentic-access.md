---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: legesher-io-explain-api-openapi.yml
  format: yaml
  label: Legesher Explain API
  slug: legesher-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-explain-api-openapi.yml
- filename: legesher-io-health-api-openapi.yml
  format: yaml
  label: Legesher Health API
  slug: legesher-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-health-api-openapi.yml
- filename: legesher-io-languages-api-openapi.yml
  format: yaml
  label: Legesher Languages API
  slug: legesher-io-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-languages-api-openapi.yml
- filename: legesher-io-map-api-openapi.yml
  format: yaml
  label: Legesher Map API
  slug: legesher-io-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-map-api-openapi.yml
- filename: legesher-io-me-api-openapi.yml
  format: yaml
  label: Legesher Me API
  slug: legesher-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-me-api-openapi.yml
- filename: legesher-io-oauth-api-openapi.yml
  format: yaml
  label: Legesher OAuth API
  slug: legesher-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-oauth-api-openapi.yml
- filename: legesher-io-translate-api-openapi.yml
  format: yaml
  label: Legesher Translate API
  slug: legesher-io-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-translate-api-openapi.yml
- filename: legesher-io-validate-api-openapi.yml
  format: yaml
  label: Legesher Validate API
  slug: legesher-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-validate-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Legesher Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/oauth/revoke
operation_count: 12
overview: 'Legesher exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Legesher
provider_slug: legesher-io
slug: legesher-io-agentic-access
source_filename: legesher-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/legesher-io-bridge-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 7\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/explain\n  method: post\n  operationId: explain_source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/languages\n  method: get\n  operationId: list_languages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/languages/{lang}/terms\n  method: get\n  operationId: get_language_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map\n  method: post\n  operationId: map_codebase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: read_me\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/device\n  method: post\n  operationId: start_device_authorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/revoke\n  method: post\n  operationId: revoke_token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/oauth/token\n  method: post\n  operationId: redeem_device_code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/translate\n  method: post\n  operationId: translate_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/translate/snippet\n  method: post\n  operationId: translate_snippet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate\n  method: post\n  operationId: validate_source\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/legesher-io/agentic-access/legesher-io-agentic-access.yml
summary_line: 12 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Programming Language
- Localization
- Internationalization
- Python
- Developer Tools
- Education
- MCP
- Translation
---
