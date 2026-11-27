---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 37
api_specs:
- filename: carbonmark-com-activities-api-openapi.yml
  format: yaml
  label: Carbonmark Activities API
  slug: carbonmark-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-activities-api-openapi.yml
- filename: carbonmark-com-assessors-api-openapi.yml
  format: yaml
  label: Carbonmark Assessors API
  slug: carbonmark-com-assessors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-assessors-api-openapi.yml
- filename: carbonmark-com-carbonprojects-api-openapi.yml
  format: yaml
  label: Carbonmark Carbon Projects API
  slug: carbonmark-com-carbonprojects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-carbonprojects-api-openapi.yml
- filename: carbonmark-com-categories-api-openapi.yml
  format: yaml
  label: Carbonmark Categories API
  slug: carbonmark-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-categories-api-openapi.yml
- filename: carbonmark-com-countries-api-openapi.yml
  format: yaml
  label: Carbonmark Countries API
  slug: carbonmark-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-countries-api-openapi.yml
- filename: carbonmark-com-developers-api-openapi.yml
  format: yaml
  label: Carbonmark Developers API
  slug: carbonmark-com-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-developers-api-openapi.yml
- filename: carbonmark-com-holdings-api-openapi.yml
  format: yaml
  label: Carbonmark Holdings API
  slug: carbonmark-com-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-holdings-api-openapi.yml
- filename: carbonmark-com-info-api-openapi.yml
  format: yaml
  label: Carbonmark Info API
  slug: carbonmark-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-info-api-openapi.yml
- filename: carbonmark-com-listing-api-openapi.yml
  format: yaml
  label: Carbonmark Listing API
  slug: carbonmark-com-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-listing-api-openapi.yml
- filename: carbonmark-com-listings-api-openapi.yml
  format: yaml
  label: Carbonmark Listings API
  slug: carbonmark-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-listings-api-openapi.yml
- filename: carbonmark-com-orders-api-openapi.yml
  format: yaml
  label: Carbonmark Orders API
  slug: carbonmark-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-orders-api-openapi.yml
- filename: carbonmark-com-prices-api-openapi.yml
  format: yaml
  label: Carbonmark Prices API
  slug: carbonmark-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-prices-api-openapi.yml
- filename: carbonmark-com-purchases-api-openapi.yml
  format: yaml
  label: Carbonmark Purchases API
  slug: carbonmark-com-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-purchases-api-openapi.yml
- filename: carbonmark-com-quotes-api-openapi.yml
  format: yaml
  label: Carbonmark Quotes API
  slug: carbonmark-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-quotes-api-openapi.yml
- filename: carbonmark-com-records-api-openapi.yml
  format: yaml
  label: Carbonmark Records API
  slug: carbonmark-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-records-api-openapi.yml
- filename: carbonmark-com-retirements-api-openapi.yml
  format: yaml
  label: Carbonmark Retirements API
  slug: carbonmark-com-retirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-retirements-api-openapi.yml
- filename: carbonmark-com-teams-api-openapi.yml
  format: yaml
  label: Carbonmark Teams API
  slug: carbonmark-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-teams-api-openapi.yml
- filename: carbonmark-com-users-api-openapi.yml
  format: yaml
  label: Carbonmark Users API
  slug: carbonmark-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-users-api-openapi.yml
- filename: carbonmark-com-vintages-api-openapi.yml
  format: yaml
  label: Carbonmark Vintages API
  slug: carbonmark-com-vintages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-vintages-api-openapi.yml
- filename: carbonmark-com-wallets-api-openapi.yml
  format: yaml
  label: Carbonmark Wallets API
  slug: carbonmark-com-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonmark-com/openapi/carbonmark-com-wallets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Carbonmark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 47
overview: 'Carbonmark exposes 47 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Carbonmark
provider_slug: carbonmark-com
slug: carbonmark-com-agentic-access
source_filename: carbonmark-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/carbonmark-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 37\n    acting: 10\n  by_consequence:\n    read: 37\n    physical: 1\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /carbonProjects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /holdings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /orders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchases\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retirements\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vintages\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /assessors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carbonProjects/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /holdings/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchases/{id}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retirements/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /wallets/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retirements/{beneficiaryAddress}/{retirementIndex}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retirements/{id}/certificate\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retirements/{id}/provenance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/billing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /teams/{id}/orders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/pin\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallets/{uuid}/allowances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/{uuid}/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/{uuid}/transactions\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retirements/{beneficiaryAddress}/{retirementIndex}/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/apiCredentials/access\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/apiCredentials/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/billing/business-details\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/billing/enroll\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/billing/setup\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/prepaid/limit-requests\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/prepaid/limit-requests\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/prepaid/top-ups\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/prepaid/top-ups/{topUpId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/carbonmark-com/agentic-access/carbonmark-com-agentic-access.yml
summary_line: 47 operations · 10 acting
tags:
- Company
- Carbon Credits
- Marketplace
- Climate
- AI Agents
---
