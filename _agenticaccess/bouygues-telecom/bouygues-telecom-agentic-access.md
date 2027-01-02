---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: bouygues-telecom-checkeligibilityforportability-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Eligibility For Portability API
  slug: bouygues-telecom-checkeligibilityforportability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkeligibilityforportability-api-openapi.yml
- filename: bouygues-telecom-checkemailaddress-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Email Address API
  slug: bouygues-telecom-checkemailaddress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkemailaddress-api-openapi.yml
- filename: bouygues-telecom-checkiban-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Iban API
  slug: bouygues-telecom-checkiban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkiban-api-openapi.yml
- filename: bouygues-telecom-createcustomeraccount-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Create Customer Account API
  slug: bouygues-telecom-createcustomeraccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-createcustomeraccount-api-openapi.yml
- filename: bouygues-telecom-customer-management-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Customer Management API
  slug: bouygues-telecom-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-customer-management-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bouygues Telecom Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Bouygues Telecom exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bouygues Telecom
provider_slug: bouygues-telecom
slug: bouygues-telecom-agentic-access
source_filename: bouygues-telecom-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/bouygues-telecom-check-email-address-openapi.yml, openapi/bouygues-telecom-check-iban-openapi.yml,\n  openapi/bouygues-telecom-check-mobile-data-usage-openapi.yml, openapi/bouygues-telecom-check-portability-openapi.yml,\n  openapi/bouygues-telecom-create-customer-account-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/customer-management/email-addresses/check\n  method: post\n  operationId: checkEmailAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-management/ibans/check\n  method: post\n  operationId: checkIban\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer-management/v1/usage-consumptions/mobile-data\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer-management/portabilities/check-eligibility\n  method: post\n  operationId: checkEligibilityForPortability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-management/customer-accounts\n  method: post\n  operationId: createCustomerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bouygues-telecom/agentic-access/bouygues-telecom-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Company
- Telecommunications
- Mobile
- Internet Service Provider
- France
- Customer Management
---
