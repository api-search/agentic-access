---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 13
api_specs:
- filename: creatorscore-io-account-api-openapi.yml
  format: yaml
  label: CreatorScore Account API
  slug: creatorscore-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-account-api-openapi.yml
- filename: creatorscore-io-background-checks-api-openapi.yml
  format: yaml
  label: CreatorScore Background Checks API
  slug: creatorscore-io-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-background-checks-api-openapi.yml
- filename: creatorscore-io-creators-api-openapi.yml
  format: yaml
  label: CreatorScore Creators API
  slug: creatorscore-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-creators-api-openapi.yml
- filename: creatorscore-io-jobs-api-openapi.yml
  format: yaml
  label: CreatorScore Jobs API
  slug: creatorscore-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-jobs-api-openapi.yml
- filename: creatorscore-io-rate-card-api-openapi.yml
  format: yaml
  label: CreatorScore Rate Card API
  slug: creatorscore-io-rate-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-rate-card-api-openapi.yml
- filename: creatorscore-io-reports-api-openapi.yml
  format: yaml
  label: CreatorScore Reports API
  slug: creatorscore-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-reports-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CreatorScore Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /account/payment-method
operation_count: 23
overview: 'CreatorScore exposes 23 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CreatorScore
provider_slug: creatorscore-io
slug: creatorscore-io-agentic-access
source_filename: creatorscore-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/creatorscore-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 13\n    acting: 10\n  by_consequence:\n    read: 13\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{platform}/{handle}\n  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/bulk\n\
  \  method: post\n  operationId: bulkCreators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/resolve\n  method: post\n  operationId: resolveCreatorByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/discover\n  method: post\n  operationId: discoverCreatorFootprint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /creators/score-footprint\n  method: post\n  operationId: scoreCreatorFootprintFresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/{platform}/{handle}/plan\n  method: get\n  operationId: getCreatorPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{platform}/{handle}/plan\n  method: put\n  operationId: setCreatorPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /creators/roster\n  method: get\n  operationId: getRoster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /background-checks\n  method: get\n  operationId: listBackgroundChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /background-checks\n  method: post\n  operationId: startBackgroundCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /background-checks/{id}\n  method: get\n  operationId: getBackgroundCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /account/payment-method\n  method: get\n  operationId: getPaymentMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/payment-method\n  method: post\n  operationId: createPaymentMethodSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /background-checks/{id}/contest\n  method: post\n  operationId: contestBackgroundCheckFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /creators/vet\n  method: post\n  operationId: vetCreator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/{platform}/{handle}/report\n  method: get\n  operationId: getCreatorReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{token}\n  method: get\n  operationId: downloadReportPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/verify\n  method: get\n  operationId: verifyReportFingerprint\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rate-card\n  method: get\n  operationId: getRateCardOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rate-card\n  method: post\n  operationId: calculateRateCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/bulk-status\n  method: post\n  operationId: bulkJobStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/creatorscore-io/agentic-access/creatorscore-io-agentic-access.yml
summary_line: 23 operations · 10 acting
tags:
- Company
- Influencer Marketing
- Creators
- Brand Safety
- Vetting
- Background Checks
- Trust Scores
- Attribution
- MCP
---
