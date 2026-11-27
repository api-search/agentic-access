---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 10
api_specs:
- filename: leadiq-account-api-openapi.yml
  format: yaml
  label: LeadIQ Account API
  slug: leadiq-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-account-api-openapi.yml
- filename: leadiq-lists-api-openapi.yml
  format: yaml
  label: LeadIQ Lists API
  slug: leadiq-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-lists-api-openapi.yml
- filename: leadiq-prospects-api-openapi.yml
  format: yaml
  label: LeadIQ Prospects API
  slug: leadiq-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-prospects-api-openapi.yml
- filename: leadiq-company-lists-api-openapi.yml
  format: yaml
  label: LeadIQ Company Lists API
  slug: leadiq-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-company-lists-api-openapi.yml
- filename: leadiq-salesforce-api-openapi.yml
  format: yaml
  label: LeadIQ Salesforce API
  slug: leadiq-salesforce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-salesforce-api-openapi.yml
- filename: leadiq-graph-ql-api-openapi.yml
  format: yaml
  label: LeadIQ Graph QL API
  slug: leadiq-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-graph-ql-api-openapi.yml
consequence_counts:
  read: 10
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LeadIQ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'LeadIQ exposes 25 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LeadIQ
provider_slug: leadiq
slug: leadiq-agentic-access
source_filename: leadiq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/leadiq-account-api-openapi.yml, openapi/leadiq-company-lists-api-openapi.yml,\n  openapi/leadiq-graph-ql-api-openapi.yml, openapi/leadiq-lists-api-openapi.yml, openapi/leadiq-prospects-api-openapi.yml,\n  openapi/leadiq-salesforce-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 10\n    acting: 15\n  by_consequence:\n    read: 10\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/whoami\n  method: get\n  operationId: getV1Whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-lists\n  method:\
  \ get\n  operationId: getV1CompanyLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-lists\n  method: post\n  operationId: postV1CompanyLists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-lists/{listId}\n  method: get\n  operationId: getV1CompanyListsByListId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-lists/{listId}\n  method: patch\n  operationId: patchV1CompanyListsByListId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-lists/{listId}\n  method: delete\n  operationId: deleteV1CompanyListsByListId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-lists/{listId}/companies\n  method: get\n  operationId: getV1CompanyListsByListIdCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-lists/{listId}/companies\n  method: post\n  operationId: postV1CompanyListsByListIdCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-lists/{listId}/companies/batch\n  method: post\n  operationId: postV1CompanyListsByListIdCompaniesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-lists/{listId}/companies/{companyEntryId}\n  method: delete\n  operationId: deleteV1CompanyListsByListIdCompaniesByCompanyEntryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /graphql\n  method: post\n  operationId: executeGraphQL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists\n  method: post\n  operationId: postV1Lists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists\n  method: get\n  operationId: getV1Lists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists/{listId}\n  method: get\n  operationId: getV1ListsByListId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists/{listId}/prospects\n  method: get\n  operationId: getV1ListsByListIdProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists/{listId}/prospects\n  method: post\n  operationId: postV1ListsByListIdProspects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists/{listId}/prospects/batch\n  method: post\n  operationId: postV1ListsByListIdProspectsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists/{listId}/prospects/{prospectId}\n  method: post\n  operationId: postV1ListsByListIdProspectsByProspectId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospects\n  method: get\n  operationId: getV1Prospects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prospects\n  method: post\n  operationId: postV1Prospects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-email\n  method: get\n  operationId: getV1VerifyEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prospects/{prospectId}\n  method: get\n  operationId: getV1ProspectsByProspectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prospects/{prospectId}/verify-email\n  method: post\n  operationId: postV1ProspectsByProspectIdVerifyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospects/{prospectId}/export/salesforce\n  method: post\n\
  \  operationId: postV1ProspectsByProspectIdExportSalesforce\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/salesforce/find-duplicates\n  method: post\n  operationId: postV1SalesforceFindDuplicates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/leadiq/agentic-access/leadiq-agentic-access.yml
summary_line: 25 operations · 15 acting
tags:
- Sales Intelligence
- B2B Data
- Contact Data
- Lead Generation
- Prospecting
- CRM Enrichment
- Sales Engagement
- GraphQL
- MCP
- Revenue Operations
- Go-To-Market
- Data Enrichment
---
