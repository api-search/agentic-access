---
acting_count: 76
action_class_counts:
  acting: 76
  connected: 82
api_specs:
- filename: autoagencia-io-ad-reports-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad reports API
  slug: autoagencia-io-ad-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-reports-api-openapi.yml
- filename: autoagencia-io-ad-settings-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad settings API
  slug: autoagencia-io-ad-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-settings-api-openapi.yml
- filename: autoagencia-io-ai-assistants-api-openapi.yml
  format: yaml
  label: AutoAgencia AI assistants API
  slug: autoagencia-io-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ai-assistants-api-openapi.yml
- filename: autoagencia-io-billing-api-openapi.yml
  format: yaml
  label: AutoAgencia Billing API
  slug: autoagencia-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-billing-api-openapi.yml
- filename: autoagencia-io-content-api-openapi.yml
  format: yaml
  label: AutoAgencia Content API
  slug: autoagencia-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-content-api-openapi.yml
- filename: autoagencia-io-conversations-api-openapi.yml
  format: yaml
  label: AutoAgencia Conversations API
  slug: autoagencia-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-conversations-api-openapi.yml
- filename: autoagencia-io-crm-api-openapi.yml
  format: yaml
  label: AutoAgencia CRM API
  slug: autoagencia-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-crm-api-openapi.yml
- filename: autoagencia-io-email-verification-api-openapi.yml
  format: yaml
  label: AutoAgencia Email verification API
  slug: autoagencia-io-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-email-verification-api-openapi.yml
- filename: autoagencia-io-growth-audience-api-openapi.yml
  format: yaml
  label: AutoAgencia Growth & audience API
  slug: autoagencia-io-growth-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-growth-audience-api-openapi.yml
- filename: autoagencia-io-inbox-api-openapi.yml
  format: yaml
  label: AutoAgencia Inbox API
  slug: autoagencia-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-inbox-api-openapi.yml
- filename: autoagencia-io-invoices-api-openapi.yml
  format: yaml
  label: AutoAgencia Invoices API
  slug: autoagencia-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-invoices-api-openapi.yml
- filename: autoagencia-io-meta-events-api-openapi.yml
  format: yaml
  label: AutoAgencia Meta events API
  slug: autoagencia-io-meta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-meta-events-api-openapi.yml
- filename: autoagencia-io-sales-api-openapi.yml
  format: yaml
  label: AutoAgencia Sales API
  slug: autoagencia-io-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-sales-api-openapi.yml
- filename: autoagencia-io-support-api-openapi.yml
  format: yaml
  label: AutoAgencia Support API
  slug: autoagencia-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-support-api-openapi.yml
- filename: autoagencia-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: AutoAgencia Webhook subscriptions API
  slug: autoagencia-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-webhook-subscriptions-api-openapi.yml
- filename: autoagencia-io-workspace-api-openapi.yml
  format: yaml
  label: AutoAgencia Workspace API
  slug: autoagencia-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-workspace-api-openapi.yml
consequence_counts:
  physical: 7
  read: 82
  write: 69
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AutoAgencia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /delivery-execute
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice-cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice-subscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice-unsubscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /meta-events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /service-status
operation_count: 158
overview: 'AutoAgencia exposes 158 API operations that an AI agent could call, of which 76 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 82 read, 69 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AutoAgencia
provider_slug: autoagencia-io
slug: autoagencia-io-agentic-access
source_filename: autoagencia-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/autoagencia-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 158\n  by_action_class:\n    acting: 76\n    connected: 82\n  by_consequence:\n    write: 69\n    read: 82\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /workspace-create\n  method: post\n  operationId: create_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspace-delete\n  method: post\n  operationId:\
  \ delete_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: get_workspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: get_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /current-time\n  method: get\n  operationId: get_current_time\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method:\
  \ get\n  operationId: list_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crm-opportunities\n  method: get\n  operationId: list_crm_opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crm-opportunity\n  method: get\n  operationId: get_crm_opportunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crm-tasks\n  method: get\n  operationId: list_crm_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crm-opportunity-stage\n  method: post\n  operationId: move_crm_opportunity_stage\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - crm:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crm-activity\n  method: post\n  operationId: log_crm_activity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - crm:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commercial-funnel\n  method: get\n  operationId: get_commercial_funnel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: list_crm_events\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: upsert_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - crm:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /find-contact\n  method: get\n  operationId: find_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads\n  method: post\n  operationId: create_lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - crm:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipelines\n  method: get\n  operationId: list_pipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - crm:read\n    - crm:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service-status\n  method: post\n  operationId: report_service_status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - crm:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-email\n  method: post\n  operationId: verify_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - email:verify\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meta-events\n  method: post\n  operationId: send_meta_crm_event\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - meta:events\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices\n  method: post\n  operationId: issue_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - fiscal:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice\n  method: get\n  operationId: get_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fiscal:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice-list\n  method: get\n  operationId: list_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fiscal:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice-cancel\n  method: post\n  operationId: cancel_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - fiscal:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /invoice-file\n  method: get\n  operationId: download_invoice_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fiscal:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice-events\n  method: get\n  operationId: list_invoice_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fiscal:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox\n  method: get\n  operationId: get_what_needs_you\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio\n  method: get\n  operationId: get_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ad-contacts\n  method: get\n  operationId: list_ad_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monthly-report\n  method: get\n  operationId: get_monthly_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation\n  method: get\n  operationId: get_ads_reconciliation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unattributed-contacts\n  method: get\n  operationId: list_unattributed_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /revenue-by-campaign\n  method: get\n  operationId: get_revenue_by_campaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversion-delivery\n  method: get\n  operationId: get_conversion_delivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ad-balance\n  method: get\n  operationId: get_ad_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads-detail\n  method: get\n  operationId: get_ads_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /analytics\n  method: get\n  operationId: get_analytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-console\n  method: get\n  operationId: get_search_console\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gbp-performance\n  method: get\n  operationId: get_gbp_performance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /click-protection\n  method: get\n  operationId: get_click_protection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /search-terms\n  method: get\n  operationId: list_search_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keywords\n  method: get\n  operationId: list_keywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /negative-keywords\n  method: get\n  operationId: list_negative_keywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads-list\n  method: get\n  operationId: list_ads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ad-extensions\n  method:\
  \ get\n  operationId: list_ad_extensions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /niche-benchmarks\n  method: get\n  operationId: get_niche_benchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utm-defaults\n  method: get\n  operationId: get_account_utm_defaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign-utms\n  method: get\n  operationId: get_campaign_utms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns-by-utm\n  method:\
  \ get\n  operationId: search_campaigns_by_utm_value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads-summary\n  method: get\n  operationId: get_ads_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service-advertising\n  method: get\n  operationId: get_service_advertising\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service-advertising-set\n  method: post\n  operationId: set_service_advertising\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /negative-lists\n  method: get\n  operationId: get_negative_keyword_lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /budget\n  method: get\n  operationId: get_budget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /budget-set\n  method: post\n  operationId: set_budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /budget-envelope\n\
  \  method: get\n  operationId: get_budget_envelope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads-profile\n  method: get\n  operationId: get_ad_schedule_and_cities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads-profile-set\n  method: post\n  operationId: set_ad_schedule_and_cities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: get\n  operationId: list_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign-status\n  method: post\n  operationId: set_campaign_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /launch-readiness\n  method: get\n  operationId: check_launch_readiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign-draft-create\n  method: post\n  operationId: create_campaign_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign-draft-read\n  method: get\n  operationId: get_campaign_draft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign-launch\n  method: post\n  operationId: launch_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /approval-decide\n  method: post\n  operationId: decide_approval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /page-test-create\n  method: post\n  operationId: create_page_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /page-test-report\n  method: get\n  operationId: get_page_test_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page-test-end\n  method: post\n  operationId: end_page_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiment-matrix-create\n  method: post\n  operationId: create_experiment_matrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiment-matrix-report\n  method: get\n  operationId: get_experiment_matrix_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiment-matrix-calculator\n  method: get\n  operationId: get_experiment_sample_size\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - ads:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiment-matrix-end\n  method: post\n  operationId: end_experiment_matrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiment-cell-status\n  method: post\n  operationId: set_experiment_cell_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utm-defaults-set\n  method: post\n  operationId: set_account_utm_defaults\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sale-register\n  method: post\n  operationId: register_sale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sale-reverse\n  method: post\n  operationId: reverse_sale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ads:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /hub-conversations\n  method: get\n  operationId: list_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - hub:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hub-conversation\n  method: get\n  operationId: get_conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - hub:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hub-take-over\n  method: post\n  operationId: take_over_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hub:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hub-release\n  method: post\n  operationId: hand_back_to_rebeca\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hub:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hub-reply\n  method: post\n  operationId: reply_to_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hub:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assistant-knowledge\n  method: get\n  operationId: get_assistant_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - assistants:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistant-conversations\n  method: get\n  operationId: list_assistant_conversations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - assistants:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistant-train\n  method: post\n  operationId: teach_assistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - assistants:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assistant-enabled\n  method: post\n  operationId: set_agent_enabled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - assistants:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: get\n  operationId:\
  \ list_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: get\n  operationId: list_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /article-publish\n  method: post\n  operationId: publish_article\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews\n  method: get\n  operationId: list_google_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /review-reply\n  method: post\n  operationId: reply_to_google_review\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-campaigns\n  method: get\n  operationId: list_email_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing-analysis\n  method: get\n  operationId: get_marketing_analysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gbp-checklist\n  method:\
  \ get\n  operationId: get_gbp_checklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social-insights\n  method: get\n  operationId: get_social_insights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topic-overlap\n  method: get\n  operationId: check_topic_overlap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexing-status\n  method: get\n  operationId: get_indexing_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consistency-report\n\
  \  method: get\n  operationId: get_consistency_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries\n  method: get\n  operationId: list_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    - hub:read\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-profile\n  method: get\n  operationId: get_company_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketing-assets\n  method: get\n  operationId: list_marketing_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /asset-usage\n  method: post\n  operationId: set_asset_usage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-characters\n  method: get\n  operationId: list_brand_characters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-character-choice\n  method: post\n  operationId: choose_brand_character\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /layered-creatives\n  method: get\n  operationId: list_layered_creatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /layered-creative-create\n  method: post\n  operationId: create_layered_creative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /layered-creative-change\n  method: post\n  operationId: ask_creative_change\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /layered-creative-text\n  method: post\n  operationId: edit_creative_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /layered-creative-approve\n  method: post\n  operationId: approve_creative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /site-pages\n  method: get\n  operationId: list_site_pages\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offer-url\n  method: get\n  operationId: find_offer_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy-url\n  method: get\n  operationId: find_privacy_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case-entry\n  method: post\n  operationId: record_case_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n\n\n# --- truncated at 32 KB (47 KB total) ---\n# Full source: https://artifacts.apis.io/autoagencia-io/agentic-access/autoagencia-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/autoagencia-io/agentic-access/autoagencia-io-agentic-access.yml
summary_line: 158 operations · 76 acting
tags:
- Company
- Marketing Automation
- AI Agents
- CRM
- Advertising
- WhatsApp
- Invoicing
- Brazil
- MCP
- Software-as-a-Service
---
