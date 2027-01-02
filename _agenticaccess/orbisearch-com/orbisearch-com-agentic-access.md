---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: orbisearch-com-public-api-v1-api-openapi.yml
  format: yaml
  label: OrbiSearch Public API v1 API
  slug: orbisearch-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-public-api-v1-api-openapi.yml
- filename: orbisearch-com-unlimited-plans-api-openapi.yml
  format: yaml
  label: OrbiSearch Unlimited Plans API
  slug: orbisearch-com-unlimited-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-unlimited-plans-api-openapi.yml
consequence_counts:
  read: 13
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OrbiSearch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'OrbiSearch exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OrbiSearch
provider_slug: orbisearch-com
slug: orbisearch-com-agentic-access
source_filename: orbisearch-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/orbisearch-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 13\n    acting: 6\n  by_consequence:\n    read: 13\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/verify\n  method: get\n  operationId: verify_single_email_v1_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-lookup\n  method: post\n  operationId: lookup_email_v1_email_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/company-enrichment\n  method: get\n  operationId: company_enrichment_v1_company_enrichment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-enrichment/bulk\n  method: post\n  operationId: submit_company_enrichment_bulk_v1_company_enrichment_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-enrichment/bulk/{job_id}\n  method: get\n  operationId: get_company_enrichment_bulk_status_v1_company_enrichment_bulk__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-enrichment/bulk/{job_id}/results\n\
  \  method: get\n  operationId: get_company_enrichment_bulk_results_v1_company_enrichment_bulk__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk-lookup\n  method: post\n  operationId: submit_bulk_lookup_v1_bulk_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bulk-lookup/{job_id}\n  method: get\n  operationId: get_bulk_lookup_status_v1_bulk_lookup__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk-lookup/{job_id}/results\n  method: get\n  operationId: get_bulk_lookup_results_v1_bulk_lookup__job_id__results_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk\n  method: post\n  operationId: submit_bulk_verification_v1_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bulk/{job_id}\n  method: get\n  operationId: get_bulk_job_status_v1_bulk__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk/{job_id}/results\n  method: get\n  operationId: get_bulk_job_results_v1_bulk__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/content-spam-check\n  method: post\n  operationId: content_spam_check_v1_content_spam_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: get_credits_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/unlimited/email-lookup\n  method: post\n  operationId: unlimited_lookup_email_v1_unlimited_email_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/unlimited/bulk-lookup\n  method: post\n  operationId: unlimited_submit_bulk_lookup_v1_unlimited_bulk_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unlimited/bulk-lookup/{job_id}\n  method: get\n  operationId: unlimited_bulk_lookup_status_v1_unlimited_bulk_lookup__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/unlimited/bulk-lookup/{job_id}/results\n  method: get\n  operationId: unlimited_bulk_lookup_results_v1_unlimited_bulk_lookup__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/unlimited/usage\n  method: get\n  operationId: unlimited_usage_v1_unlimited_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/orbisearch-com/agentic-access/orbisearch-com-agentic-access.yml
summary_line: 19 operations · 6 acting
tags:
- Email Verification
- Email Enrichment
- B2B Data
- Data Platforms
---
