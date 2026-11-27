---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: mapsharvest-com-admin-api-openapi.yml
  format: yaml
  label: Maps Harvest Admin API
  slug: mapsharvest-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-admin-api-openapi.yml
- filename: mapsharvest-com-api-keys-api-openapi.yml
  format: yaml
  label: Maps Harvest Api Keys API
  slug: mapsharvest-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-api-keys-api-openapi.yml
- filename: mapsharvest-com-billing-portal-api-openapi.yml
  format: yaml
  label: Maps Harvest Billing Portal API
  slug: mapsharvest-com-billing-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-billing-portal-api-openapi.yml
- filename: mapsharvest-com-campaigns-api-openapi.yml
  format: yaml
  label: Maps Harvest Campaigns API
  slug: mapsharvest-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-campaigns-api-openapi.yml
- filename: mapsharvest-com-checkout-api-openapi.yml
  format: yaml
  label: Maps Harvest Checkout API
  slug: mapsharvest-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-checkout-api-openapi.yml
- filename: mapsharvest-com-cities-api-openapi.yml
  format: yaml
  label: Maps Harvest Cities API
  slug: mapsharvest-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-cities-api-openapi.yml
- filename: mapsharvest-com-fields-api-openapi.yml
  format: yaml
  label: Maps Harvest Fields API
  slug: mapsharvest-com-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-fields-api-openapi.yml
- filename: mapsharvest-com-google-maps-scraper-api-api-openapi.yml
  format: yaml
  label: Maps Harvest Google Maps Scraper API
  slug: mapsharvest-com-google-maps-scraper-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-google-maps-scraper-api-api-openapi.yml
- filename: mapsharvest-com-health-api-openapi.yml
  format: yaml
  label: Maps Harvest Health API
  slug: mapsharvest-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-health-api-openapi.yml
- filename: mapsharvest-com-jobs-api-openapi.yml
  format: yaml
  label: Maps Harvest Jobs API
  slug: mapsharvest-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-jobs-api-openapi.yml
- filename: mapsharvest-com-regions-api-openapi.yml
  format: yaml
  label: Maps Harvest Regions API
  slug: mapsharvest-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-regions-api-openapi.yml
- filename: mapsharvest-com-resume-check-api-openapi.yml
  format: yaml
  label: Maps Harvest Resume Check API
  slug: mapsharvest-com-resume-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-resume-check-api-openapi.yml
- filename: mapsharvest-com-sample-api-openapi.yml
  format: yaml
  label: Maps Harvest Sample API
  slug: mapsharvest-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-sample-api-openapi.yml
- filename: mapsharvest-com-scheduled-scrapes-api-openapi.yml
  format: yaml
  label: Maps Harvest Scheduled Scrapes API
  slug: mapsharvest-com-scheduled-scrapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-scheduled-scrapes-api-openapi.yml
- filename: mapsharvest-com-scrape-api-openapi.yml
  format: yaml
  label: Maps Harvest Scrape API
  slug: mapsharvest-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-scrape-api-openapi.yml
- filename: mapsharvest-com-stripe-api-openapi.yml
  format: yaml
  label: Maps Harvest Stripe API
  slug: mapsharvest-com-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-stripe-api-openapi.yml
- filename: mapsharvest-com-trial-api-openapi.yml
  format: yaml
  label: Maps Harvest Trial API
  slug: mapsharvest-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-trial-api-openapi.yml
- filename: mapsharvest-com-trial-eligibility-api-openapi.yml
  format: yaml
  label: Maps Harvest Trial Eligibility API
  slug: mapsharvest-com-trial-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-trial-eligibility-api-openapi.yml
- filename: mapsharvest-com-top-up-api-openapi.yml
  format: yaml
  label: Maps Harvest Top Up API
  slug: mapsharvest-com-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsharvest-com/openapi/mapsharvest-com-top-up-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Maps Harvest Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /scrape/{job_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /jobs/{job_id}/send-webhook
operation_count: 37
overview: 'Maps Harvest exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 19 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Maps Harvest
provider_slug: mapsharvest-com
slug: mapsharvest-com-agentic-access
source_filename: mapsharvest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mapsharvest-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 15\n    acting: 22\n  by_consequence:\n    read: 15\n    write: 19\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /sample\n  method: get\n  operationId: get_sample_sample_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sample/index\n  method: get\n  operationId: sample_index_sample_index_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fields\n  method: get\n  operationId: list_fields_fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: list_api_keys_route_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: create_api_key_route_api_keys_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{key_id}\n  method: delete\n  operationId: delete_api_key_route_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/local-start\n  method: post\n  operationId: local_start_jobs_local_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /jobs/{job_id}/progress\n  method: patch\n  operationId: local_progress_jobs__job_id__progress_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/local-complete\n  method: post\n  operationId: local_complete_jobs__job_id__local_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/local-fail\n  method: post\n  operationId: local_fail_jobs__job_id__local_fail_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduled-scrapes\n  method: get\n  operationId: list_scheduled_scrapes_route_scheduled_scrapes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled-scrapes\n  method: post\n  operationId: create_scheduled_scrape_route_scheduled_scrapes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduled-scrapes/{schedule_id}\n  method: delete\n  operationId: delete_scheduled_scrape_route_scheduled_scrapes__schedule_id__delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduled-scrapes/{schedule_id}\n  method: patch\n  operationId: update_scheduled_scrape_route_scheduled_scrapes__schedule_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduled-scrapes/{schedule_id}/toggle\n  method: patch\n  operationId: toggle_scheduled_scrape_route_scheduled_scrapes__schedule_id__toggle_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/purge-deleted-accounts\n  method: post\n  operationId: purge_deleted_accounts_admin_purge_deleted_accounts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cities\n  method: get\n  operationId: list_cities_cities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regions\n  method: get\n  operationId: list_regions_regions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resume-check\n  method: get\n  operationId: resume_check_resume_check_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/resume\n  method: post\n  operationId: resume_job_jobs__job_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape\n  method: post\n  operationId: start_scrape_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape/{job_id}/stop\n  method: post\n  operationId: stop_scrape_scrape__job_id__stop_post\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /jobs/{job_id}\n  method: get\n  operationId: get_job_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: list_jobs_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout\n  method: post\n  operationId: stripe_checkout_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial/end-now\n  method: post\n  operationId: trial_end_now_trial_end_now_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial-eligibility\n  method: get\n  operationId: trial_eligibility_trial_eligibility_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topup\n  method: post\n  operationId: stripe_topup_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing-portal\n  method: post\n  operationId: stripe_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/enrich\n  method: post\n  operationId: enrich_campaign_campaigns__campaign_id__enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/to-crm\n  method: post\n  operationId: import_campaign_to_crm_campaigns__campaign_id__to_crm_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/send-webhook\n  method: post\n  operationId: send_webhook_manual_jobs__job_id__send_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/webhook\n  method: post\n  operationId: stripe_webhook_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/download-url\n  method: post\n  operationId: get_signed_download_url_jobs__job_id__download_url_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/download\n  method: get\n  operationId: download_results_jobs__job_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mapsharvest-com/agentic-access/mapsharvest-com-agentic-access.yml
summary_line: 37 operations · 22 acting · 1 human-in-the-loop
tags:
- Sales Tools
- Marketing Agencies
---
