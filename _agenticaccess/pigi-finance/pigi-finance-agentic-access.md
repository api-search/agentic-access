---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: pigi-finance-account-api-openapi.yml
  format: yaml
  label: pigi.finance Account API
  slug: pigi-finance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-account-api-openapi.yml
- filename: pigi-finance-auth-api-openapi.yml
  format: yaml
  label: pigi.finance Auth API
  slug: pigi-finance-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-auth-api-openapi.yml
- filename: pigi-finance-hacks-api-openapi.yml
  format: yaml
  label: pigi.finance Hacks API
  slug: pigi-finance-hacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-hacks-api-openapi.yml
- filename: pigi-finance-meta-api-openapi.yml
  format: yaml
  label: pigi.finance Meta API
  slug: pigi-finance-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-meta-api-openapi.yml
- filename: pigi-finance-protocols-api-openapi.yml
  format: yaml
  label: pigi.finance Protocols API
  slug: pigi-finance-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-protocols-api-openapi.yml
- filename: pigi-finance-rates-api-openapi.yml
  format: yaml
  label: pigi.finance Rates API
  slug: pigi-finance-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-rates-api-openapi.yml
- filename: pigi-finance-vaults-api-openapi.yml
  format: yaml
  label: pigi.finance Vaults API
  slug: pigi-finance-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigi-finance/openapi/pigi-finance-vaults-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: pigi.finance Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'pigi.finance exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: pigi.finance
provider_slug: pigi-finance
slug: pigi-finance-agentic-access
source_filename: pigi-finance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pigi-finance-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /vaults\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vaults/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vaults/{id}/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vaults/{id}/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vaults/{id}/holders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vaults/{id}/risk\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /protocols\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /protocols/{node_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hacks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pigi-finance/agentic-access/pigi-finance-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- DeFi
- Vault
- Analytics
- Finance
---
