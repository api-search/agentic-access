---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 9
api_specs:
- filename: kaidn-io-bulk-api-openapi.yml
  format: yaml
  label: Kaidn Bulk API
  slug: kaidn-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-bulk-api-openapi.yml
- filename: kaidn-io-checks-api-openapi.yml
  format: yaml
  label: Kaidn Checks API
  slug: kaidn-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-checks-api-openapi.yml
- filename: kaidn-io-config-api-openapi.yml
  format: yaml
  label: Kaidn Config API
  slug: kaidn-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-config-api-openapi.yml
- filename: kaidn-io-events-api-openapi.yml
  format: yaml
  label: Kaidn Events API
  slug: kaidn-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-events-api-openapi.yml
- filename: kaidn-io-lists-api-openapi.yml
  format: yaml
  label: Kaidn Lists API
  slug: kaidn-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-lists-api-openapi.yml
- filename: kaidn-io-privacy-api-openapi.yml
  format: yaml
  label: Kaidn Privacy API
  slug: kaidn-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-privacy-api-openapi.yml
- filename: kaidn-io-scoring-api-openapi.yml
  format: yaml
  label: Kaidn Scoring API
  slug: kaidn-io-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-scoring-api-openapi.yml
- filename: kaidn-io-service-api-openapi.yml
  format: yaml
  label: Kaidn Service API
  slug: kaidn-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-service-api-openapi.yml
consequence_counts:
  read: 9
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kaidn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Kaidn exposes 25 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaidn
provider_slug: kaidn-io
slug: kaidn-io-agentic-access
source_filename: kaidn-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/kaidn-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 9\n    acting: 16\n  by_consequence:\n    read: 9\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ip\n  method: get\n  operationId: getIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: post\n  operationId: postCheck\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check/email\n  method: post\n  operationId: postCheckEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check/ip\n  method: post\n  operationId: postCheckIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check/phone\n  method: post\n  operationId:\
  \ postCheckPhone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lookups\n  method: get\n  operationId: getLookups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/score\n  method: post\n  operationId: postScore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/score\n  method: post\n  operationId: postBatchScore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/check/email\n  method: post\n  operationId: postBatchCheckEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/check/ip\n  method: post\n  operationId: postBatchCheckIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/check/phone\n  method: post\n  operationId: postBatchCheckPhone\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/lists\n  method: post\n  operationId: postBatchLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/label\n  method: post\n  operationId: postLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forget\n  method: post\n  operationId: postForget\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subject\n  method: post\n  operationId: postSubject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions\n  method: get\n  operationId: getSuppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/device/{deviceId}/observations\n  method: get\n  operationId: getDeviceByDeviceIdObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config\n  method: get\n  operationId: getConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config\n  method: put\n  operationId: putConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/lists\n  method: get\n  operationId: getLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists\n  method: post\n  operationId: postLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists/{id}\n  method: delete\n  operationId: deleteListsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kaidn-io/agentic-access/kaidn-io-agentic-access.yml
summary_line: 25 operations · 16 acting
tags:
- Company
- Fraud Detection
- Fraud Prevention
- Risk Scoring
- Device Fingerprinting
- IP Intelligence
- Email Verification
- Account Takeover
- Security
- MCP
---
