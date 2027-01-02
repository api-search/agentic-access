---
acting_count: 97
action_class_counts:
  acting: 97
  connected: 48
api_specs:
- filename: tsgglobal-administration-api-openapi.yml
  format: yaml
  label: TSG Global Administration API
  slug: tsgglobal-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-administration-api-openapi.yml
- filename: tsgglobal-brands-api-openapi.yml
  format: yaml
  label: TSG Global Brands API
  slug: tsgglobal-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-brands-api-openapi.yml
- filename: tsgglobal-business-applications-api-openapi.yml
  format: yaml
  label: TSG Global Business applications API
  slug: tsgglobal-business-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-applications-api-openapi.yml
- filename: tsgglobal-business-questions-api-openapi.yml
  format: yaml
  label: TSG Global Business questions API
  slug: tsgglobal-business-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-questions-api-openapi.yml
- filename: tsgglobal-campaigns-api-openapi.yml
  format: yaml
  label: TSG Global Campaigns API
  slug: tsgglobal-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-campaigns-api-openapi.yml
- filename: tsgglobal-getting-started-api-openapi.yml
  format: yaml
  label: TSG Global Getting started API
  slug: tsgglobal-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-getting-started-api-openapi.yml
- filename: tsgglobal-guided-intake-api-openapi.yml
  format: yaml
  label: TSG Global Guided intake API
  slug: tsgglobal-guided-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-guided-intake-api-openapi.yml
- filename: tsgglobal-mms-api-openapi.yml
  format: yaml
  label: TSG Global MMS API
  slug: tsgglobal-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-api-openapi.yml
- filename: tsgglobal-mms-templates-api-openapi.yml
  format: yaml
  label: TSG Global MMS templates API
  slug: tsgglobal-mms-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-templates-api-openapi.yml
- filename: tsgglobal-number-configuration-api-openapi.yml
  format: yaml
  label: TSG Global Number configuration API
  slug: tsgglobal-number-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-configuration-api-openapi.yml
- filename: tsgglobal-number-pools-api-openapi.yml
  format: yaml
  label: TSG Global Number pools API
  slug: tsgglobal-number-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-pools-api-openapi.yml
- filename: tsgglobal-partner-assessment-api-openapi.yml
  format: yaml
  label: TSG Global Partner assessment API
  slug: tsgglobal-partner-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-partner-assessment-api-openapi.yml
- filename: tsgglobal-registrations-api-openapi.yml
  format: yaml
  label: TSG Global Registrations API
  slug: tsgglobal-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-registrations-api-openapi.yml
- filename: tsgglobal-sms-api-openapi.yml
  format: yaml
  label: TSG Global SMS API
  slug: tsgglobal-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-sms-api-openapi.yml
consequence_counts:
  physical: 10
  read: 48
  safety-critical: 4
  write: 83
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: TSG Global Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /number-pool-requests/{ref}/dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /number-pool-requests/{ref}/dispatch/resolution
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/dids/{number}/mms/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sms-enablement
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /brands/{ref}/otp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intakes/{ref}/sole-proprietor/mobile
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intakes/{ref}/sole-proprietor/profile/correct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /intakes/{ref}/sole-proprietor/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mms/templates/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner-tools/toll-free-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tnid-documents/{ref}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tnid-forms/{ref}/unpublish
operation_count: 145
overview: 'TSG Global exposes 145 API operations that an AI agent could call, of which 97 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 83 write, 10 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TSG Global
provider_slug: tsgglobal
slug: tsgglobal-agentic-access
source_filename: tsgglobal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tsgglobal-campaign-manager-openapi.yml, openapi/tsgglobal-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 145\n  by_action_class:\n    connected: 48\n    acting: 97\n  by_consequence:\n    read: 48\n    write: 83\n    physical: 10\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /application-submissions\n  method: get\n  operationId: list_application_submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-submissions\n  method: post\n  operationId: submit_spreadsheet_application\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-submissions/upload\n  method: post\n  operationId: upload_application_submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-submissions/{ref}\n  method: get\n  operationId: get_application_submission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /application-submissions/{ref}/response\n  method: post\n  operationId: respond_application_submission\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /application-submissions/{ref}/review\n  method: post\n  operationId: publish_application_submission_review\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments\n  method: get\n  operationId: list_assessments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments\n  method: post\n  operationId: create_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{ref}\n  method: get\n  operationId: get_assessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{ref}/export\n  method: get\n  operationId: export_assessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assessments/{ref}/finalize\n  method: post\n  operationId: finalize_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /assessments/{ref}/research\n  method: post\n  operationId: research_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{ref}/respond\n  method: post\n  operationId: respond_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assessments/{ref}/review\n  method: post\n  operationId: review_assessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands\n  method: get\n  operationId: list_brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: post\n  operationId: create_brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/scan\n  method: post\n  operationId: brand_scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}\n\
  \  method: get\n  operationId: get_brand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{ref}\n  method: patch\n  operationId: patch_brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}/campaigns\n  method: post\n  operationId: create_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}/campaigns/generate\n  method: post\n  operationId: generate_campaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}/otp\n  method: get\n  operationId: check_otp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{ref}/otp\n  method: post\n  operationId: request_otp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}/otp/verify\n  method: post\n  operationId: verify_otp\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brands/{ref}/scan\n  method: get\n  operationId: brand_scan_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{ref}/submit\n  method: post\n  operationId: submit_brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /business-applications/import\n  method: post\n  operationId: import_business_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /business-applications/{ref}\n  method: get\n  operationId: get_business_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign-work-queue\n  method: get\n  operationId: get_campaign_work_queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  operationId: list_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}\n  method: get\n  operationId: get_campaign\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}\n  method: patch\n  operationId: patch_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/approve\n  method: post\n  operationId: approve_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/deactivate\n  method: post\n  operationId: deactivate_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/expedite\n  method: get\n  operationId: get_campaign_expedite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/expedite\n  method: post\n  operationId: request_campaign_expedite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/expedite/authorize\n  method: post\n  operationId: authorize_campaign_expedite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/expedite/consent\n  method: post\n  operationId: consent_campaign_expedite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/expedite/quote\n  method: post\n  operationId: quote_campaign_expedite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/messages\n  method: get\n  operationId: get_campaign_messages\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/messages\n  method: post\n  operationId: reply_campaign_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/reconcile\n  method: post\n  operationId: reconcile_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/resubmit\n  method: post\n  operationId: resubmit_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/review-feedback\n  method: get\n  operationId: get_campaign_review_feedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/review-feedback\n  method: post\n  operationId: respond_campaign_review_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/review-feedback/prepare\n  method: post\n  operationId: prepare_campaign_review_feedback\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/review-feedback/progress\n  method: get\n  operationId: get_prepared_review_progress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/review-feedback/release\n  method: post\n  operationId: authorize_prepared_review_release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/revise\n  method: post\n  operationId: revise_campaign\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/source-release\n  method: get\n  operationId: get_source_application_release\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/source-release\n  method: post\n  operationId: authorize_source_application_release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/submit\n  method: post\n  operationId: submit_campaign\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/website-monitoring\n  method: get\n  operationId: get_campaign_website_monitoring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{ref}/website-monitoring\n  method: patch\n  operationId: configure_campaign_website_monitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/website-monitoring/baseline\n  method: post\n  operationId: approve_campaign_website_baseline\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{ref}/website-monitoring/review\n  method: post\n  operationId: resolve_campaign_website_review\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communications/{ref}\n  method: get\n  operationId: get_operational_communication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: list_companies\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getting-started\n  method: get\n  operationId: get_started\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inquiries\n  method: get\n  operationId: list_inquiries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inquiries\n  method: post\n  operationId: create_inquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inquiries/{ref}\n  method: get\n  operationId: get_inquiry\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inquiries/{ref}/messages\n  method: post\n  operationId: respond_inquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inquiries/{ref}/research\n  method: post\n  operationId: request_inquiry_research\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inquiries/{ref}/staff-review\n  method: post\n  operationId: review_inquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake-capabilities\n  method: get\n  operationId: get_intake_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intakes\n  method: get\n  operationId: list_intakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intakes\n  method: post\n  operationId: create_intake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}\n  method: get\n\
  \  operationId: get_intake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intakes/{ref}\n  method: patch\n  operationId: patch_intake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/confirm\n  method: post\n  operationId: confirm_intake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/prepare\n  method: post\n  operationId: prepare_intake\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor\n  method: get\n  operationId: get_sole_proprietor_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intakes/{ref}/sole-proprietor/brand\n  method: post\n  operationId: prepare_sole_proprietor_brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/campaign\n  method: post\n  operationId: prepare_sole_proprietor_campaign\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/evidence\n  method: post\n  operationId: verify_sole_proprietor_evidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/mobile\n  method: post\n  operationId: request_sole_proprietor_mobile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/mobile/check\n  method: post\n  operationId: check_sole_proprietor_mobile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/mobile/correct\n  method: post\n  operationId: correct_sole_proprietor_mobile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/pages\n  method: post\n  operationId: check_sole_proprietor_pages\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/profile\n  method: post\n  operationId: link_sole_proprietor_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/profile/correct\n  method: post\n  operationId: repair_sole_proprietor_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/sandbox/tnid-sign-in\n  method: post\n  operationId: simulate_sole_proprietor_tnid_sign_in\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/sandbox/yes\n  method: post\n  operationId: simulate_sole_proprietor_yes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/sole-proprietor/submit\n  method: post\n  operationId: submit_sole_proprietor_campaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/tnid\n  method: get\n  operationId: get_tnid_workspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intakes/{ref}/tnid-profile\n  method: post\n  operationId: create_intake_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/tnid/documents\n  method: post\n  operationId: upload_tnid_document\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/tnid/forms\n  method: post\n  operationId: propose_tnid_form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intakes/{ref}/tnid/refresh\n  method: post\n  operationId: refresh_tnid_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests\n\
  \  method: get\n  operationId: list_number_pool_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /number-pool-requests\n  method: post\n  operationId: create_number_pool_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}\n  method: get\n  operationId: get_number_pool_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /number-pool-requests/{ref}\n  method: patch\n  operationId: update_number_pool_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}/dispatch\n  method: post\n  operationId: authorize_number_pool_dispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /number-pool-requests/{ref}/dispatch/resolution\n  method: post\n  operationId: resolve_number_pool_dispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /number-pool-requests/{ref}/evidence\n  method: post\n  operationId: verify_number_pool_prerequisites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}/numbers\n  method: post\n  operationId: set_number_pool_numbers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}/preparation\n  method: post\n  operationId: prepare_number_pool_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}/provider-result\n  method: post\n  operationId: review_number_pool_provider_result\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /number-pool-requests/{ref}/reconciliation\n  method: post\n  operationId: reconcile_number_pool_assignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32\
  \ KB (45 KB total) ---\n# Full source: https://artifacts.apis.io/tsgglobal/agentic-access/tsgglobal-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/tsgglobal/agentic-access/tsgglobal-agentic-access.yml
summary_line: 145 operations · 97 acting · 4 human-in-the-loop
tags:
- Company
- Telecommunications
- SMS
- MMS
- Voice
- Phone Numbers
- 10DLC
- Messaging Compliance
- CPaaS
---
