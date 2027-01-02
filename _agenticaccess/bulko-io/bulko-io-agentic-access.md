---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: bulko-io-account-api-openapi.yml
  format: yaml
  label: Bulko Account API
  slug: bulko-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-account-api-openapi.yml
- filename: bulko-io-campaigns-api-openapi.yml
  format: yaml
  label: Bulko Campaigns API
  slug: bulko-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-campaigns-api-openapi.yml
- filename: bulko-io-email-verifier-api-openapi.yml
  format: yaml
  label: Bulko Email Verifier API
  slug: bulko-io-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-email-verifier-api-openapi.yml
- filename: bulko-io-replies-api-openapi.yml
  format: yaml
  label: Bulko Replies API
  slug: bulko-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-replies-api-openapi.yml
- filename: bulko-io-smtp-access-api-openapi.yml
  format: yaml
  label: Bulko SMTP Access API
  slug: bulko-io-smtp-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-smtp-access-api-openapi.yml
- filename: bulko-io-subscribers-api-openapi.yml
  format: yaml
  label: Bulko Subscribers API
  slug: bulko-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-subscribers-api-openapi.yml
- filename: bulko-io-suppressions-api-openapi.yml
  format: yaml
  label: Bulko Suppressions API
  slug: bulko-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-suppressions-api-openapi.yml
- filename: bulko-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulko Webhooks API
  slug: bulko-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-webhooks-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bulko Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Bulko exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bulko
provider_slug: bulko-io
slug: bulko-io-agentic-access
source_filename: bulko-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/bulko-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 4\n    connected: 9\n  by_consequence:\n    write: 4\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /campaigns/launch\n  method: post\n  operationId: launchCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/stats\n  method: get\n  operationId: getCampaignStats\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscribers/import\n  method: post\n  operationId: importSubscribers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replies\n  method: get\n  operationId: listReplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/balance\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /smtp/accesses\n  method: get\n  operationId: listSmtpAccesses\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppressions\n  method: get\n  operationId: listSuppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppressions/check\n  method: get\n  operationId: checkSuppression\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verifyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify/jobs\n  method: get\n  operationId: listVerifyJobs\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify/jobs\n  method: post\n  operationId: createVerifyJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify/jobs/{job_id}\n  method: get\n  operationId: getVerifyJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify/jobs/{job_id}/results\n  method: get\n  operationId: getVerifyJobResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bulko-io/agentic-access/bulko-io-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Email
- B2B
- Marketing
---
