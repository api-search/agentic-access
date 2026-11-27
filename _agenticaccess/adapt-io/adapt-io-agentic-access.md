---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 15
api_specs:
- filename: adapt-io-account-api-openapi.yml
  format: yaml
  label: Adapt Account API
  slug: adapt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-account-api-openapi.yml
- filename: adapt-io-company-api-openapi.yml
  format: yaml
  label: Adapt Company API
  slug: adapt-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-company-api-openapi.yml
- filename: adapt-io-contact-api-openapi.yml
  format: yaml
  label: Adapt Contact API
  slug: adapt-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-contact-api-openapi.yml
- filename: adapt-io-contribution-api-openapi.yml
  format: yaml
  label: Adapt Contribution API
  slug: adapt-io-contribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-contribution-api-openapi.yml
- filename: adapt-io-email-api-openapi.yml
  format: yaml
  label: Adapt Email API
  slug: adapt-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-email-api-openapi.yml
- filename: adapt-io-emailid-api-openapi.yml
  format: yaml
  label: Adapt Emailid API
  slug: adapt-io-emailid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-emailid-api-openapi.yml
- filename: adapt-io-filter-api-openapi.yml
  format: yaml
  label: Adapt Filter API
  slug: adapt-io-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-filter-api-openapi.yml
- filename: adapt-io-health-api-openapi.yml
  format: yaml
  label: Adapt Health API
  slug: adapt-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-health-api-openapi.yml
- filename: adapt-io-webhooks-api-openapi.yml
  format: yaml
  label: Adapt Webhooks API
  slug: adapt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapt-io/openapi/adapt-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adapt Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contact/get/v1-hold
operation_count: 24
overview: 'Adapt exposes 24 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adapt
provider_slug: adapt-io
slug: adapt-io-agentic-access
source_filename: adapt-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/adapt-io-account-api-openapi.yml, openapi/adapt-io-company-api-openapi.yml,\n  openapi/adapt-io-contact-api-openapi.yml, openapi/adapt-io-contribution-api-openapi.yml, openapi/adapt-io-email-api-openapi.yml,\n  openapi/adapt-io-emailid-api-openapi.yml, openapi/adapt-io-filter-api-openapi.yml, openapi/adapt-io-health-api-openapi.yml,\n  openapi/adapt-io-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 15\n    acting: 9\n  by_consequence:\n    read: 15\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /account/emailDomain\n  method: post\n  operationId: getCompanyEmailDomain\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/search/v1-hold\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/async-preview/v1-hold\n  method: post\n  operationId: asyncContactPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/enrich/v1-hold\n  method: post\n  operationId: enrichContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/get/v1-hold\n  method: post\n  operationId: purchase\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/preview/v1-hold\n  method: post\n  operationId: contactPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/search/v1-hold\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/subscribe/v1-hold\n  method: post\n  operationId: subscribeContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/verify/subscribeContact/v1-hold\n  method: post\n  operationId: verifySubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contribution/verificationStatus\n  method: post\n  operationId: saveInstantlyEmailValidationStatusRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/finder\n  method: post\n  operationId: findEmail\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/lnfinder\n  method: post\n  operationId: findLNEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emailid/enrich\n  method: post\n  operationId: enrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emailid/enrichBulk\n  method: post\n  operationId: enrichBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /emailid/find\n  method: post\n  operationId: find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emailid/findBulk\n  method: post\n  operationId: findBulkEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emailid/get\n  method: post\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emailid/getContact\n  method: post\n  operationId: getContactFromLiURL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filter/contacts\n  method: post\n  operationId: getCompanyId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filter/contacts/domain\n  method: post\n  operationId: getContactsByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filter/contacts/v2\n  method: post\n  operationId: searchContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/check\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/create\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/update\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/adapt-io/agentic-access/adapt-io-agentic-access.yml
summary_line: 24 operations · 9 acting
tags:
- B2B Data
- Contact Data
- Company Data
- Lead Intelligence
- Sales Intelligence
- Sales Acceleration
- Data Enrichment
- Prospecting
- Lead Generation
- Email Finder
- Account Based Marketing
- CRM Enrichment
- Marketing
- Sales
---
