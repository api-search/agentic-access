---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 15
api_specs:
- filename: privco-contact-api-openapi.yml
  format: yaml
  label: Privco Contact API
  slug: privco-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-contact-api-openapi.yml
- filename: privco-finance-api-openapi.yml
  format: yaml
  label: Privco Finance API
  slug: privco-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-finance-api-openapi.yml
- filename: privco-identification-api-openapi.yml
  format: yaml
  label: Privco Identification API
  slug: privco-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-identification-api-openapi.yml
- filename: privco-m-a-deals-api-openapi.yml
  format: yaml
  label: Privco M&A Deals API
  slug: privco-m-a-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-m-a-deals-api-openapi.yml
- filename: privco-people-api-openapi.yml
  format: yaml
  label: Privco People API
  slug: privco-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-people-api-openapi.yml
- filename: privco-profile-api-openapi.yml
  format: yaml
  label: Privco Profile API
  slug: privco-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-profile-api-openapi.yml
- filename: privco-retirement-plans-api-openapi.yml
  format: yaml
  label: Privco Retirement plans API
  slug: privco-retirement-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-retirement-plans-api-openapi.yml
- filename: privco-search-api-openapi.yml
  format: yaml
  label: Privco Search API
  slug: privco-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-search-api-openapi.yml
- filename: privco-usage-logging-api-openapi.yml
  format: yaml
  label: Privco Usage & Logging API
  slug: privco-usage-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-usage-logging-api-openapi.yml
- filename: privco-vc-deals-api-openapi.yml
  format: yaml
  label: Privco VC Deals API
  slug: privco-vc-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-vc-deals-api-openapi.yml
consequence_counts:
  read: 15
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Privco Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Privco exposes 20 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Privco
provider_slug: privco
slug: privco-agentic-access
source_filename: privco-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/privco-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 15\n    acting: 5\n  by_consequence:\n    read: 15\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /match/{name}\n  method: get\n  operationId: SearchController_match\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identification/company\n  method: post\n  operationId: IdentificationController_identifyCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company_search\n  method: post\n  operationId: SearchController_companySearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company_similar/{profileId}\n  method: get\n  operationId: SearchController_companySimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding_search\n  method: post\n  operationId: SearchController_fundingSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deal_search\n  method: post\n  operationId: SearchController_dealSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people_search\n  method: post\n  operationId: SearchController_peopleSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /industry_keyword\n  method: get\n  operationId: SearchController_industryKeyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /industry_pics\n  method: get\n  operationId: SearchController_industryPics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/{profileType}/{profileId}\n  method: get\n  operationId: ProfileController_getProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /general_profile/{profileType}/{profileId}\n  method: get\n  operationId: ProfileController_getGeneralProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financials/{profileType}/{profileId}\n  method: get\n  operationId: FinanceController_getFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revenue_financials/{profileType}/{profileId}\n  method: get\n  operationId: FinanceController_getRevenueFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vc_deals/{profileType}/{profileId}\n  method: get\n  operationId: VcController_getVC\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ma_deals/{profileType}/{profileId}\n  method: get\n  operationId: MaController_getMA\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retirement_plans/{profileType}/{profileId}\n  method: get\n  operationId: RetirementPlansController_getRetirementPlans\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{profileType}/{profileId}\n  method: get\n  operationId: PeopleController_getPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company_contact/{hash}\n  method: get\n  operationId: ContactController_getCompanyContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investor_contact/{hash}\n  method: get\n  operationId: ContactController_getInvestorContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: LoggerController_getHello\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/privco/agentic-access/privco-agentic-access.yml
summary_line: 20 operations · 5 acting
tags:
- Financial Data
- Private Companies
- Data Analytics
- Business Intelligence
---
