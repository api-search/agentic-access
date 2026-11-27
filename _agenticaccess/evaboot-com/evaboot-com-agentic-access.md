---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: evaboot-com-account-api-openapi.yml
  format: yaml
  label: Evaboot Account API
  slug: evaboot-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-account-api-openapi.yml
- filename: evaboot-com-email-finder-api-openapi.yml
  format: yaml
  label: Evaboot Email Finder API
  slug: evaboot-com-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-email-finder-api-openapi.yml
- filename: evaboot-com-email-verifier-api-openapi.yml
  format: yaml
  label: Evaboot Email Verifier API
  slug: evaboot-com-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-email-verifier-api-openapi.yml
- filename: evaboot-com-linkedin-extraction-api-openapi.yml
  format: yaml
  label: Evaboot LinkedIn Extraction API
  slug: evaboot-com-linkedin-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-linkedin-extraction-api-openapi.yml
- filename: evaboot-com-search-builder-api-openapi.yml
  format: yaml
  label: Evaboot Search Builder API
  slug: evaboot-com-search-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evaboot-com/openapi/evaboot-com-search-builder-api-openapi.yml
consequence_counts:
  read: 12
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Evaboot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Evaboot exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Evaboot
provider_slug: evaboot-com
slug: evaboot-com-agentic-access
source_filename: evaboot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/evaboot-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 10\n    connected: 12\n  by_consequence:\n    write: 10\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/extractions/recurring/\n  method: post\n  operationId: recurring_exports_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/recurring/\n  method: get\n  operationId: recurring_exports_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extractions/recurring/{schedule_id}/\n  method: get\n  operationId: recurring_exports_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extractions/recurring/{schedule_id}/\n  method: patch\n  operationId: recurring_exports_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/recurring/{schedule_id}/\n  method: delete\n  operationId: recurring_exports_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/url/\n  method: post\n  operationId: extractions_url_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/single/\n  method: post\n  operationId: extractions_single_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/profiles/\n  method: post\n  operationId: extractions_profiles_create\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extractions/\n  method: get\n  operationId: extractions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extractions/{extraction_id}/enrich\n  method: post\n  operationId: extractions_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extractions/{extraction_id}/\n  method: get\n  operationId: extractions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-finder/\n  method: post\n\
  \  operationId: email_finder_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-finder/\n  method: get\n  operationId: email_finder_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-finder/single/\n  method: post\n  operationId: email_finder_single_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-finder/{job_id}/\n  method: get\n  operationId: email_finder_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-validation/\n  method: post\n  operationId: email_validation_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-validation/\n  method: get\n  operationId: email_validation_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-validation/single/\n  method: post\n  operationId: email_validation_single_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-validation/{job_id}/\n  method: get\n  operationId: email_validation_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quota/\n  method: get\n  operationId: quota_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/linkedin-session/\n  method: post\n  operationId: account_linkedin_session_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search-builder/\n  method: post\n  operationId: search_builder_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/evaboot-com/agentic-access/evaboot-com-agentic-access.yml
summary_line: 22 operations · 10 acting
tags:
- Lead Generation
- Sales
- Data Cleaning
- Email Verification
- Chrome Extension
---
