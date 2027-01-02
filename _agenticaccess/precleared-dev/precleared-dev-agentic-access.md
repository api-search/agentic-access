---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: precleared-dev-agent-api-openapi.yml
  format: yaml
  label: Precleared Agent API
  slug: precleared-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-agent-api-openapi.yml
- filename: precleared-dev-check-api-openapi.yml
  format: yaml
  label: Precleared Check API
  slug: precleared-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-check-api-openapi.yml
- filename: precleared-dev-checkout-api-openapi.yml
  format: yaml
  label: Precleared Checkout API
  slug: precleared-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-checkout-api-openapi.yml
- filename: precleared-dev-gate-api-openapi.yml
  format: yaml
  label: Precleared Gate API
  slug: precleared-dev-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-gate-api-openapi.yml
- filename: precleared-dev-health-api-openapi.yml
  format: yaml
  label: Precleared Health API
  slug: precleared-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-health-api-openapi.yml
- filename: precleared-dev-hooks-api-openapi.yml
  format: yaml
  label: Precleared Hooks API
  slug: precleared-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-hooks-api-openapi.yml
- filename: precleared-dev-key-api-openapi.yml
  format: yaml
  label: Precleared Key API
  slug: precleared-dev-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-key-api-openapi.yml
- filename: precleared-dev-keys-api-openapi.yml
  format: yaml
  label: Precleared Keys API
  slug: precleared-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-keys-api-openapi.yml
- filename: precleared-dev-pay-api-openapi.yml
  format: yaml
  label: Precleared Pay API
  slug: precleared-dev-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-pay-api-openapi.yml
- filename: precleared-dev-public-key-api-openapi.yml
  format: yaml
  label: Precleared Public Key API
  slug: precleared-dev-public-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-public-key-api-openapi.yml
- filename: precleared-dev-receipt-api-openapi.yml
  format: yaml
  label: Precleared Receipt API
  slug: precleared-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-receipt-api-openapi.yml
- filename: precleared-dev-rules-api-openapi.yml
  format: yaml
  label: Precleared Rules API
  slug: precleared-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-rules-api-openapi.yml
consequence_counts:
  physical: 5
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Precleared Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/hooks/pre-send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/hooks/pre-send/{key_prefix}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout
operation_count: 14
overview: 'Precleared exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Precleared
provider_slug: precleared-dev
slug: precleared-dev-agentic-access
source_filename: precleared-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/precleared-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    physical: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/hooks/pre-send\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hooks/pre-send\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/hooks/pre-send/{key_prefix}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay/{token}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/key\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public-key\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rules\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/precleared-dev/agentic-access/precleared-dev-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Artificial Intelligence
- Compliance
- Email
- Marketing
- Legal
---
