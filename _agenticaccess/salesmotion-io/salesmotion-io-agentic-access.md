---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 51
api_specs:
- filename: salesmotion-io-account-insights-api-openapi.yml
  format: yaml
  label: Salesmotion Account Insights API
  slug: salesmotion-io-account-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-account-insights-api-openapi.yml
- filename: salesmotion-io-accounts-api-openapi.yml
  format: yaml
  label: Salesmotion Accounts API
  slug: salesmotion-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-accounts-api-openapi.yml
- filename: salesmotion-io-admin-api-openapi.yml
  format: yaml
  label: Salesmotion Admin API
  slug: salesmotion-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-admin-api-openapi.yml
- filename: salesmotion-io-analytics-api-openapi.yml
  format: yaml
  label: Salesmotion Analytics API
  slug: salesmotion-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-analytics-api-openapi.yml
- filename: salesmotion-io-companies-api-openapi.yml
  format: yaml
  label: Salesmotion Companies API
  slug: salesmotion-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-companies-api-openapi.yml
- filename: salesmotion-io-company-directory-api-openapi.yml
  format: yaml
  label: Salesmotion Company Directory API
  slug: salesmotion-io-company-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-company-directory-api-openapi.yml
- filename: salesmotion-io-contacts-api-openapi.yml
  format: yaml
  label: Salesmotion Contacts API
  slug: salesmotion-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-contacts-api-openapi.yml
- filename: salesmotion-io-feedback-api-openapi.yml
  format: yaml
  label: Salesmotion Feedback API
  slug: salesmotion-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-feedback-api-openapi.yml
- filename: salesmotion-io-life-sciences-api-openapi.yml
  format: yaml
  label: Salesmotion Life Sciences API
  slug: salesmotion-io-life-sciences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-life-sciences-api-openapi.yml
- filename: salesmotion-io-life-sciences-discover-api-openapi.yml
  format: yaml
  label: Salesmotion Life Sciences Discover API
  slug: salesmotion-io-life-sciences-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-life-sciences-discover-api-openapi.yml
- filename: salesmotion-io-signals-api-openapi.yml
  format: yaml
  label: Salesmotion Signals API
  slug: salesmotion-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-signals-api-openapi.yml
- filename: salesmotion-io-usage-api-openapi.yml
  format: yaml
  label: Salesmotion Usage API
  slug: salesmotion-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-usage-api-openapi.yml
- filename: salesmotion-io-workspace-api-openapi.yml
  format: yaml
  label: Salesmotion Workspace API
  slug: salesmotion-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesmotion-io/openapi/salesmotion-io-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 51
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Salesmotion Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/contacts/{contactId}/lemlist
operation_count: 77
overview: 'Salesmotion exposes 77 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 25 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Salesmotion
provider_slug: salesmotion-io
slug: salesmotion-io-agentic-access
source_filename: salesmotion-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/salesmotion-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 51\n    acting: 26\n  by_consequence:\n    read: 51\n    write: 25\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-lists\n  method: get\n  operationId: listAccountLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-lists\n\
  \  method: post\n  operationId: createAccountList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospecting-setup\n  method: get\n  operationId: getProspectingSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-lists/{listId}/accounts\n  method: get\n  operationId: listAccountListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-lists/{listId}/accounts\n  method: post\n  operationId: addAccountsToList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account-lists/{listId}/accounts\n  method: delete\n  operationId: removeAccountsFromList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/resolve\n  method: get\n  operationId: resolveCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/resolve\n  method: post\n  operationId: resolveCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/events\n  method: get\n  operationId: listAnalyticsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-insights\n  method: get\n  operationId: getAccountInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}\n  method: delete\n  operationId: removeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}\n  method: patch\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: post\n  operationId: addAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyId}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/by-input/{companyInputId}\n  method: get\n  operationId: getCompanyByInput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/news-articles\n  method: get\n  operationId: listCompanyNewsArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/job-openings\n  method: get\n  operationId: listCompanyJobOpenings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/earnings-calls\n  method: get\n  operationId: listCompanyEarningsCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/filings\n  method: get\n  operationId: listCompanyFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}/contacts\n  method: get\n  operationId: listAccountContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}/signals\n\
  \  method: get\n  operationId: listAccountSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{contactId}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/counts\n  method: get\n  operationId: getSignalCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/{signalId}\n  method: get\n  operationId: getSignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/requests\n  method: get\n  operationId: listUsageRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/limits\n  method: get\n  operationId: getUsageLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-lists/{listId}\n  method: patch\n  operationId: updateAccountList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account-lists/{listId}\n  method: delete\n  operationId: deleteAccountList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/admin/settings\n  method: patch\n  operationId: updateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/personas\n  method: get\n  operationId: listPersonas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/personas\n  method: post\n  operationId: createPersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/personas/{personaId}\n  method: patch\n  operationId:\
  \ updatePersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/personas/{personaId}\n  method: delete\n  operationId: deletePersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/products/{productId}\n  method: patch\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/products/{productId}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/case-studies\n  method:\
  \ get\n  operationId: listCaseStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/case-studies\n  method: post\n  operationId: createCaseStudy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/case-studies/{caseStudyId}\n  method: patch\n  operationId: updateCaseStudy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/case-studies/{caseStudyId}\n  method: delete\n  operationId: deleteCaseStudy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{accountId}/crm\n  method: post\n  operationId: pushAccountToCrm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contactId}/crm\n  method: post\n  operationId: pushContactToCrm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/contacts/{contactId}/lemlist\n  method: post\n  operationId: sendContactToLemlist\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/lookups\n  method: post\n  operationId: lookUpContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/lookups/{lookupId}\n  method: get\n  operationId: getContactLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/companies/{companyId}/people\n  method: get\n  operationId: listCompanyPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/people/emails\n  method: post\n  operationId: findCompanyPeopleEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/companies/search\n  method: post\n  operationId: searchDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/companies/count\n  method: post\n  operationId: countDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/lookups/{kind}\n\
  \  method: get\n  operationId: lookupDirectoryValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/technologies\n  method: get\n  operationId: listDirectoryTechnologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/usage\n  method: get\n  operationId: getDirectorySearchUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial-feed\n  method: get\n  operationId: getTrialFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{accountId}/clinical-trials\n  method: get\n  operationId: listAccountClinicalTrials\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/clinical-trials\n  method: get\n  operationId: listCompanyClinicalTrials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clinical-trials/{trialId}\n  method: get\n  operationId: getClinicalTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clinical-trials/by-registry-id/{registryId}\n  method: get\n  operationId: getClinicalTrialByRegistryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyId}/tags\n  method: get\n  operationId: listCompanyTags\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/companies/search\n  method: post\n  operationId: searchLifeSciencesDiscover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/events/search\n  method: post\n  operationId: searchLifeSciencesDiscoverEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/companies/count\n  method: post\n  operationId: countLifeSciencesDiscover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/filter-values/{filterKind}\n  method: get\n  operationId: lookupLifeSciencesDiscoverValues\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/saved-searches\n  method: get\n  operationId: listLifeSciencesDiscoverSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/saved-searches\n  method: post\n  operationId: createLifeSciencesDiscoverSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/life-sciences/discover/saved-searches/{savedSearchId}\n  method: patch\n  operationId: updateLifeSciencesDiscoverSavedSearch\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/life-sciences/discover/leadership-changes/search\n  method: post\n  operationId: searchLifeSciencesLeadershipChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/trials/search\n  method: post\n  operationId: searchLifeSciencesTrials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/life-sciences/discover/trials/sponsors\n  method: post\n  operationId: findLifeSciencesTrialSponsors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/salesmotion-io/agentic-access/salesmotion-io-agentic-access.yml
summary_line: 77 operations · 26 acting
tags:
- Company
- AI
- Sales
- Automation
- B2B
---
