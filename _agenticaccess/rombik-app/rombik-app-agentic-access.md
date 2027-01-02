---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: rombik-app-cli-api-openapi.yml
  format: yaml
  label: rombik Cli API
  slug: rombik-app-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-cli-api-openapi.yml
- filename: rombik-app-me-api-openapi.yml
  format: yaml
  label: rombik Me API
  slug: rombik-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-me-api-openapi.yml
- filename: rombik-app-oauth-api-openapi.yml
  format: yaml
  label: rombik OAuth API
  slug: rombik-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-oauth-api-openapi.yml
- filename: rombik-app-openapi-json-api-openapi.yml
  format: yaml
  label: rombik Openapi.json API
  slug: rombik-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-openapi-json-api-openapi.yml
- filename: rombik-app-products-api-openapi.yml
  format: yaml
  label: rombik Products API
  slug: rombik-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-products-api-openapi.yml
- filename: rombik-app-r-api-openapi.yml
  format: yaml
  label: rombik R API
  slug: rombik-app-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-r-api-openapi.yml
- filename: rombik-app-render-api-openapi.yml
  format: yaml
  label: rombik Render API
  slug: rombik-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-render-api-openapi.yml
- filename: rombik-app-rombik-format-md-api-openapi.yml
  format: yaml
  label: rombik Rombik Format.md API
  slug: rombik-app-rombik-format-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-rombik-format-md-api-openapi.yml
- filename: rombik-app-skill-md-api-openapi.yml
  format: yaml
  label: rombik Skill.md API
  slug: rombik-app-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-skill-md-api-openapi.yml
- filename: rombik-app-top-up-api-openapi.yml
  format: yaml
  label: rombik Top Up API
  slug: rombik-app-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-top-up-api-openapi.yml
consequence_counts:
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: rombik Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'rombik exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: rombik
provider_slug: rombik-app
slug: rombik-app-agentic-access
source_filename: rombik-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rombik-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 5\n    connected: 10\n  by_consequence:\n    write: 5\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /render\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /r/{token}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skill.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rombik-format.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cli/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cli/dl/{name}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/userinfo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - openid\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/jwks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rombik-app/agentic-access/rombik-app-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- CLI
- Telegram Bot
---
