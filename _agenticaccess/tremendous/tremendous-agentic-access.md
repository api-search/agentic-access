---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 14
api_specs:
- filename: tremendous-campaigns-api-openapi.yml
  format: yaml
  label: Tremendous Campaigns API
  slug: tremendous-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-campaigns-api-openapi.yml
- filename: tremendous-funding-sources-api-openapi.yml
  format: yaml
  label: Tremendous Funding Sources API
  slug: tremendous-funding-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-funding-sources-api-openapi.yml
- filename: tremendous-invoices-api-openapi.yml
  format: yaml
  label: Tremendous Invoices API
  slug: tremendous-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-invoices-api-openapi.yml
- filename: tremendous-members-api-openapi.yml
  format: yaml
  label: Tremendous Members API
  slug: tremendous-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-members-api-openapi.yml
- filename: tremendous-orders-api-openapi.yml
  format: yaml
  label: Tremendous Orders API
  slug: tremendous-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-orders-api-openapi.yml
- filename: tremendous-organizations-api-openapi.yml
  format: yaml
  label: Tremendous Organizations API
  slug: tremendous-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-organizations-api-openapi.yml
- filename: tremendous-products-api-openapi.yml
  format: yaml
  label: Tremendous Products API
  slug: tremendous-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-products-api-openapi.yml
- filename: tremendous-rewards-api-openapi.yml
  format: yaml
  label: Tremendous Rewards API
  slug: tremendous-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-rewards-api-openapi.yml
- filename: tremendous-webhooks-api-openapi.yml
  format: yaml
  label: Tremendous Webhooks API
  slug: tremendous-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tremendous/openapi/tremendous-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 14
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tremendous Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/approve
operation_count: 22
overview: 'Tremendous exposes 22 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tremendous
provider_slug: tremendous
slug: tremendous-agentic-access
source_filename: tremendous-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tremendous-campaigns-api-openapi.yml, openapi/tremendous-funding-sources-api-openapi.yml,\n  openapi/tremendous-invoices-api-openapi.yml, openapi/tremendous-members-api-openapi.yml, openapi/tremendous-orders-api-openapi.yml,\n  openapi/tremendous-organizations-api-openapi.yml, openapi/tremendous-products-api-openapi.yml,\n  openapi/tremendous-rewards-api-openapi.yml, openapi/tremendous-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 14\n    acting: 8\n  by_consequence:\n    read: 14\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding_sources\n  method: get\n  operationId: listFundingSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: post\n  operationId: createMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/approve\n  method: post\n  operationId: approveOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method:\
  \ post\n  operationId: createOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rewards/{id}\n  method: get\n  operationId: getReward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rewards/{id}/resend\n  method:\
  \ post\n  operationId: resendReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/simulate\n  method: post\n  operationId: simulateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tremendous/agentic-access/tremendous-agentic-access.yml
summary_line: 22 operations · 8 acting
tags:
- Employee Incentives
- Global Payouts
- Incentives
- Market Research
- Payouts
- Rewards
- Loyalty & Incentives
---
