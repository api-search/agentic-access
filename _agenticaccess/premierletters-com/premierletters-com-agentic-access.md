---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 13
api_specs:
- filename: premierletters-com-agent-api-openapi.yml
  format: yaml
  label: Premier Letters Agent API
  slug: premierletters-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-agent-api-openapi.yml
- filename: premierletters-com-auth-api-openapi.yml
  format: yaml
  label: Premier Letters Auth API
  slug: premierletters-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-auth-api-openapi.yml
- filename: premierletters-com-balance-api-openapi.yml
  format: yaml
  label: Premier Letters Balance API
  slug: premierletters-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-balance-api-openapi.yml
- filename: premierletters-com-catalog-api-openapi.yml
  format: yaml
  label: Premier Letters Catalog API
  slug: premierletters-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-catalog-api-openapi.yml
- filename: premierletters-com-config-api-openapi.yml
  format: yaml
  label: Premier Letters Config API
  slug: premierletters-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-config-api-openapi.yml
- filename: premierletters-com-orders-api-openapi.yml
  format: yaml
  label: Premier Letters Orders API
  slug: premierletters-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-orders-api-openapi.yml
- filename: premierletters-com-payment-api-openapi.yml
  format: yaml
  label: Premier Letters Payment API
  slug: premierletters-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-payment-api-openapi.yml
- filename: premierletters-com-preview-api-openapi.yml
  format: yaml
  label: Premier Letters Preview API
  slug: premierletters-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-preview-api-openapi.yml
- filename: premierletters-com-styles-api-openapi.yml
  format: yaml
  label: Premier Letters Styles API
  slug: premierletters-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-styles-api-openapi.yml
- filename: premierletters-com-validate-api-openapi.yml
  format: yaml
  label: Premier Letters Validate API
  slug: premierletters-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-validate-api-openapi.yml
- filename: premierletters-com-webhooks-api-openapi.yml
  format: yaml
  label: Premier Letters Webhooks API
  slug: premierletters-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 13
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Premier Letters Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/balance/topup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payment/charge-new-card
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/validate
operation_count: 23
overview: 'Premier Letters exposes 23 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 5 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Premier Letters
provider_slug: premierletters-com
slug: premierletters-com-agentic-access
source_filename: premierletters-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/premierletters-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 13\n    acting: 10\n  by_consequence:\n    read: 13\n    write: 5\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/connect\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/connect/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/verify\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/styles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/validate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/preview\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/preview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{id}/tracking\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance/topup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment/charge-new-card\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/webhooks/{id}/deliveries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/stripe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/premierletters-com/agentic-access/premierletters-com-agentic-access.yml
summary_line: 23 operations · 10 acting
tags:
- Company
- Handwritten
- Mail
- Real Paper
- Business
---
