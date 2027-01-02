---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 30
api_specs:
- filename: truckstop-booked-rates-api-openapi.yml
  format: yaml
  label: Truckstop Booked Rates API
  slug: truckstop-booked-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-booked-rates-api-openapi.yml
- filename: truckstop-book-it-now-api-openapi.yml
  format: yaml
  label: Truckstop Book It Now API
  slug: truckstop-book-it-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-book-it-now-api-openapi.yml
- filename: truckstop-calling-the-authentication-api-api-openapi.yml
  format: yaml
  label: Truckstop Calling the Authentication API
  slug: truckstop-calling-the-authentication-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-calling-the-authentication-api-api-openapi.yml
- filename: truckstop-carrier-hub-api-openapi.yml
  format: yaml
  label: Truckstop Carrier Hub API
  slug: truckstop-carrier-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-carrier-hub-api-openapi.yml
- filename: truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
  format: yaml
  label: Truckstop Check a carrier's RMIS certification status API
  slug: truckstop-check-a-carrier-s-rmis-certification-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-check-a-carrier-s-rmis-certification-status-api-openapi.yml
- filename: truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
  format: yaml
  label: Truckstop Find carrier(s) related to email or phone API
  slug: truckstop-find-carrier-s-related-to-email-or-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-carrier-s-related-to-email-or-phone-api-openapi.yml
- filename: truckstop-find-report-by-dot-or-mc-api-openapi.yml
  format: yaml
  label: Truckstop Find report by DOT or MC API
  slug: truckstop-find-report-by-dot-or-mc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-find-report-by-dot-or-mc-api-openapi.yml
- filename: truckstop-manage-your-loads-api-openapi.yml
  format: yaml
  label: Truckstop Manage your loads API
  slug: truckstop-manage-your-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-manage-your-loads-api-openapi.yml
- filename: truckstop-posted-rates-api-openapi.yml
  format: yaml
  label: Truckstop Posted Rates API
  slug: truckstop-posted-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-posted-rates-api-openapi.yml
- filename: truckstop-rate-crowd-sourcing-api-openapi.yml
  format: yaml
  label: Truckstop Rate Crowd Sourcing API
  slug: truckstop-rate-crowd-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-rate-crowd-sourcing-api-openapi.yml
- filename: truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
  format: yaml
  label: Truckstop Run risk factors analyses in bulk API
  slug: truckstop-run-risk-factors-analyses-in-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-run-risk-factors-analyses-in-bulk-api-openapi.yml
- filename: truckstop-user-management-api-openapi.yml
  format: yaml
  label: Truckstop User Management API
  slug: truckstop-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truckstop/openapi/truckstop-user-management-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Truckstop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /tendering/v1/load/{LoadId}
operation_count: 55
overview: 'Truckstop exposes 55 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 24 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Truckstop
provider_slug: truckstop
slug: truckstop-agentic-access
source_filename: truckstop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/truckstop-authentication-api-openapi.yml, openapi/truckstop-carrierhub-api-openapi.yml,\n  openapi/truckstop-load-management-api-openapi.yml, openapi/truckstop-rate-insights-api-openapi.yml,\n  openapi/truckstop-risk-factor-analysis-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    acting: 25\n    connected: 30\n  by_consequence:\n    write: 24\n    read: 30\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitoring/carriers/changes\n  method: get\n  operationId: get-monitoring-carrier-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitoring/carriers/{dotNumber}\n  method: get\n  operationId: get-monitoring-carrier-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitoring/carriers/{dotNumber}/changes\n  method: get\n  operationId: get-monitoring-carrier-detail-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mynetwork\n  method: post\n  operationId: manage-mynetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mynetwork\n  method: get\n  operationId: get-mynetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountmanagement/v1/accountuser/active\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companymanagement/v2/carrier\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companymanagement/v2/carrier/search\n  method:\
  \ post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companymanagement/v2/carrier/searchfield\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companymanagement/v2/carrier/sortfield\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companymanagement/v2/carrier/{carrierProfileId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companymanagement/v2/carrier/{carrierProfileId}\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companymanagement/v2/carrier/{carrierProfileId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/carrier/search/{groupId}\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groupmanagement/v2/group\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/carrier/{carrierProfileId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/search\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groupmanagement/v2/group/{groupId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/{groupId}\n  method: delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/{groupId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/{groupId}/carrier/{carrierProfileId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groupmanagement/v2/group/{groupId}/carrier/{carrierProfileId}\n\
  \  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/boost\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/boost\n  method:\
  \ put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/refresh/integrator\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/search\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loadmanagement/v2/load/searchfield\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /loadmanagement/v2/load/sortfield\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loadmanagement/v2/load/{LoadGuid}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/{LoadGuid}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loadmanagement/v2/load/{LoadGuid}\n  method: get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tendering/v1/account/tender/overview\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tendering/v1/load/{LoadId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tendering/v1/load/{LoadId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /tendering/v1/tender/{TenderId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tendering/v2/account\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /termsandconditions/v1/ratecon\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /termsandconditions/v1/ratecon/search\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /termsandconditions/v1/ratecon/searchfield\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /termsandconditions/v1/ratecon/sortfield\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /termsandconditions/v1/ratecon/{TC_ID}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /termsandconditions/v1/ratecon/{TC_ID}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /termsandconditions/v1/ratecon/{TC_ID}\n  method: delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modeledrate/v3/booked/history/threeyear\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modeledrate/v3/booked/rateestimate\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modeledrate/v3/booked/trend/fourweek\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modeledrate/v3/posted/rateestimate\n  method: post\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modeledrate/v3/posted/trend/fourweek\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ratecrowdsourcing/v2/rates\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /riskfactoranalysis/v1/carriers\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /riskfactoranalysis/v1/carriers/search\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /riskfactoranalysis/v1/carriers/{dotNumber}/certification\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /riskfactoranalysis/v1/carriers/{identifier}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/truckstop/agentic-access/truckstop-agentic-access.yml
summary_line: 55 operations · 25 acting · 1 human-in-the-loop
tags:
- Freight
- Load Board
- Trucking
- Logistics
- Freight Marketplace
- Carrier Search
- Rate Insights
- Transportation
- Shippers
- Freight Brokerage
---
