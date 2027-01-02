---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 36
api_specs:
- filename: balticfirms-eu-auth-api-openapi.yml
  format: yaml
  label: Baltic Firms Auth API
  slug: balticfirms-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-auth-api-openapi.yml
- filename: balticfirms-eu-companies-api-openapi.yml
  format: yaml
  label: Baltic Firms Companies API
  slug: balticfirms-eu-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-companies-api-openapi.yml
- filename: balticfirms-eu-datasets-api-openapi.yml
  format: yaml
  label: Baltic Firms Datasets API
  slug: balticfirms-eu-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-datasets-api-openapi.yml
- filename: balticfirms-eu-feeds-api-openapi.yml
  format: yaml
  label: Baltic Firms Feeds API
  slug: balticfirms-eu-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-feeds-api-openapi.yml
- filename: balticfirms-eu-reviews-api-openapi.yml
  format: yaml
  label: Baltic Firms Reviews API
  slug: balticfirms-eu-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-reviews-api-openapi.yml
- filename: balticfirms-eu-stats-api-openapi.yml
  format: yaml
  label: Baltic Firms Stats API
  slug: balticfirms-eu-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-stats-api-openapi.yml
consequence_counts:
  read: 36
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Baltic Firms Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'Baltic Firms exposes 38 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Baltic Firms
provider_slug: balticfirms-eu
slug: balticfirms-eu-agentic-access
source_filename: balticfirms-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/balticfirms-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 36\n    acting: 2\n  by_consequence:\n    read: 36\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/companies\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/history\n\
  \  method: get\n  operationId: getCompanyHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/register\n  method: post\n  operationId: registerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews\n  method: get\n  operationId: listReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews\n\
  \  method: post\n  operationId: addReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/companies/{country}/{id}/procurement\n  method: get\n  operationId: getCompanyProcurement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/courts\n  method: get\n  operationId: getCompanyCourts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/subsidies\n  method: get\n  operationId: getCompanySubsidies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/licences\n  method: get\n  operationId: getCompanyLicences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/vacancies\n  method: get\n  operationId: getCompanyVacancies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/names\n  method: get\n  operationId: getCompanyNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/reports\n  method: get\n  operationId: getCompanyReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/periods\n  method: get\n  operationId: getCompanyPeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/activities\n  method: get\n  operationId: getCompanyActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/trademarks\n  method: get\n  operationId: getCompanyTrademarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/statuses\n  method: get\n  operationId: getCompanyStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/charter\n  method: get\n  operationId: getCompanyCharter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/signals\n  method: get\n  operationId: getCompanySignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/ratios\n  method: get\n  operationId: getCompanyRatios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/checks\n  method: get\n  operationId: getCompanyChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/companies/{country}/{id}/public_money\n  method: get\n  operationId: getCompanyPublicMoney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/top_buyers\n  method: get\n  operationId: getCompanyTopBuyers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/risk_events\n  method: get\n  operationId: getCompanyRiskEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/ratings\n  method: get\n  operationId: getCompanyRatings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/companies/{country}/{id}/notices\n  method: get\n  operationId: getCompanyNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/changes\n  method: get\n  operationId: getCompanyChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/status_history\n  method: get\n  operationId: getCompanyStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/address_history\n  method: get\n  operationId: getCompanyAddressHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/companies/{country}/{id}/capital_history\n  method: get\n  operationId: getCompanyCapitalHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/company_roles\n  method: get\n  operationId: getCompanyRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/person_roles\n  method: get\n  operationId: getCompanyPersonRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{country}/{id}/similar\n  method: get\n  operationId: getCompanySimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/stats/{country}/{kind}\n  method: get\n  operationId: listStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/{country}\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/{feed}/{country}\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/balticfirms-eu/agentic-access/balticfirms-eu-agentic-access.yml
summary_line: 38 operations · 2 acting
tags:
- Company
- Data
- Baltic
- Registries
---
