---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 28
api_specs:
- filename: pipecorn-com-accounts-api-openapi.yml
  format: yaml
  label: Pipecorn Accounts API
  slug: pipecorn-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-accounts-api-openapi.yml
- filename: pipecorn-com-enrichments-api-openapi.yml
  format: yaml
  label: Pipecorn Enrichments API
  slug: pipecorn-com-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-enrichments-api-openapi.yml
- filename: pipecorn-com-leads-api-openapi.yml
  format: yaml
  label: Pipecorn Leads API
  slug: pipecorn-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-leads-api-openapi.yml
- filename: pipecorn-com-lists-api-openapi.yml
  format: yaml
  label: Pipecorn Lists API
  slug: pipecorn-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-lists-api-openapi.yml
- filename: pipecorn-com-miscellaneous-api-openapi.yml
  format: yaml
  label: Pipecorn Miscellaneous API
  slug: pipecorn-com-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-miscellaneous-api-openapi.yml
- filename: pipecorn-com-personas-api-openapi.yml
  format: yaml
  label: Pipecorn Personas API
  slug: pipecorn-com-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-personas-api-openapi.yml
- filename: pipecorn-com-searches-api-openapi.yml
  format: yaml
  label: Pipecorn Searches API
  slug: pipecorn-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-searches-api-openapi.yml
- filename: pipecorn-com-signals-api-openapi.yml
  format: yaml
  label: Pipecorn Signals API
  slug: pipecorn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-signals-api-openapi.yml
- filename: pipecorn-com-whats-app-api-openapi.yml
  format: yaml
  label: Pipecorn Whats App API
  slug: pipecorn-com-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-whats-app-api-openapi.yml
consequence_counts:
  read: 28
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pipecorn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'Pipecorn exposes 50 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pipecorn
provider_slug: pipecorn-com
slug: pipecorn-com-agentic-access
source_filename: pipecorn-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pipecorn-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    acting: 22\n    connected: 28\n  by_consequence:\n    write: 22\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /leads/single_enrich\n  method: post\n  operationId: enrich_person\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/reverse_lookup\n  method: post\n  operationId: reverse_email_lookup\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/reverse_phone_lookup\n  method: post\n  operationId: reverse_phone_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads\n  method: post\n  operationId: create_lead_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads/advanced_search\n\
  \  method: post\n  operationId: search_leads_by_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads/advanced_search/preview\n  method: post\n  operationId: preview_lead_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads/search\n  method: post\n  operationId: search_leads_in_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/\n  method: post\n  operationId: extract_account_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /accounts/single_enrich\n  method: post\n  operationId: enrich_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/count_profiles\n  method: post\n  operationId: count_account_profiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/search\n  method: post\n  operationId: search_accounts_by_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/search/preview\n  method: post\n  operationId: preview_account_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/headcount\n  method: post\n  operationId: get_department_headcount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/company_hiring\n  method: post\n  operationId: get_company_job_postings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/company_stack\n  method: post\n  operationId: get_company_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/technologies\n  method: get\n  operationId: lookup_technology_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /contacts/{id}\n  method: get\n  operationId: get_contact_enrichment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/single_enrich\n  method: post\n  operationId: enrich_contact_async\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/bulk_enrich\n  method: post\n  operationId: bulk_enrich_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/leads/posts\n  method: post\n  operationId:\
  \ extract_posts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/leads/comments\n  method: post\n  operationId: extract_comments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/leads/reactions\n  method: post\n  operationId: extract_reactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /intents/leads/posts_engagers\n  method: post\n  operationId: extract_post_engagers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/accounts/hiring\n  method: post\n  operationId: create_hiring_intent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/accounts/growth\n  method: post\n  operationId: create_growth_intent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/accounts/lookalikes\n  method: post\n  operationId: find_lookalike_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/leads/find_new_hires\n  method: post\n  operationId: find_new_hires\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/leads/track_job_changes\n  method: post\n  operationId: track_job_changes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intents/leads/connections\n  method:\
  \ post\n  operationId: find_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/accounts/stack/preview\n  method: post\n  operationId: preview_accounts_by_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/accounts/stack\n  method: post\n  operationId: search_accounts_by_stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/leads/warm_intros\n  method: post\n  operationId: find_lead_warm_intros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intents/accounts/warm_intros\n  method: post\n  operationId: find_account_warm_intros\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: get\n  operationId: list_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: post\n  operationId: create_list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{id}\n  method: get\n  operationId: get_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{id}\n  method: put\n  operationId: update_list\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personas\n  method: get\n  operationId: list_personas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personas\n  method: post\n  operationId: create_persona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personas/{uuid}\n  method: get\n  operationId: get_persona\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /personas/{uuid}\n  method: put\n  operationId: update_persona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personas/{uuid}\n  method: delete\n  operationId: delete_persona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /searches\n  method: get\n  operationId: list_searches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searches/{id}\n  method: get\n  operationId: get_search\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searches/{id}\n  method: delete\n  operationId: delete_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /locations\n  method: post\n  operationId: search_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: get_credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits_consumption\n  method: get\n  operationId: get_credits_consumption\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whatsapp_validations\n  method: post\n  operationId: check_whatsapp_reachability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pipecorn-com/agentic-access/pipecorn-com-agentic-access.yml
summary_line: 50 operations · 22 acting
tags:
- Company
- B2B
- Lead Enrichment
- Sales Automation
- Data API
---
