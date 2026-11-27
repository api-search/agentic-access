---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 28
api_specs:
- filename: leadgen-adrianhomelab-com-account-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Account API
  slug: leadgen-adrianhomelab-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-account-api-openapi.yml
- filename: leadgen-adrianhomelab-com-alerts-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Alerts API
  slug: leadgen-adrianhomelab-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-alerts-api-openapi.yml
- filename: leadgen-adrianhomelab-com-billing-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Billing API
  slug: leadgen-adrianhomelab-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-billing-api-openapi.yml
- filename: leadgen-adrianhomelab-com-feedback-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Feedback API
  slug: leadgen-adrianhomelab-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-feedback-api-openapi.yml
- filename: leadgen-adrianhomelab-com-free-key-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Free key API
  slug: leadgen-adrianhomelab-com-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-free-key-api-openapi.yml
- filename: leadgen-adrianhomelab-com-lookups-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Lookups API
  slug: leadgen-adrianhomelab-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-lookups-api-openapi.yml
- filename: leadgen-adrianhomelab-com-watchlist-api-openapi.yml
  format: yaml
  label: Leadgen (Romanian company data) Watchlist API
  slug: leadgen-adrianhomelab-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadgen-adrianhomelab-com/openapi/leadgen-adrianhomelab-com-watchlist-api-openapi.yml
consequence_counts:
  read: 28
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Leadgen (Romanian company data) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Leadgen (Romanian company data) exposes 41 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leadgen (Romanian company data)
provider_slug: leadgen-adrianhomelab-com
slug: leadgen-adrianhomelab-com-agentic-access
source_filename: leadgen-adrianhomelab-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/leadgen-adrianhomelab-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 13\n    connected: 28\n  by_consequence:\n    write: 13\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /api/subscribe\n  method: post\n  operationId: subscribe_api_subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/intent\n  method: get\n  operationId: billing_intent_api_billing_intent_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/company/{cui}\n  method: get\n  operationId: billing_company_api_billing_company__cui__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/portal\n  method: post\n  operationId: billing_portal_api_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal-link\n  method: post\n  operationId: billing_portal_link_api_billing_portal_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/withdrawals/available\n  method: get\n  operationId: withdrawals_available_api_withdrawals_available_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fx/eur-ron\n  method: get\n  operationId: fx_eur_ron_api_fx_eur_ron_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/withdrawals/link\n  method: get\n  operationId: withdrawals_link_api_withdrawals_link_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/withdrawals\n  method: post\n  operationId: withdrawal_statement_api_withdrawals_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /counts/category\n  method: get\n  operationId: counts_by_county_counts_category_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_business\n  method: get\n  operationId: lookup_business_lookup_business_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_director\n  method:\
  \ get\n  operationId: lookup_director_lookup_director_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_by_category\n  method: get\n  operationId: lookup_by_category_lookup_by_category_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_companies\n  method: post\n  operationId: lookup_companies_post_lookup_companies_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_companies\n  method: get\n  operationId: lookup_companies_get_lookup_companies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match_companies\n  method: post\n  operationId:\
  \ match_companies_match_companies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /find_company_by_domain\n  method: get\n  operationId: find_company_by_domain_find_company_by_domain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract_contacts\n  method: get\n  operationId: extract_contacts_extract_contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrich_company\n  method: get\n  operationId: enrich_company_enrich_company_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup_domain\n  method: get\n  operationId: lookup_domain_lookup_domain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financials/{cui}\n  method: get\n  operationId: financials_financials__cui__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financials/{cui}/ratios\n  method: get\n  operationId: financial_ratios_financials__cui__ratios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company_history\n  method: get\n  operationId: company_history_route_company_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /check_vat\n  method: get\n  operationId: check_vat_route_check_vat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{cui}\n  method: get\n  operationId: contracts_contracts__cui__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cui}/changes\n  method: get\n  operationId: company_changes_company__cui__changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics\n  method: get\n  operationId: topics_list_topics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: usage_usage_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: register_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/email\n  method: post\n  operationId: alerts_email_alerts_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/email\n  method: get\n  operationId: alerts_email_status_alerts_email_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/email\n  method: delete\n  operationId: alerts_email_off_alerts_email_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches\n  method: get\n  operationId: watches_list_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watches\n  method: post\n  operationId: watches_add_watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /watches\n  method: delete\n  operationId: watches_remove_watches_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/feed\n  method: get\n  operationId: alerts_feed_alerts_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/feed/read\n  method: post\n  operationId: alerts_feed_read_alerts_feed_read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /watches/seen\n  method: post\n  operationId: watches_seen_watches_seen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /record/{cui}\n  method: get\n  operationId: company_record_record__cui__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: feedback_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/leadgen-adrianhomelab-com/agentic-access/leadgen-adrianhomelab-com-agentic-access.yml
summary_line: 41 operations · 13 acting
tags:
- Company
- Data
- Romania
- Business
- ONRC
---
