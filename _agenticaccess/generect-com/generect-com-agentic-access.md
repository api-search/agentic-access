---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 36
api_specs:
- filename: generect-com-1-auth-api-openapi.yml
  format: yaml
  label: Generect 1. Auth API
  slug: generect-com-1-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-1-auth-api-openapi.yml
- filename: generect-com-10-phone-api-openapi.yml
  format: yaml
  label: Generect 10. Phone API
  slug: generect-com-10-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-10-phone-api-openapi.yml
- filename: generect-com-11-webhooks-api-openapi.yml
  format: yaml
  label: Generect 11. Webhooks API
  slug: generect-com-11-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-11-webhooks-api-openapi.yml
- filename: generect-com-2-transactions-api-openapi.yml
  format: yaml
  label: Generect 2. Transactions API
  slug: generect-com-2-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-2-transactions-api-openapi.yml
- filename: generect-com-3-leads-api-openapi.yml
  format: yaml
  label: Generect 3. Leads API
  slug: generect-com-3-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-3-leads-api-openapi.yml
- filename: generect-com-4-companies-api-openapi.yml
  format: yaml
  label: Generect 4. Companies API
  slug: generect-com-4-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-4-companies-api-openapi.yml
- filename: generect-com-5-preview-api-openapi.yml
  format: yaml
  label: Generect 5. Preview API
  slug: generect-com-5-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-5-preview-api-openapi.yml
- filename: generect-com-6-enrich-api-openapi.yml
  format: yaml
  label: Generect 6. Enrich API
  slug: generect-com-6-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-6-enrich-api-openapi.yml
- filename: generect-com-7-email-api-openapi.yml
  format: yaml
  label: Generect 7. Email API
  slug: generect-com-7-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-7-email-api-openapi.yml
- filename: generect-com-8-accounts-api-openapi.yml
  format: yaml
  label: Generect 8. Accounts API
  slug: generect-com-8-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-8-accounts-api-openapi.yml
- filename: generect-com-9-search-api-openapi.yml
  format: yaml
  label: Generect 9. Search API
  slug: generect-com-9-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-9-search-api-openapi.yml
- filename: generect-com-auth-api-openapi.yml
  format: yaml
  label: Generect Auth API
  slug: generect-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-auth-api-openapi.yml
- filename: generect-com-linked-in-api-openapi.yml
  format: yaml
  label: Generect Linked In API
  slug: generect-com-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-linked-in-api-openapi.yml
consequence_counts:
  read: 36
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Generect Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 53
overview: 'Generect exposes 53 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Generect
provider_slug: generect-com
slug: generect-com-agentic-access
source_filename: generect-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/generect-com-1-auth-api-openapi.yml, openapi/generect-com-10-phone-api-openapi.yml,\n  openapi/generect-com-11-webhooks-api-openapi.yml, openapi/generect-com-2-transactions-api-openapi.yml,\n  openapi/generect-com-3-leads-api-openapi.yml, openapi/generect-com-4-companies-api-openapi.yml,\n  openapi/generect-com-5-preview-api-openapi.yml, openapi/generect-com-6-enrich-api-openapi.yml,\n  openapi/generect-com-7-email-api-openapi.yml, openapi/generect-com-8-accounts-api-openapi.yml,\n  openapi/generect-com-9-search-api-openapi.yml, openapi/generect-com-auth-api-openapi.yml,\n  openapi/generect-com-linked-in-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n\
  \    acting: 17\n    connected: 36\n  by_consequence:\n    write: 17\n    read: 36\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth/token/login/\n  method: post\n  operationId: tokenLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/users/me/\n  method: get\n  operationId: getUserMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/phone/find/\n  method: post\n  operationId: postApiV1PhoneFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/phone/find/bulk/\n  method: post\n  operationId: postApiV1PhoneFindBulk\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/phone/find/bulk/{job_id}/\n  method: get\n  operationId: getApiV1PhoneFindBulkByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: get\n  operationId: getApiV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: post\n  operationId: postApiV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/\n  method: get\n  operationId: getApiV1WebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/\n  method: put\n  operationId: putApiV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/\n  method: patch\n  operationId: patchApiV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/\n  method: delete\n  operationId: deleteApiV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/test/\n  method: post\n  operationId: postApiV1WebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/transactions/\n  method: get\n  operationId: getListOfTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/linkedin/leads/by_link/\n  method: post\n  operationId: getLeadByLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/leads/by_icp/\n  method: post\n  operationId: getListOfLeadsByIcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/leads/by_icp/get_count/\n  method: post\n  operationId: countLeadsByIcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/companies/by_link/\n  method: post\n  operationId: getCompanyByLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/companies/by_icp/\n\
  \  method: post\n  operationId: getListOfCompaniesByIcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/companies/by_icp/get_count/\n  method: post\n  operationId: countCompaniesByIcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preview/leads/\n  method: post\n  operationId: postApiV1PreviewLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preview/leads/count/\n  method: post\n  operationId: postApiV1PreviewLeadsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/enrich/database/lead/\n  method: post\n  operationId: postApiV1EnrichDatabaseLead\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/realtime/lead/\n  method: post\n  operationId: postApiV1EnrichRealtimeLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/database/company/\n  method: post\n  operationId: postApiV1EnrichDatabaseCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/enrich/realtime/company/\n  method: post\n  operationId: postApiV1EnrichRealtimeCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/database/leads/bulk/\n  method: post\n  operationId: postApiV1EnrichDatabaseLeadsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/realtime/leads/bulk/\n  method: post\n  operationId: postApiV1EnrichRealtimeLeadsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/leads/bulk/{job_id}/\n  method: get\n  operationId: getApiV1EnrichLeadsBulkByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/enrich/database/companies/bulk/\n  method: post\n  operationId: postApiV1EnrichDatabaseCompaniesBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/realtime/companies/bulk/\n  method: post\n  operationId: postApiV1EnrichRealtimeCompaniesBulk\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/enrich/companies/bulk/{job_id}/\n  method: get\n  operationId: getApiV1EnrichCompaniesBulkByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/find/\n  method: post\n  operationId: postApiV1EmailFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/find/bulk/\n  method: post\n  operationId: postApiV1EmailFindBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/find/bulk/{job_id}/\n  method: get\n  operationId: getApiV1EmailFindBulkByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/validate/\n  method: post\n  operationId: postApiV1EmailValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/me/\n  method: get\n  operationId: getApiV1AccountsMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/usage/\n  method: get\n  operationId: getApiV1AccountsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/transactions/\n  method: get\n  operationId: getApiV1AccountsTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/tokens/analytics/\n  method: get\n  operationId: getApiV1AccountsTokensAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/leads/\n  method: post\n  operationId: postApiV1SearchDatabaseLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/leads/count/\n  method: post\n  operationId: postApiV1SearchDatabaseLeadsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/companies/\n  method: post\n  operationId: postApiV1SearchDatabaseCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/companies/count/\n  method: post\n  operationId: postApiV1SearchDatabaseCompaniesCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/company-leads/\n  method: post\n  operationId: postApiV1SearchDatabaseCompanyLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/database/company-leads/count/\n  method: post\n  operationId: postApiV1SearchDatabaseCompanyLeadsCount\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/realtime/leads/\n  method: post\n  operationId: postApiV1SearchRealtimeLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/realtime/leads/count/\n  method: post\n  operationId: postApiV1SearchRealtimeLeadsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/realtime/companies/\n  method: post\n  operationId: postApiV1SearchRealtimeCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/realtime/companies/count/\n  method: post\n  operationId: postApiV1SearchRealtimeCompaniesCount\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/realtime/company-leads/\n  method: post\n  operationId: postApiV1SearchRealtimeCompanyLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/transactions/spent_credits/\n  method: get\n  operationId: getApiAuthTransactionsSpentCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/email_finder/\n  method: post\n  operationId: postApiLinkedinEmailFinder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/linkedin/email_validator/\n  method: post\n  operationId: postApiLinkedinEmailValidator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/generect-com/agentic-access/generect-com-agentic-access.yml
summary_line: 53 operations · 17 acting
tags:
- B2B
- Lead Generation
- Real-Time Data
- Software-as-a-Service
---
