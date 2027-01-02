---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 14
api_specs:
- filename: roamzy-io-anon-session-api-openapi.yml
  format: yaml
  label: Roamzy Anon Session API
  slug: roamzy-io-anon-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-anon-session-api-openapi.yml
- filename: roamzy-io-catalog-api-openapi.yml
  format: yaml
  label: Roamzy Catalog API
  slug: roamzy-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-catalog-api-openapi.yml
- filename: roamzy-io-claim-api-openapi.yml
  format: yaml
  label: Roamzy Claim API
  slug: roamzy-io-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-claim-api-openapi.yml
- filename: roamzy-io-compatible-devices-json-api-openapi.yml
  format: yaml
  label: Roamzy Compatible Devices.json API
  slug: roamzy-io-compatible-devices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-compatible-devices-json-api-openapi.yml
- filename: roamzy-io-countries-api-openapi.yml
  format: yaml
  label: Roamzy Countries API
  slug: roamzy-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-countries-api-openapi.yml
- filename: roamzy-io-esims-api-openapi.yml
  format: yaml
  label: Roamzy Esims API
  slug: roamzy-io-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-esims-api-openapi.yml
- filename: roamzy-io-estimate-api-openapi.yml
  format: yaml
  label: Roamzy Estimate API
  slug: roamzy-io-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-estimate-api-openapi.yml
- filename: roamzy-io-faq-json-api-openapi.yml
  format: yaml
  label: Roamzy Faq.json API
  slug: roamzy-io-faq-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-faq-json-api-openapi.yml
- filename: roamzy-io-health-api-openapi.yml
  format: yaml
  label: Roamzy Health API
  slug: roamzy-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-health-api-openapi.yml
- filename: roamzy-io-me-api-openapi.yml
  format: yaml
  label: Roamzy Me API
  slug: roamzy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-me-api-openapi.yml
- filename: roamzy-io-orders-api-openapi.yml
  format: yaml
  label: Roamzy Orders API
  slug: roamzy-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-orders-api-openapi.yml
- filename: roamzy-io-payment-options-api-openapi.yml
  format: yaml
  label: Roamzy Payment Options API
  slug: roamzy-io-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-payment-options-api-openapi.yml
- filename: roamzy-io-referral-api-openapi.yml
  format: yaml
  label: Roamzy Referral API
  slug: roamzy-io-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-referral-api-openapi.yml
- filename: roamzy-io-status-api-openapi.yml
  format: yaml
  label: Roamzy Status API
  slug: roamzy-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-status-api-openapi.yml
- filename: roamzy-io-support-api-openapi.yml
  format: yaml
  label: Roamzy Support API
  slug: roamzy-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-support-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Roamzy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/me/claim/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
operation_count: 20
overview: 'Roamzy exposes 20 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Roamzy
provider_slug: roamzy-io
slug: roamzy-io-agentic-access
source_filename: roamzy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/roamzy-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 14\n    acting: 6\n  by_consequence:\n    read: 14\n    write: 4\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/estimate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/anon-session\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/esims\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/esims/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/faq.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compatible-devices.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment-options\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/support\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/referral\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/claim/{token}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/claim/{token}/google\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/claim/{token}/telegram\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/claim/revoke\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/roamzy-io/agentic-access/roamzy-io-agentic-access.yml
summary_line: 20 operations · 6 acting · 1 human-in-the-loop
tags:
- eSIM
- Telecommunications
- Travel
- IoT
- Data
---
