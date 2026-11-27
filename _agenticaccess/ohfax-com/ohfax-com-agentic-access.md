---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: ohfax-com-auth-api-openapi.yml
  format: yaml
  label: Oh Fax Auth API
  slug: ohfax-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-auth-api-openapi.yml
- filename: ohfax-com-balance-api-openapi.yml
  format: yaml
  label: Oh Fax Balance API
  slug: ohfax-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-balance-api-openapi.yml
- filename: ohfax-com-checkout-api-openapi.yml
  format: yaml
  label: Oh Fax Checkout API
  slug: ohfax-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-checkout-api-openapi.yml
- filename: ohfax-com-dev-api-openapi.yml
  format: yaml
  label: Oh Fax Dev API
  slug: ohfax-com-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-dev-api-openapi.yml
- filename: ohfax-com-faxes-api-openapi.yml
  format: yaml
  label: Oh Fax Faxes API
  slug: ohfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-faxes-api-openapi.yml
- filename: ohfax-com-health-api-openapi.yml
  format: yaml
  label: Oh Fax Health API
  slug: ohfax-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-health-api-openapi.yml
- filename: ohfax-com-pay-api-openapi.yml
  format: yaml
  label: Oh Fax Pay API
  slug: ohfax-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-pay-api-openapi.yml
- filename: ohfax-com-quotes-api-openapi.yml
  format: yaml
  label: Oh Fax Quotes API
  slug: ohfax-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-quotes-api-openapi.yml
consequence_counts:
  physical: 6
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Oh Fax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/faxes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/faxes/{id}/requote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dev/topup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pay
operation_count: 17
overview: 'Oh Fax exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 1 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oh Fax
provider_slug: ohfax-com
slug: ohfax-com-agentic-access
source_filename: ohfax-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/ohfax-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 7\n    connected: 10\n  by_consequence:\n    physical: 6\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /pay\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faxes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/faxes/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faxes/{id}/requote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/faxes/{id}/receipt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/session\n  method: post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout/{quoteId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/topup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/ledger\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google/callback\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ohfax-com/agentic-access/ohfax-com-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Fax
- Payments
- Cloud
- Communications
---
