---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 8
api_specs:
- filename: leap-labs-com-account-api-openapi.yml
  format: yaml
  label: Leap Laboratories Account API
  slug: leap-labs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-account-api-openapi.yml
- filename: leap-labs-com-api-keys-api-openapi.yml
  format: yaml
  label: Leap Laboratories API Keys API
  slug: leap-labs-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-api-keys-api-openapi.yml
- filename: leap-labs-com-auth-api-openapi.yml
  format: yaml
  label: Leap Laboratories Auth API
  slug: leap-labs-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-auth-api-openapi.yml
- filename: leap-labs-com-discover-api-openapi.yml
  format: yaml
  label: Leap Laboratories Discover API
  slug: leap-labs-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-discover-api-openapi.yml
- filename: leap-labs-com-estimate-api-openapi.yml
  format: yaml
  label: Leap Laboratories Estimate API
  slug: leap-labs-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-estimate-api-openapi.yml
- filename: leap-labs-com-me-api-openapi.yml
  format: yaml
  label: Leap Laboratories Me API
  slug: leap-labs-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-me-api-openapi.yml
- filename: leap-labs-com-plans-api-openapi.yml
  format: yaml
  label: Leap Laboratories Plans API
  slug: leap-labs-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-plans-api-openapi.yml
- filename: leap-labs-com-results-api-openapi.yml
  format: yaml
  label: Leap Laboratories Results API
  slug: leap-labs-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-results-api-openapi.yml
- filename: leap-labs-com-signup-api-openapi.yml
  format: yaml
  label: Leap Laboratories Signup API
  slug: leap-labs-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-signup-api-openapi.yml
- filename: leap-labs-com-upload-api-openapi.yml
  format: yaml
  label: Leap Laboratories Upload API
  slug: leap-labs-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-labs-com/openapi/leap-labs-com-upload-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Leap Laboratories Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/account/credits/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/account/payment-method
operation_count: 21
overview: 'Leap Laboratories exposes 21 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 11 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leap Laboratories
provider_slug: leap-labs-com
slug: leap-labs-com-agentic-access
source_filename: leap-labs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/disco-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 8\n    acting: 13\n  by_consequence:\n    read: 8\n    write: 11\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/runs/{run_id}/results\n  method: get\n  operationId: get_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/api-keys/{key_id}\n\
  \  method: delete\n  operationId: delete_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/organizations\n  method: get\n  operationId: get_my_organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me/runs\n  method: get\n  operationId: get_my_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plans\n  method: get\n\
  \  operationId: list_plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estimate\n  method: post\n  operationId: estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/credits/purchase\n  method: post\n  operationId: purchase_credits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/account/subscribe\n  method: post\n  operationId: subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signup/verify\n  method: post\n  operationId: verify_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/data/upload/presign\n  method: post\n  operationId: presign_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data/upload/finalize\n  method: post\n  operationId: finalize_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data/upload/direct\n  method: post\n  operationId: upload_direct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data/upload/from-url\n  method: post\n  operationId: upload_from_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/login/verify\n  method: post\n  operationId: verify_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/payment-method\n  method: post\n  operationId: add_payment_method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/run-analysis\n  method: post\n  operationId: run_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/leap-labs-com/agentic-access/leap-labs-com-agentic-access.yml
summary_line: 21 operations · 13 acting
tags:
- Artificial Intelligence
- Data Science
- Machine Learning
- Bioinformatics
- Research
---
