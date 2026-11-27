---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 26
api_specs:
- filename: flinks-connect-api-openapi.yml
  format: yaml
  label: Flinks Connect API
  slug: flinks-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-connect-api-openapi.yml
- filename: flinks-enrich-api-openapi.yml
  format: yaml
  label: Flinks Enrich API
  slug: flinks-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-enrich-api-openapi.yml
- filename: flinks-authorization-api-openapi.yml
  format: yaml
  label: Flinks Authorization API
  slug: flinks-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flinks/openapi/flinks-authorization-api-openapi.yml
consequence_counts:
  read: 26
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Flinks Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Flinks exposes 34 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Flinks
provider_slug: flinks
slug: flinks-agentic-access
source_filename: flinks-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/flinks-authorization-api-openapi.yml, openapi/flinks-connect-api-openapi.yml,\n  openapi/flinks-enrich-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 26\n    acting: 8\n  by_consequence:\n    read: 26\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/{customerId}/partnerdata/{LoginId}/{AccountId}\n  method: get\n  operationId: getPartnerData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/partnerdata/authsecret/{nameofpartner}\n  method: get\n  operationId: generateAuthSecret\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/partnerdata/authsecret/disable/{permissionId}\n  method: get\n  operationId: disableAuthSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/partnerdata/authsecret/enable/{permissionId}\n  method: get\n  operationId: enableAuthSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partneraccess/{accesstoken}\n  method: get\n  operationId: partnerAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/oauth/authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/AnswerMFAQuestions\n  method: patch\n  operationId: answerMFAQuestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/GenerateAuthorizeToken\n  method: post\n  operationId: generateAuthorizeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/Authorize\n  method: post\n  operationId: postV3ByCustomerIdBankingServicesAuthorize\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/GetAccountsSummary\n  method: post\n  operationId: getAccountsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/GetAccountsDetail\n  method: post\n  operationId: getAccountsDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/GetStatements\n  method: post\n  operationId: getStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/Institutions\n  method: get\n  operationId: getInstitutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/DeleteCard/{loginId}\n  method: delete\n  operationId: deleteCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/GetAccountsSummaryAsync/{requestId}\n  method: get\n  operationId: getAccountsSummaryAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/GetAccountsDetailAsync/{requestId}\n\
  \  method: get\n  operationId: getAccountsDetailAsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/GetMFAQuestions/{loginId}\n  method: get\n  operationId: getMfaQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/GetNightlyRefreshStatus\n  method: get\n  operationId: getNightlyRefreshStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/BankingServices/Institutions/RoutingNumber/{routingNumber}\n  method: get\n  operationId: getInstitutionByRoutingNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v3/{customerId}/BankingServices/SetScheduledRefresh\n  method: patch\n  operationId: setScheduledRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/FieldMatch\n  method: post\n  operationId: fieldMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}\n  method: post\n  operationId: attributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/BankingServices/Categories/{CountryCode}\n  method: get\n  operationId: categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/attributes/library\n  method: get\n  operationId: consumerLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/attributes/library/business\n  method: get\n  operationId: businessLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetUserAnalysisAttributes\n\
  \  method: get\n  operationId: getUserAnalysisAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetAllAttributes\n  method: get\n  operationId: getAllAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetAllBusinessAttributes\n  method: get\n  operationId: getAllBusinessAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetBusinessAnalysisAttributes\n  method: get\n  operationId: getBusinessAnalysisAttributes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/prepayment/login/{LoginId}/{RequestId}\n  method: post\n  operationId: prepayment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/{customerId}/categorization/login/{loginId}/requestid/{requestId}\n  method: get\n  operationId: getCategorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetCreditRiskAttributes\n  method: get\n  operationId: getCreditRiskAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetIncomeAttributes\n  method: get\n  operationId: getIncomeAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/{customerId}/insight/login/{loginId}/attributes/{requestId}/GetLendingAttributes\n  method: get\n  operationId: getLendingAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flinks/agentic-access/flinks-agentic-access.yml
summary_line: 34 operations · 8 acting
tags:
- Financial Data
- Open Banking
- Bank Aggregation
- Fintech
- Canada
---
