---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 6
api_specs:
- filename: revenuebase-account-api-openapi.yml
  format: yaml
  label: RevenueBase Account API
  slug: revenuebase-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-account-api-openapi.yml
- filename: revenuebase-email-api-openapi.yml
  format: yaml
  label: RevenueBase Email API
  slug: revenuebase-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-email-api-openapi.yml
- filename: revenuebase-jobs-api-openapi.yml
  format: yaml
  label: RevenueBase Jobs API
  slug: revenuebase-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-jobs-api-openapi.yml
- filename: revenuebase-organization-api-openapi.yml
  format: yaml
  label: RevenueBase Organization API
  slug: revenuebase-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-organization-api-openapi.yml
- filename: revenuebase-health-api-openapi.yml
  format: yaml
  label: RevenueBase Health API
  slug: revenuebase-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-health-api-openapi.yml
- filename: revenuebase-contact-api-openapi.yml
  format: yaml
  label: RevenueBase Contact API
  slug: revenuebase-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuebase/openapi/revenuebase-contact-api-openapi.yml
consequence_counts:
  read: 6
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RevenueBase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'RevenueBase exposes 13 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RevenueBase
provider_slug: revenuebase
slug: revenuebase-agentic-access
source_filename: revenuebase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/revenuebase-account-api-openapi.yml, openapi/revenuebase-contact-api-openapi.yml,\n  openapi/revenuebase-email-api-openapi.yml, openapi/revenuebase-health-api-openapi.yml, openapi/revenuebase-jobs-api-openapi.yml,\n  openapi/revenuebase-organization-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 6\n    acting: 7\n  by_consequence:\n    read: 6\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/account/balance\n  method: get\n  operationId: get_usage_v2_account_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/account/api-keys/rotate\n  method: post\n  operationId: rotate_api_key_v2_account_api_keys_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contact/refresh/email\n  method: post\n  operationId: refresh_email_v2_contact_refresh_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/verify\n  method: post\n  operationId: verify_email_v2_email_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/verify/batch\n  method: post\n  operationId: verify_email_batch_v2_email_verify_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: health_ready_health_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/jobs\n\
  \  method: get\n  operationId: list_jobs_v2_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/jobs/{process_id}\n  method: get\n  operationId: get_job_v2_jobs__process_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/jobs/{process_id}/cancel\n  method: post\n  operationId: cancel_job_v2_jobs__process_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/jobs/{process_id}/download\n  method: get\n  operationId: download_job_v2_jobs__process_id__download_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/organization/resolve\n  method: post\n  operationId: resolve_company_v2_organization_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/organization/discover\n  method: post\n  operationId: discover_company_v2_organization_discover_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/revenuebase/agentic-access/revenuebase-agentic-access.yml
summary_line: 13 operations · 7 acting
tags:
- Company
- B2B Data
- Data Enrichment
- Email Verification
- Contact Data
- Company Data
- Lead Intelligence
- Sales Intelligence
- A2A
---
