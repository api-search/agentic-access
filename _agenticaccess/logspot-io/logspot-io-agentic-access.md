---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 43
api_specs:
- filename: logspot-io-actions-api-openapi.yml
  format: yaml
  label: Leapio Actions API
  slug: logspot-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-actions-api-openapi.yml
- filename: logspot-io-analytics-api-openapi.yml
  format: yaml
  label: Leapio Analytics API
  slug: logspot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-analytics-api-openapi.yml
- filename: logspot-io-companies-api-openapi.yml
  format: yaml
  label: Leapio Companies API
  slug: logspot-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-companies-api-openapi.yml
- filename: logspot-io-consent-api-openapi.yml
  format: yaml
  label: Leapio Consent API
  slug: logspot-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-consent-api-openapi.yml
- filename: logspot-io-events-api-openapi.yml
  format: yaml
  label: Leapio Events API
  slug: logspot-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-events-api-openapi.yml
- filename: logspot-io-groups-api-openapi.yml
  format: yaml
  label: Leapio Groups API
  slug: logspot-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-groups-api-openapi.yml
- filename: logspot-io-identities-api-openapi.yml
  format: yaml
  label: Leapio Identities API
  slug: logspot-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identities-api-openapi.yml
- filename: logspot-io-identity-api-openapi.yml
  format: yaml
  label: Leapio Identity API
  slug: logspot-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identity-api-openapi.yml
- filename: logspot-io-organization-api-openapi.yml
  format: yaml
  label: Leapio Organization API
  slug: logspot-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-organization-api-openapi.yml
- filename: logspot-io-privacy-requests-api-openapi.yml
  format: yaml
  label: Leapio Privacy Requests API
  slug: logspot-io-privacy-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-privacy-requests-api-openapi.yml
- filename: logspot-io-revenue-api-openapi.yml
  format: yaml
  label: Leapio Revenue API
  slug: logspot-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-revenue-api-openapi.yml
consequence_counts:
  read: 43
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Leapio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 61
overview: 'Leapio exposes 61 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leapio
provider_slug: logspot-io
slug: logspot-io-agentic-access
source_filename: logspot-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/logspot-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting: 18\n    connected: 43\n  by_consequence:\n    write: 18\n    read: 43\n  human_in_the_loop_required: 0\noperations:\n- path: /track\n  method: post\n  operationId: trackEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /i\n  method: post\n  operationId: trackEventAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /identify\n  method: post\n  operationId: identifyUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group\n  method: post\n  operationId: associateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /consent\n  method: post\n  operationId: recordConsent\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/search-events\n  method: post\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/count-events\n  method: post\n  operationId: countEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/count-events-per-day\n  method: post\n  operationId: countEventsPerDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/count-events-running-total-per-day\n  method: post\n  operationId: countEventsRunningTotalPerDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/count-unique-users\n  method: post\n  operationId: countUniqueUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/count-unique-users-per-day\n  method: post\n  operationId: countUniqueUsersPerDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/analytics/aggregate\n\
  \  method: post\n  operationId: aggregateByProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - analytics:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /privacy-requests\n  method: post\n  operationId: createPrivacyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - privacy_requests:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /privacy-requests\n  method: get\n  operationId: listPrivacyRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - privacy_requests:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /privacy-requests/{id}\n  method: get\n  operationId: getPrivacyRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - privacy_requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy-requests/{id}/download\n  method: get\n  operationId: downloadPrivacyRequestExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - privacy_requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/top\n  method: get\n  operationId: top_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/metrics\n  method: get\n  operationId: get_company_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/revenue-timeseries\n  method: get\n  operationId: company_revenue_timeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/top-users\n  method: get\n  operationId: company_top_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/lookup\n  method: get\n  operationId: lookup_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-profiles\n  method: post\n  operationId: create_target_account\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - companies:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-profiles/default\n  method: get\n  operationId: get_company_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-profiles/build\n  method: post\n  operationId: build_company_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - companies:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-profiles/builds/{run_id}\n\
  \  method: get\n  operationId: get_company_profile_build\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-profiles/{id}\n  method: post\n  operationId: update_company_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - companies:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/scores\n  method: get\n  operationId: list_account_scores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/buying-group\n  method: get\n  operationId: get_buying_group\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gtm-context\n  method: get\n  operationId: get_gtm_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/context\n  method: get\n  operationId: get_account_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{company_id}/suggested-contacts\n  method: get\n  operationId: list_suggested_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggested-contacts/{contact_id}/reveal\n\
  \  method: post\n  operationId: reveal_suggested_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - companies:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suggested-contacts/{contact_id}/approve\n  method: post\n  operationId: approve_suggested_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - companies:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups/top\n  method: get\n  operationId: top_groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /groups/metrics\n  method: get\n  operationId: get_group_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/top-users\n  method: get\n  operationId: group_top_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/metrics\n  method: get\n  operationId: revenue_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/timeseries\n  method: get\n  operationId: revenue_timeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/by-attribution\n  method: get\n  operationId: revenue_by_attribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/by-property\n  method: get\n  operationId: revenue_by_property\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/top-accounts\n  method: get\n  operationId: top_accounts_by_revenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/revenue/ltv-cohorts\n\
  \  method: get\n  operationId: ltv_cohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/profile\n  method: get\n  operationId: get_user_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/sessions\n  method: get\n  operationId: list_user_sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/activity-timeseries\n  method: get\n  operationId: user_activity_timeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /identities/device-geo\n  method: get\n  operationId: user_device_geo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/referrers\n  method: get\n  operationId: user_referrers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/top-pages\n  method: get\n  operationId: user_top_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - identities:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: list_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: list_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - organization:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/catalog\n  method: get\n  operationId: list_action_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - actions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions\n  method: get\n  operationId: list_actions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - actions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions\n  method: post\n  operationId: create_action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/{id}\n  method: get\n  operationId: get_action\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - actions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/{id}/run\n  method: post\n  operationId: run_action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /action-runs/{id}\n  method: get\n  operationId: get_action_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - actions:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /actions/prospect-research\n  method: post\n  operationId: research_prospect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/lead-qualify\n  method: post\n  operationId: qualify_lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/outreach-draft\n  method: post\n  operationId: draft_outreach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: list_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - actions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/complete\n  method: post\n  operationId: complete_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - actions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/logspot-io/agentic-access/logspot-io-agentic-access.yml
summary_line: 61 operations · 18 acting
tags:
- Company
- Analytics
- Product Analytics
- Go-To-Market
- Identity Resolution
- Revenue Attribution
- MCP
- Consent
---
