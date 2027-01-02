---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 29
api_specs:
- filename: reqbeat-com-account-api-openapi.yml
  format: yaml
  label: Reqbeat Account API
  slug: reqbeat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-account-api-openapi.yml
- filename: reqbeat-com-attribution-api-openapi.yml
  format: yaml
  label: Reqbeat Attribution API
  slug: reqbeat-com-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-attribution-api-openapi.yml
- filename: reqbeat-com-clay-api-openapi.yml
  format: yaml
  label: Reqbeat Clay API
  slug: reqbeat-com-clay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-clay-api-openapi.yml
- filename: reqbeat-com-companies-api-openapi.yml
  format: yaml
  label: Reqbeat Companies API
  slug: reqbeat-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-companies-api-openapi.yml
- filename: reqbeat-com-company-events-api-openapi.yml
  format: yaml
  label: Reqbeat Company Events API
  slug: reqbeat-com-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-company-events-api-openapi.yml
- filename: reqbeat-com-events-api-openapi.yml
  format: yaml
  label: Reqbeat Events API
  slug: reqbeat-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-events-api-openapi.yml
- filename: reqbeat-com-jobs-api-openapi.yml
  format: yaml
  label: Reqbeat Jobs API
  slug: reqbeat-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-jobs-api-openapi.yml
- filename: reqbeat-com-keys-api-openapi.yml
  format: yaml
  label: Reqbeat Keys API
  slug: reqbeat-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-keys-api-openapi.yml
- filename: reqbeat-com-markets-api-openapi.yml
  format: yaml
  label: Reqbeat Markets API
  slug: reqbeat-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-markets-api-openapi.yml
- filename: reqbeat-com-migration-import-api-openapi.yml
  format: yaml
  label: Reqbeat Migration Import API
  slug: reqbeat-com-migration-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-migration-import-api-openapi.yml
- filename: reqbeat-com-onboarding-api-openapi.yml
  format: yaml
  label: Reqbeat Onboarding API
  slug: reqbeat-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-onboarding-api-openapi.yml
- filename: reqbeat-com-quickstart-api-openapi.yml
  format: yaml
  label: Reqbeat Quickstart API
  slug: reqbeat-com-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-quickstart-api-openapi.yml
- filename: reqbeat-com-reqs-api-openapi.yml
  format: yaml
  label: Reqbeat Reqs API
  slug: reqbeat-com-reqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-reqs-api-openapi.yml
- filename: reqbeat-com-usage-api-openapi.yml
  format: yaml
  label: Reqbeat Usage API
  slug: reqbeat-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-usage-api-openapi.yml
- filename: reqbeat-com-watches-api-openapi.yml
  format: yaml
  label: Reqbeat Watches API
  slug: reqbeat-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-watches-api-openapi.yml
- filename: reqbeat-com-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Reqbeat Webhook Deliveries API
  slug: reqbeat-com-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-webhook-deliveries-api-openapi.yml
- filename: reqbeat-com-webhooks-api-openapi.yml
  format: yaml
  label: Reqbeat Webhooks API
  slug: reqbeat-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-webhooks-api-openapi.yml
- filename: reqbeat-com-whoami-api-openapi.yml
  format: yaml
  label: Reqbeat Whoami API
  slug: reqbeat-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqbeat-com/openapi/reqbeat-com-whoami-api-openapi.yml
consequence_counts:
  read: 29
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Reqbeat Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
operation_count: 41
overview: 'Reqbeat exposes 41 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reqbeat
provider_slug: reqbeat-com
slug: reqbeat-com-agentic-access
source_filename: reqbeat-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reqbeat-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 29\n    acting: 12\n  by_consequence:\n    read: 29\n    write: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/whoami\n  method: get\n  operationId: whoami_v1_whoami_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quickstart\n  method: post\n  operationId: quickstart_v1_quickstart_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/onboarding\n  method: get\n  operationId: onboarding_v1_onboarding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: list_keys_route_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: delete_key_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/{key_id}/rotate\n  method: post\n  operationId: rotate_key_route_v1_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/dashboard\n  method: get\n  operationId: usage_dashboard_v1_usage_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/pause\n  method: post\n  operationId: pause_account_route_v1_account_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/resume\n  method: post\n  operationId: resume_account_route_v1_account_resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/is-hiring\n  method: get\n  operationId: get_company_is_hiring_v1_companies__company_id__is_hiring_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/open-reqs\n  method: get\n  operationId: get_company_open_reqs_v1_companies__company_id__open_reqs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/enrichment\n  method: get\n  operationId: get_company_enrichment_v1_companies__company_id__enrichment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/hiring-pulse\n  method: get\n  operationId: get_company_hiring_pulse_v1_companies__company_id__hiring_pulse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reqs/search\n\
  \  method: get\n  operationId: get_reqs_search_v1_reqs_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reqs/qualified\n  method: post\n  operationId: post_reqs_qualified_v1_reqs_qualified_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/search\n  method: get\n  operationId: get_jobs_search_v1_jobs_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/role\n  method: get\n  operationId: get_jobs_role_v1_jobs_role_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/first-hire\n  method: get\n  operationId:\
  \ get_company_first_hire_v1_companies__company_id__first_hire_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/repost-pain\n  method: get\n  operationId: get_company_repost_pain_v1_companies__company_id__repost_pain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/ats-migrations\n  method: get\n  operationId: get_company_ats_migrations_v1_companies__company_id__ats_migrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/role-demand\n  method: get\n  operationId: get_market_role_demand_v1_markets_role_demand_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/skill-demand\n  method: get\n  operationId: get_market_skill_demand_v1_markets_skill_demand_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/skill-demand/top\n  method: get\n  operationId: get_market_skill_demand_top_v1_markets_skill_demand_top_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/pre-action-brief\n  method: get\n  operationId: get_company_pre_action_brief_v1_companies__company_id__pre_action_brief_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: get_events_v1_events_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-events\n  method: get\n  operationId: get_company_events_route_v1_company_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches\n  method: post\n  operationId: create_watch_route_v1_watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches\n  method: get\n  operationId: list_watches_route_v1_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches/{watch_id}\n  method: delete\n  operationId: delete_watch_v1_watches__watch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-deliveries\n  method: get\n  operationId: list_webhook_deliveries_route_v1_webhook_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-deliveries/{delivery_id}\n\
  \  method: get\n  operationId: get_webhook_delivery_route_v1_webhook_deliveries__delivery_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-deliveries/{delivery_id}/replay\n  method: post\n  operationId: replay_delivery_route_v1_webhook_deliveries__delivery_id__replay_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/outcomes\n  method: post\n  operationId: create_outcome_v1_companies__company_id__outcomes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attribution\n  method: get\n  operationId: get_attribution_v1_attribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/intent\n  method: get\n  operationId: get_calibrated_intent_v1_companies__company_id__intent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/resolve\n  method: get\n  operationId: resolve_company_route_v1_companies_resolve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clay/enrich\n  method: post\n  operationId: clay_enrich_route_v1_clay_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/migration-import\n  method: post\n  operationId: migration_import_route_v1_migration_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/reqbeat-com/agentic-access/reqbeat-com-agentic-access.yml
summary_line: 41 operations · 12 acting · 1 human-in-the-loop
tags:
- Hiring
- Webhook
- Go-To-Market
- Monitoring
---
