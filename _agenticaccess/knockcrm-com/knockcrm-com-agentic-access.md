---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: knockcrm-com-appointment-api-openapi.yml
  format: yaml
  label: Knock Appointment API
  slug: knockcrm-com-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-appointment-api-openapi.yml
- filename: knockcrm-com-community-api-openapi.yml
  format: yaml
  label: Knock Community API
  slug: knockcrm-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-community-api-openapi.yml
- filename: knockcrm-com-prospect-api-openapi.yml
  format: yaml
  label: Knock Prospect API
  slug: knockcrm-com-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-prospect-api-openapi.yml
- filename: knockcrm-com-users-api-openapi.yml
  format: yaml
  label: Knock Users API
  slug: knockcrm-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-users-api-openapi.yml
- filename: knockcrm-com-visit-api-openapi.yml
  format: yaml
  label: Knock Visit API
  slug: knockcrm-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knockcrm-com/openapi/knockcrm-com-visit-api-openapi.yml
consequence_counts:
  read: 6
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Knock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Knock exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Knock
provider_slug: knockcrm-com
slug: knockcrm-com-agentic-access
source_filename: knockcrm-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/knockcrm-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n    connected: 6\n  by_consequence:\n    write: 10\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /appointment/{appointmentId}/cancel\n  method: put\n  operationId: c2767371-8384-406e-d495-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /appointment/request\n  method: post\n  operationId: 9040cf5c-6656-4456-d496-08db9f5c52d4\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /community/{communityId}/available-times\n  method: get\n  operationId: b42cfac1-2d36-4028-d497-08db9f5c52d4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/{communityId}/sources\n  method: get\n  operationId: 7d29bcdf-3ad5-46ce-d498-08db9f5c52d4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospect\n  method: post\n  operationId: 4c854222-fc01-4baa-d6b1-08db9f5cae45\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}\n  method: get\n  operationId: 7a90abb5-4018-4889-d499-08db9f5c52d4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospect/{prospectId}\n  method: put\n  operationId: 50000dd2-4b6a-440f-d49a-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}/activity\n  method: post\n  operationId: 3b34fec5-3f6a-4d27-d49d-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}/call\n  method: post\n  operationId: 2c6285e3-fd10-46eb-d49b-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}/chat\n  method: post\n  operationId: 3a9f333d-54ef-45ca-d49c-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}/email\n  method: post\n  operationId:\
  \ 40cb67f9-2e82-4827-d6b3-08db9f5cae45\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/{prospectId}/events\n  method: get\n  operationId: 96b469cf-6df5-44ba-d49f-08db9f5c52d4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospect/{prospectId}/sms\n  method: post\n  operationId: 38412f22-03e8-4e4f-d49e-08db9f5c52d4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospect/find\n  method: get\n  operationId:\
  \ cb10762f-14de-4a00-d6b2-08db9f5cae45\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community/{communityId}/users\n  method: get\n  operationId: fc4663b5-4a19-47a5-d6b7-08db9f5cae45\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visit\n  method: post\n  operationId: eca5ab65-5f4b-40f2-d6b8-08db9f5cae45\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/knockcrm-com/agentic-access/knockcrm-com-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Company
- CRM
- Property Management
- Multifamily
- Real Estate
- Leasing
- PropTech
- RealPage
---
