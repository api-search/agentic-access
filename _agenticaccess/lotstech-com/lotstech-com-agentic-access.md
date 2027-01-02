---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: lotstech-com-account-api-openapi.yml
  format: yaml
  label: LotsTech Account API
  slug: lotstech-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-account-api-openapi.yml
- filename: lotstech-com-billing-api-openapi.yml
  format: yaml
  label: LotsTech Billing API
  slug: lotstech-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-billing-api-openapi.yml
- filename: lotstech-com-credits-api-openapi.yml
  format: yaml
  label: LotsTech Credits API
  slug: lotstech-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-credits-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LotsTech Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/lotstech/create-checkout-link
operation_count: 14
overview: 'LotsTech exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LotsTech
provider_slug: lotstech-com
slug: lotstech-com-agentic-access
source_filename: lotstech-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/lotstech-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 7\n    read: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/lotstech/connected-apps/{client_id}\n  method: delete\n  operationId: lotstech_disconnect_app\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/connected-apps\n  method: get\n  operationId:\
  \ lotstech_list_connected_apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lotstech/entitlements/acquire\n  method: post\n  operationId: lotstech_entitlement_acquire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/create-checkout-link\n  method: post\n  operationId: lotstech_create_checkout_link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/lotstech/create-customer-portal-link\n  method: post\n  operationId: lotstech_create_customer_portal_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/project-products\n  method: get\n  operationId: lotstech_get_project_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lotstech/user-subscription\n  method: get\n  operationId: lotstech_get_user_subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lotstech/entitlements\n  method: get\n  operationId: lotstech_entitlement_resources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lotstech/entitlements/project\n  method: post\n  operationId: lotstech_entitlement_projection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/entitlements/quote\n  method: post\n  operationId: lotstech_entitlement_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/entitlements/release\n  method: post\n  operationId: lotstech_entitlement_release_v2\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/deduct-user-credits\n  method: post\n  operationId: lotstech_deduct_user_credits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lotstech/credit-history\n  method: get\n  operationId: lotstech_get_credit_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lotstech/user-credits\n  method: get\n  operationId: lotstech_get_user_credits\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lotstech-com/agentic-access/lotstech-com-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- AI Business Software
- Small Business
- Founder
- CRM
- Invoicing
- MCP
- Billing
- Subscription
- AI Agents
---
