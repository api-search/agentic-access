---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: vouched0c75-aml-api-openapi.yml
  format: yaml
  label: Vouched Aml API
  slug: vouched0c75-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-aml-api-openapi.yml
- filename: vouched0c75-crosscheck-api-openapi.yml
  format: yaml
  label: Vouched Crosscheck API
  slug: vouched0c75-crosscheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-crosscheck-api-openapi.yml
- filename: vouched0c75-dob-api-openapi.yml
  format: yaml
  label: Vouched Dob API
  slug: vouched0c75-dob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-dob-api-openapi.yml
- filename: vouched0c75-documents-api-openapi.yml
  format: yaml
  label: Vouched Documents API
  slug: vouched0c75-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-documents-api-openapi.yml
- filename: vouched0c75-invites-api-openapi.yml
  format: yaml
  label: Vouched Invites API
  slug: vouched0c75-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-invites-api-openapi.yml
- filename: vouched0c75-jobs-api-openapi.yml
  format: yaml
  label: Vouched Jobs API
  slug: vouched0c75-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-jobs-api-openapi.yml
- filename: vouched0c75-ssn-api-openapi.yml
  format: yaml
  label: Vouched Ssn API
  slug: vouched0c75-ssn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-ssn-api-openapi.yml
- filename: vouched0c75-tin-api-openapi.yml
  format: yaml
  label: Vouched Tin API
  slug: vouched0c75-tin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-tin-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vouched Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/invites
operation_count: 20
overview: 'Vouched exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vouched
provider_slug: vouched0c75
slug: vouched0c75-agentic-access
source_filename: vouched0c75-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/vouched0c75-vouched-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 8\n    acting: 12\n  by_consequence:\n    read: 8\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/aml\n  method: get\n  operationId: amlJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aml\n  method: post\n  operationId: submitAmlJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dob/verify\n  method: post\n  operationId: dobJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ecbsv-ssn/verify\n  method: post\n  operationId: ecbsv_ssnJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identity/crosscheck\n  method: post\n  operationId: crossCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/identity/documents\n  method: get\n  operationId: getDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invites\n  method: post\n  operationId: sendInvites\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/invites\n  method: get\n  operationId: listInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invites/{id}/resend\n\
  \  method: post\n  operationId: resendInvites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs\n  method: get\n  operationId: findJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs\n  method: post\n  operationId: SubmitJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{id}\n  method: delete\n  operationId: deleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{id}/download\n  method: get\n  operationId: downloadJobPDF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{id}/review\n  method: put\n  operationId: UpdateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/private-ssn/verify\n\
  \  method: post\n  operationId: private_ssnJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tin/jobs/{id}\n  method: get\n  operationId: tinJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tin/verify\n  method: post\n  operationId: tinVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/aml\n  method: post\n  operationId: submit-aml-enhanced-monitoring\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/aml/{id}\n  method: get\n  operationId: get-aml-enhanced-monitoring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vouched0c75/agentic-access/vouched0c75-agentic-access.yml
summary_line: 20 operations · 12 acting
tags:
- Identity
- Verification
- KYA
- Platform
---
