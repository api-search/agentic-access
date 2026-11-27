---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: giftbit-brands-api-openapi.yml
  format: yaml
  label: Giftbit Brands API
  slug: giftbit-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-brands-api-openapi.yml
- filename: giftbit-campaigns-api-openapi.yml
  format: yaml
  label: Giftbit Campaigns API
  slug: giftbit-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-campaigns-api-openapi.yml
- filename: giftbit-direct-links-api-openapi.yml
  format: yaml
  label: Giftbit Direct Links API
  slug: giftbit-direct-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-direct-links-api-openapi.yml
- filename: giftbit-embedded-rewards-api-openapi.yml
  format: yaml
  label: Giftbit Embedded Rewards API
  slug: giftbit-embedded-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-embedded-rewards-api-openapi.yml
- filename: giftbit-funds-api-openapi.yml
  format: yaml
  label: Giftbit Funds API
  slug: giftbit-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-funds-api-openapi.yml
- filename: giftbit-ping-api-openapi.yml
  format: yaml
  label: Giftbit Ping API
  slug: giftbit-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-ping-api-openapi.yml
- filename: giftbit-regions-api-openapi.yml
  format: yaml
  label: Giftbit Regions API
  slug: giftbit-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-regions-api-openapi.yml
- filename: giftbit-rewards-api-openapi.yml
  format: yaml
  label: Giftbit Rewards API
  slug: giftbit-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-rewards-api-openapi.yml
- filename: giftbit-short-links-api-openapi.yml
  format: yaml
  label: Giftbit Short Links API
  slug: giftbit-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giftbit/openapi/giftbit-short-links-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Giftbit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaign
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /direct_links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shortlink
operation_count: 17
overview: 'Giftbit exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 4 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Giftbit
provider_slug: giftbit
slug: giftbit-agentic-access
source_filename: giftbit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/giftbit-brands-api-openapi.yml, openapi/giftbit-campaigns-api-openapi.yml, openapi/giftbit-direct-links-api-openapi.yml,\n  openapi/giftbit-embedded-rewards-api-openapi.yml, openapi/giftbit-funds-api-openapi.yml, openapi/giftbit-ping-api-openapi.yml,\n  openapi/giftbit-regions-api-openapi.yml, openapi/giftbit-rewards-api-openapi.yml, openapi/giftbit-short-links-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    physical: 3\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand_code}\n  method: get\n  operationId: retrieveBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign\n  method: post\n  operationId: createEmailOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign/{id}\n  method: get\n  operationId: retrieveOrderById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/{id}\n  method: get\n  operationId:\
  \ retrieveShortlinkUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /direct_links\n  method: post\n  operationId: createDirectLinkOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded\n  method: post\n  operationId: createEmbeddedReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funds\n  method: get\n  operationId: retrieveFundingInformation\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funds\n  method: post\n  operationId: addFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifts\n  method: get\n  operationId: listRewards\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifts/{uuid}\n  method: get\n  operationId: retrieveReward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifts/{uuid}\n  method: put\n  operationId: resendReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gifts/{uuid}\n  method: delete\n  operationId: cancelReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shortlink\n\
  \  method: post\n  operationId: createShortlinkOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{id}\n  method: get\n  operationId: retrieveShortlinkUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/giftbit/agentic-access/giftbit-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Gift Cards
- Digital Rewards
- Incentives
- Payments
- Reward Distribution
- Prepaid Cards
- Loyalty
- Loyalty & Incentives
---
