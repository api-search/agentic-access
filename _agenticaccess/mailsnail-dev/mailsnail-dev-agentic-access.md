---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 5
api_specs:
- filename: mailsnail-dev-accounts-api-openapi.yml
  format: yaml
  label: MailSnail Accounts API
  slug: mailsnail-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-accounts-api-openapi.yml
- filename: mailsnail-dev-letters-api-openapi.yml
  format: yaml
  label: MailSnail Letters API
  slug: mailsnail-dev-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-letters-api-openapi.yml
- filename: mailsnail-dev-postcards-api-openapi.yml
  format: yaml
  label: MailSnail Postcards API
  slug: mailsnail-dev-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-postcards-api-openapi.yml
- filename: mailsnail-dev-preview-api-openapi.yml
  format: yaml
  label: MailSnail Preview API
  slug: mailsnail-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-preview-api-openapi.yml
- filename: mailsnail-dev-verify-api-openapi.yml
  format: yaml
  label: MailSnail Verify API
  slug: mailsnail-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsnail-dev/openapi/mailsnail-dev-verify-api-openapi.yml
consequence_counts:
  physical: 4
  read: 5
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MailSnail Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /letters
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /postcards
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /webhook
operation_count: 14
overview: 'MailSnail exposes 14 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MailSnail
provider_slug: mailsnail-dev
slug: mailsnail-dev-agentic-access
source_filename: mailsnail-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mailsnail-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 9\n    connected: 5\n  by_consequence:\n    write: 4\n    physical: 4\n    read: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /accounts\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/test\n  method: post\n  operationId: create_test_api_key\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/setup\n  method: post\n  operationId: add_funds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verify_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /letters\n  method: post\n  operationId: send_letter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /letters/{receipt_token}\n  method: get\n  operationId: get_letter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /letters/{receipt_token}/cancel\n  method: post\n  operationId: cancel_letter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: get\n  operationId: get_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: put\n  operationId: set_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /webhook/test\n  method: post\n  operationId: test_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /preview\n  method: post\n  operationId: preview_letter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /postcards\n  method: post\n  operationId: send_postcard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mailsnail-dev/agentic-access/mailsnail-dev-agentic-access.yml
summary_line: 14 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Mail
- Physical
- Automation
---
