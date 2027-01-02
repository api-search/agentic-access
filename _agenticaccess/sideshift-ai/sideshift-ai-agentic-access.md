---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 11
api_specs:
- filename: sideshift-ai-account-api-openapi.yml
  format: yaml
  label: SideShift API Account API
  slug: sideshift-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-account-api-openapi.yml
- filename: sideshift-ai-coins-api-openapi.yml
  format: yaml
  label: SideShift API Coins API
  slug: sideshift-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-coins-api-openapi.yml
- filename: sideshift-ai-create-account-api-openapi.yml
  format: yaml
  label: SideShift API Create Account API
  slug: sideshift-ai-create-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-create-account-api-openapi.yml
- filename: sideshift-ai-orders-api-openapi.yml
  format: yaml
  label: SideShift API Orders API
  slug: sideshift-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-orders-api-openapi.yml
- filename: sideshift-ai-pair-api-openapi.yml
  format: yaml
  label: SideShift API Pair API
  slug: sideshift-ai-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pair-api-openapi.yml
- filename: sideshift-ai-pairs-api-openapi.yml
  format: yaml
  label: SideShift API Pairs API
  slug: sideshift-ai-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-pairs-api-openapi.yml
- filename: sideshift-ai-permissions-api-openapi.yml
  format: yaml
  label: SideShift API Permissions API
  slug: sideshift-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-permissions-api-openapi.yml
- filename: sideshift-ai-quotes-api-openapi.yml
  format: yaml
  label: SideShift API Quotes API
  slug: sideshift-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-quotes-api-openapi.yml
- filename: sideshift-ai-recent-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Recent Shifts API
  slug: sideshift-ai-recent-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-recent-shifts-api-openapi.yml
- filename: sideshift-ai-shifts-api-openapi.yml
  format: yaml
  label: SideShift API Shifts API
  slug: sideshift-ai-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-shifts-api-openapi.yml
- filename: sideshift-ai-xai-api-openapi.yml
  format: yaml
  label: SideShift API Xai API
  slug: sideshift-ai-xai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sideshift-ai/openapi/sideshift-ai-xai-api-openapi.yml
consequence_counts:
  physical: 2
  read: 11
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SideShift API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account/auth-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancel-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shifts/{shiftId}/set-refund-address
operation_count: 19
overview: 'SideShift API exposes 19 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 5 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SideShift API
provider_slug: sideshift-ai
slug: sideshift-ai-agentic-access
source_filename: sideshift-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/sideshift-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 11\n    acting: 8\n  by_consequence:\n    read: 11\n    write: 5\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /coins\n  method: get\n  operationId: coins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/icon/{coin-network}\n  method: get\n  operationId: coinicon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /permissions\n  method: get\n  operationId: permissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pair/{from}/{to}\n  method: get\n  operationId: pair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pairs\n  method: get\n  operationId: pairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shifts\n  method: get\n  operationId: bulkshifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shifts/{shiftId}\n  method: get\n  operationId: shift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /recent-shifts\n  method: get\n  operationId: recentshifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /xai/stats\n  method: get\n  operationId: XAIstats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: Account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create-account\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /account/auth-keys\n  method: get\n  operationId: accountAuthKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/auth-keys\n  method: post\n  operationId: addAccountAuthKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/auth-keys/{id}\n  method: delete\n  operationId: disableAccountAuthKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /quotes\n  method:\
  \ post\n  operationId: requestquote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shifts/fixed\n  method: post\n  operationId: createfixedshift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shifts/variable\n  method: post\n  operationId: createvariableshift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /shifts/{shiftId}/set-refund-address\n  method: post\n  operationId: setrefundaddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancel-order\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sideshift-ai/agentic-access/sideshift-ai-agentic-access.yml
summary_line: 19 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Payments
- Non-custodial
---
