---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 2
api_specs:
- filename: tooltrace-io-analysis-api-openapi.yml
  format: yaml
  label: ToolTrace Analysis API
  slug: tooltrace-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-analysis-api-openapi.yml
- filename: tooltrace-io-extraction-api-openapi.yml
  format: yaml
  label: ToolTrace Extraction API
  slug: tooltrace-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-extraction-api-openapi.yml
- filename: tooltrace-io-verification-api-openapi.yml
  format: yaml
  label: ToolTrace Verification API
  slug: tooltrace-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooltrace-io/openapi/tooltrace-io-verification-api-openapi.yml
consequence_counts:
  read: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ToolTrace Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'ToolTrace exposes 13 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ToolTrace
provider_slug: tooltrace-io
slug: tooltrace-io-agentic-access
source_filename: tooltrace-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tooltrace-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 11\n    connected: 2\n  by_consequence:\n    write: 11\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sitemap-inspector\n  method: post\n  operationId: inspect_xml_sitemap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract\n  method: post\n  operationId: extract_webpage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/metadata\n  method: post\n  operationId: extract_metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links\n  method: post\n  operationId: extract_links\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schema\n  method: post\n  operationId: extract_structured_data\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo-audit\n  method: post\n  operationId: audit_webpage_seo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email\n  method: post\n  operationId: verify_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email/batch\n\
  \  method: post\n  operationId: verify_email_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email/jobs\n  method: post\n  operationId: create_api_verifier_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email/jobs/{job_id}\n  method: get\n  operationId: get_api_verifier_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify-email/jobs/{job_id}\n  method: delete\n  operationId:\
  \ cancel_api_verifier_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email/jobs/{job_id}/results.csv\n  method: get\n  operationId: download_api_verifier_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tech-stack\n  method: post\n  operationId: detect_tech_stack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tooltrace-io/agentic-access/tooltrace-io-agentic-access.yml
summary_line: 13 operations · 11 acting
tags:
- Email Verification
- Web Scraping
- SEO
- Data Enrichment
- API Platform
- Company
---
