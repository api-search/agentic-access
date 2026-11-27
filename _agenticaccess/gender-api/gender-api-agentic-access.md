---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: gender-api-country-of-origin-api-openapi.yml
  format: yaml
  label: Gender API Country Of Origin API
  slug: gender-api-country-of-origin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gender-api/openapi/gender-api-country-of-origin-api-openapi.yml
- filename: gender-api-gender-api-openapi.yml
  format: yaml
  label: Gender API Gender API
  slug: gender-api-gender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gender-api/openapi/gender-api-gender-api-openapi.yml
- filename: gender-api-statistic-api-openapi.yml
  format: yaml
  label: Gender API Statistic API
  slug: gender-api-statistic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gender-api/openapi/gender-api-statistic-api-openapi.yml
- filename: gender-api-signup-api-openapi.yml
  format: yaml
  label: Gender API Signup API
  slug: gender-api-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gender-api/openapi/gender-api-signup-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gender API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Gender API exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gender API
provider_slug: gender-api
slug: gender-api-agentic-access
source_filename: gender-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gender-api-country-of-origin-api-openapi.yml, openapi/gender-api-gender-api-openapi.yml,\n  openapi/gender-api-signup-api-openapi.yml, openapi/gender-api-statistic-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /country-of-origin\n  method: post\n  operationId: postCountryOfOrigin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-first-name\n  method: post\n  operationId: postGenderByFirstName\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-full-name\n  method: post\n  operationId: postGenderByFullName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-email-address\n  method: post\n  operationId: postGenderByEmailAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-first-name-multiple\n  method: post\n  operationId: postGenderByFirstNameMultiple\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-full-name-multiple\n  method: post\n  operationId: postGenderByFullNameMultiple\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gender/by-email-address-multiple\n  method: post\n  operationId: postGenderByEmailAddressMultiple\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-up\n  method: post\n  operationId: postSignUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statistic\n  method: get\n  operationId: getStatistic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gender-api/agentic-access/gender-api-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Artificial Intelligence
- Demographics
- Gender
- Identity
- Name
- Personal Data
---
