---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: mailvalid-io-credits-api-openapi.yml
  format: yaml
  label: MailValid Credits API
  slug: mailvalid-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailvalid-io/openapi/mailvalid-io-credits-api-openapi.yml
- filename: mailvalid-io-verification-api-openapi.yml
  format: yaml
  label: MailValid Verification API
  slug: mailvalid-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailvalid-io/openapi/mailvalid-io-verification-api-openapi.yml
- filename: mailvalid-io-webhooks-api-openapi.yml
  format: yaml
  label: MailValid Webhooks API
  slug: mailvalid-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailvalid-io/openapi/mailvalid-io-webhooks-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MailValid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MailValid exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MailValid
provider_slug: mailvalid-io
slug: mailvalid-io-agentic-access
source_filename: mailvalid-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mailvalid-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/verify/single\n  method: post\n  operationId: verify_single_email_api_v1_verify_single_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/bulk\n  method: post\n  operationId: verify_bulk_emails_api_v1_verify_bulk_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/bulk\n  method: get\n  operationId: list_bulk_jobs_api_v1_verify_bulk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/bulk/{job_id}\n  method: get\n  operationId: get_bulk_job_status_api_v1_verify_bulk__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify/bulk/{job_id}\n  method: delete\n  operationId: cancel_bulk_job_api_v1_verify_bulk__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/bulk/{job_id}/download\n  method: get\n  operationId: download_bulk_results_api_v1_verify_bulk__job_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: get_credits_api_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/secret\n  method: get\n  operationId: get_webhook_secret_api_v1_webhooks_secret_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/bounce\n  method:\
  \ post\n  operationId: receive_bounce_webhook_api_v1_webhooks_bounce_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mailvalid-io/agentic-access/mailvalid-io-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Email Verification
- Data Hygiene
- API Service
- Software-as-a-Service
- B2B
---
