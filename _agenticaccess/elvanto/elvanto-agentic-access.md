---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 11
api_specs:
- filename: elvanto-accounts-api-openapi.yml
  format: yaml
  label: Elvanto Accounts API
  slug: elvanto-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-api-openapi.yml
- filename: elvanto-accounts-list-all-api-openapi.yml
  format: yaml
  label: Elvanto Accounts List All API
  slug: elvanto-accounts-list-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-list-all-api-openapi.yml
- filename: elvanto-accounts-list-api-openapi.yml
  format: yaml
  label: Elvanto Accounts List API
  slug: elvanto-accounts-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-list-api-openapi.yml
- filename: elvanto-charge-once-api-openapi.yml
  format: yaml
  label: Elvanto Charge Once API
  slug: elvanto-charge-once-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charge-once-api-openapi.yml
- filename: elvanto-charges-api-openapi.yml
  format: yaml
  label: Elvanto Charges API
  slug: elvanto-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charges-api-openapi.yml
- filename: elvanto-charges-list-api-openapi.yml
  format: yaml
  label: Elvanto Charges List API
  slug: elvanto-charges-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charges-list-api-openapi.yml
- filename: elvanto-organizations-api-openapi.yml
  format: yaml
  label: Elvanto Organizations API
  slug: elvanto-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-organizations-api-openapi.yml
- filename: elvanto-organizations-list-api-openapi.yml
  format: yaml
  label: Elvanto Organizations List API
  slug: elvanto-organizations-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-organizations-list-api-openapi.yml
- filename: elvanto-payment-methods-api-openapi.yml
  format: yaml
  label: Elvanto Payment Methods API
  slug: elvanto-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-payment-methods-api-openapi.yml
- filename: elvanto-payment-methods-list-api-openapi.yml
  format: yaml
  label: Elvanto Payment Methods List API
  slug: elvanto-payment-methods-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-payment-methods-list-api-openapi.yml
- filename: elvanto-recurring-api-openapi.yml
  format: yaml
  label: Elvanto Recurring API
  slug: elvanto-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-recurring-api-openapi.yml
- filename: elvanto-recurring-list-api-openapi.yml
  format: yaml
  label: Elvanto Recurring List API
  slug: elvanto-recurring-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-recurring-list-api-openapi.yml
- filename: elvanto-refunds-api-openapi.yml
  format: yaml
  label: Elvanto Refunds API
  slug: elvanto-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-refunds-api-openapi.yml
consequence_counts:
  physical: 8
  read: 11
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elvanto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /charge-once
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-methods/{pm_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /payment-methods/{pm_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /recurring
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /recurring/{recurring_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refunds/{charge_id}
operation_count: 21
overview: 'Elvanto exposes 21 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 2 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elvanto
provider_slug: elvanto
slug: elvanto-agentic-access
source_filename: elvanto-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/elvanto-api-settings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 10\n    connected: 11\n  by_consequence:\n    write: 2\n    read: 11\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts\n  method: post\n  operationId: create-an-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts-list\n  method: get\n  operationId: list-all-accounts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts-list-all\n  method: get\n  operationId: list-all-accounts-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: get\n  operationId: get-an-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: post\n  operationId: update-an-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charge-once\n  method: post\n  operationId: quick-charge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charges\n  method: post\n  operationId: create-a-charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charges-list\n  method: get\n  operationId: list-all-charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charges/{charge_id}\n  method: get\n  operationId:\
  \ retrieve-a-charge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations-list\n  method: get\n  operationId: list-all-organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}\n  method: get\n  operationId: retrieve-an-organization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-methods\n  method: post\n  operationId: create-a-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /payment-methods-list\n  method: get\n  operationId: list-all-payment-methods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-methods/{pm_id}\n  method: get\n  operationId: retrieve-a-payment-method\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-methods/{pm_id}\n  method: post\n  operationId: update-a-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-methods/{pm_id}\n  method: delete\n\
  \  operationId: delete-a-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring\n  method: post\n  operationId: create-a-recurring-charge-1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring-list\n  method: get\n  operationId: list-all-recurring-charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /recurring/{recurring_id}\n  method: get\n  operationId: retrieve-a-recurring-charge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recurring/{recurring_id}\n  method: delete\n  operationId: cancel-a-recurring-charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refunds/{charge_id}\n  method: post\n  operationId: refund-a-charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/elvanto/agentic-access/elvanto-agentic-access.yml
summary_line: 21 operations · 10 acting
tags:
- Church Management
- Software
- Software-as-a-Service
- Cloud
- Non-Profit
---
