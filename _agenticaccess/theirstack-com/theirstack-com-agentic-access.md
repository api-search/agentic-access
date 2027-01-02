---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 38
api_specs:
- filename: theirstack-com-api-keys-api-openapi.yml
  format: yaml
  label: TheirStack API Keys API
  slug: theirstack-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-api-keys-api-openapi.yml
- filename: theirstack-com-app-urls-api-openapi.yml
  format: yaml
  label: TheirStack App URLs API
  slug: theirstack-com-app-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-app-urls-api-openapi.yml
- filename: theirstack-com-billing-api-openapi.yml
  format: yaml
  label: TheirStack Billing API
  slug: theirstack-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-billing-api-openapi.yml
- filename: theirstack-com-catalog-api-openapi.yml
  format: yaml
  label: TheirStack Catalog API
  slug: theirstack-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-catalog-api-openapi.yml
- filename: theirstack-com-companies-api-openapi.yml
  format: yaml
  label: TheirStack Companies API
  slug: theirstack-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-companies-api-openapi.yml
- filename: theirstack-com-company-lists-api-openapi.yml
  format: yaml
  label: TheirStack Company Lists API
  slug: theirstack-com-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-company-lists-api-openapi.yml
- filename: theirstack-com-credit-consumption-api-openapi.yml
  format: yaml
  label: TheirStack Credit Consumption API
  slug: theirstack-com-credit-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-credit-consumption-api-openapi.yml
- filename: theirstack-com-datasets-api-openapi.yml
  format: yaml
  label: TheirStack Datasets API
  slug: theirstack-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-datasets-api-openapi.yml
- filename: theirstack-com-email-preferences-api-openapi.yml
  format: yaml
  label: TheirStack Email Preferences API
  slug: theirstack-com-email-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-email-preferences-api-openapi.yml
- filename: theirstack-com-jobs-api-openapi.yml
  format: yaml
  label: TheirStack Jobs API
  slug: theirstack-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-jobs-api-openapi.yml
- filename: theirstack-com-requests-api-openapi.yml
  format: yaml
  label: TheirStack Requests API
  slug: theirstack-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-requests-api-openapi.yml
- filename: theirstack-com-saved-searches-api-openapi.yml
  format: yaml
  label: TheirStack Saved Searches API
  slug: theirstack-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-saved-searches-api-openapi.yml
- filename: theirstack-com-webhooks-api-openapi.yml
  format: yaml
  label: TheirStack Webhooks API
  slug: theirstack-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-webhooks-api-openapi.yml
consequence_counts:
  read: 38
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TheirStack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 60
overview: 'TheirStack exposes 60 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TheirStack
provider_slug: theirstack-com
slug: theirstack-com-agentic-access
source_filename: theirstack-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/theirstack-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 38\n    acting: 22\n  by_consequence:\n    read: 38\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/email-preferences\n  method: get\n  operationId: get_email_preferences_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/email-preferences\n  method: put\n  operationId: put_email_preferences_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/email-preferences/unsubscribe/{preference_key}\n  method: get\n  operationId: unsubscribe_email_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/email-preferences/unsubscribe/{preference_key}\n  method: post\n  operationId: unsubscribe_email_one_click_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/requests/\n  method: get\n  operationId: get_requests_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v0/teams/credits_consumption\n  method: get\n  operationId: get_teams_credits_consumption_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/teams/credits_consumption/facets\n  method: get\n  operationId: get_credit_consumption_facets_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/requests/analytics\n  method: get\n  operationId: get_request_analytics_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/requests/facets\n  method: get\n  operationId: get_request_facets_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/requests/facets/metrics\n\
  \  method: get\n  operationId: get_request_facet_metrics_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/company_lists\n  method: get\n  operationId: get_company_lists_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/company_lists\n  method: post\n  operationId: post_company_lists_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}\n  method: get\n  operationId: get_company_lists_by_id_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v0/company_lists/{list_id}\n  method: patch\n  operationId: patch_company_lists_by_id_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}\n  method: delete\n  operationId: delete_company_lists_by_id_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}/companies\n  method: get\n  operationId: get_company_lists_companies_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v0/company_lists/{list_id}/add_companies\n  method: post\n  operationId: post_company_lists_add_companies_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}/duplicate\n  method: post\n  operationId: post_company_lists_duplicate_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}/remove_companies\n  method: post\n  operationId: post_company_lists_remove_companies_v0\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/add_companies\n  method: post\n  operationId: post_company_lists_add_companies_multiple_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/company_lists/{list_id}/companies/export\n  method: get\n  operationId: get_company_lists_companies_export_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company_lists/{list_id}/add_companies\n  method: post\n  operationId: post_company_lists_add_companies_v1\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/saved_searches\n  method: post\n  operationId: post_saved_searches_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/saved_searches\n  method: get\n  operationId: get_saved_searches_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/saved_searches/{search_id}\n  method: get\n  operationId: get_saved_searches_by_id_v0\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/saved_searches/{search_id}\n  method: patch\n  operationId: patch_saved_searches_by_id_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/saved_searches/{search_id}/archive\n  method: patch\n  operationId: patch_saved_searches_archive_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/saved_searches/alerts/unsubscribe\n  method: get\n  operationId: unsubscribe_saved_search_alert_v0\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/saved_searches/alerts/unsubscribe\n  method: post\n  operationId: unsubscribe_saved_search_alert_one_click_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/app-urls\n  method: post\n  operationId: generate_app_url_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/requests/count\n  method: get\n  operationId: get_requests_count_v0\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets\n  method: get\n  operationId: get_datasets_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/credentials\n  method: post\n  operationId: post_datasets_credentials_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/api-keys/usage\n  method: get\n  operationId: get_api_keys_usage_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/api-keys/usage/member/{user_id}\n  method: get\n  operationId: get_member_api_keys_usage_v0\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/catalog/keywords\n  method: get\n  operationId: get_catalog_keywords_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/catalog/jobs_companies_per_job_country_code\n  method: get\n  operationId: get_catalog_jobs_companies_per_job_country_code_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/catalog/companies_per_company_country_code\n  method: get\n  operationId: get_catalog_companies_per_company_country_code_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/catalog/locations\n  method: get\n  operationId:\
  \ get_catalog_locations_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/catalog/industries\n  method: get\n  operationId: get_catalog_industries_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/event-types\n  method: get\n  operationId: get_webhooks_event_types_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks\n  method: get\n  operationId: get_webhooks_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks\n  method: post\n  operationId: post_webhooks_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/volume-estimate\n  method: get\n  operationId: get_webhooks_volume_estimate_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/test\n  method: post\n  operationId: post_webhooks_test_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/{webhook_id}\n  method: get\n  operationId: get_webhooks_by_id_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/{webhook_id}\n  method: patch\n  operationId: patch_webhooks_by_id_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/{webhook_id}/status\n  method: patch\n  operationId: patch_webhooks_status_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/{webhook_id}/archive\n  method: patch\n  operationId: patch_webhooks_archive_v0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks/{webhook_id}/events\n  method: get\n  operationId: get_webhooks_events_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/{webhook_id}/events/count\n  method: get\n  operationId: get_webhooks_events_count_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/events/count\n  method: get\n  operationId: get_webhooks_events_count_aggregated_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/events/retry\n  method: post\n  operationId: post_webhooks_events_retry_v0\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog/keywords/categories\n  method: get\n  operationId: list_keyword_categories_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/keywords/subcategories\n  method: get\n  operationId: list_keyword_subcategories_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/search\n  method: post\n  operationId: search_jobs_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/companies/search\n  method: post\n  operationId: search_companies_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/technologies\n  method: post\n  operationId: technographics_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/buying_intents\n  method: post\n  operationId: buying_intents_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/billing/credit-balance\n  method: get\n  operationId: get_billing_credit_balance_v0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/theirstack-com/agentic-access/theirstack-com-agentic-access.yml
summary_line: 60 operations · 22 acting
tags:
- Technology
- Data
- Hiring
- Software-as-a-Service
---
