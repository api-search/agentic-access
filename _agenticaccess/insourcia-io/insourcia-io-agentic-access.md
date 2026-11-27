---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 23
api_specs:
- filename: insourcia-io-auth-api-openapi.yml
  format: yaml
  label: Insourcia Auth API
  slug: insourcia-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-auth-api-openapi.yml
- filename: insourcia-io-company-api-openapi.yml
  format: yaml
  label: Insourcia Company API
  slug: insourcia-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-company-api-openapi.yml
- filename: insourcia-io-directors-api-openapi.yml
  format: yaml
  label: Insourcia Directors API
  slug: insourcia-io-directors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-directors-api-openapi.yml
- filename: insourcia-io-documents-api-openapi.yml
  format: yaml
  label: Insourcia Documents API
  slug: insourcia-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-documents-api-openapi.yml
- filename: insourcia-io-events-api-openapi.yml
  format: yaml
  label: Insourcia Events API
  slug: insourcia-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-events-api-openapi.yml
- filename: insourcia-io-financials-api-openapi.yml
  format: yaml
  label: Insourcia Financials API
  slug: insourcia-io-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-financials-api-openapi.yml
- filename: insourcia-io-search-api-openapi.yml
  format: yaml
  label: Insourcia Search API
  slug: insourcia-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-search-api-openapi.yml
- filename: insourcia-io-veille-api-openapi.yml
  format: yaml
  label: Insourcia Veille API
  slug: insourcia-io-veille-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-veille-api-openapi.yml
- filename: insourcia-io-webhooks-api-openapi.yml
  format: yaml
  label: Insourcia Webhooks API
  slug: insourcia-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-webhooks-api-openapi.yml
consequence_counts:
  read: 23
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Insourcia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Insourcia exposes 31 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Insourcia
provider_slug: insourcia-io
slug: insourcia-io-agentic-access
source_filename: insourcia-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/insourcia-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 23\n    acting: 8\n  by_consequence:\n    read: 23\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/enrich\n  method: post\n  operationId:\
  \ enrichCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/enrich/fields\n  method: get\n  operationId: getEnrichFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/resolve\n  method: post\n  operationId: resolveCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/batch\n  method: get\n  operationId: getCompaniesBatch\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/batch/risk\n  method: get\n  operationId: getCreditRisksBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/batch/financials\n  method: get\n  operationId: getFinancialsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/batch/directors\n  method: get\n  operationId: getDirectorsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/batch/events\n  method: get\n  operationId: getEventsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /companies/batch/graph\n  method: get\n  operationId: getCompanyGraphsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/directors/search\n  method: get\n  operationId: searchDirectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/directors/companies\n  method: get\n  operationId: searchDirectorCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/directors/reveal-email\n  method: post\n  operationId: revealDirectorEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/{siren}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/financials\n  method: get\n  operationId: getFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{type}/{id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/directors\n  method: get\n  operationId: getDirectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/search\n\
  \  method: get\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/graph\n  method: get\n  operationId: getCompanyGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/risk\n  method: get\n  operationId: getCreditRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{siren}/risk/history\n  method: get\n  operationId: getCreditRiskHistory\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/read\n  method: post\n  operationId: markNewsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches\n  method: get\n  operationId: listSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches\n  method: post\n  operationId: createSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/companies\n  method: get\n  operationId: listWatchedCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/companies\n  method: post\n  operationId: watchCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/monitoring\n  method: post\n  operationId: setListMonitoring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/companies/{siren}\n  method: delete\n  operationId: unwatchCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/insourcia-io/agentic-access/insourcia-io-agentic-access.yml
summary_line: 31 operations · 8 acting
tags:
- Private Market Intelligence
- AI Integration
- Financial Data
- Company Search
- Risk Assessment
---
