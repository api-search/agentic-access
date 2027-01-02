---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 43
api_specs:
- filename: compabase-companies-api-openapi.yml
  format: yaml
  label: Compabase Companies API
  slug: compabase-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-companies-api-openapi.yml
- filename: compabase-health-api-openapi.yml
  format: yaml
  label: Compabase Health API
  slug: compabase-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-health-api-openapi.yml
- filename: compabase-persons-api-openapi.yml
  format: yaml
  label: Compabase Persons API
  slug: compabase-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-persons-api-openapi.yml
- filename: compabase-usage-api-openapi.yml
  format: yaml
  label: Compabase Usage API
  slug: compabase-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-usage-api-openapi.yml
- filename: compabase-watchlist-api-openapi.yml
  format: yaml
  label: Compabase Watchlist API
  slug: compabase-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-watchlist-api-openapi.yml
- filename: compabase-financials-api-openapi.yml
  format: yaml
  label: Compabase Financials API
  slug: compabase-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-financials-api-openapi.yml
- filename: compabase-news-api-openapi.yml
  format: yaml
  label: Compabase News API
  slug: compabase-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-news-api-openapi.yml
- filename: compabase-registers-api-openapi.yml
  format: yaml
  label: Compabase Registers API
  slug: compabase-registers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-registers-api-openapi.yml
- filename: compabase-tenders-api-openapi.yml
  format: yaml
  label: Compabase Tenders API
  slug: compabase-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-tenders-api-openapi.yml
consequence_counts:
  read: 43
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Compabase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Compabase exposes 45 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Compabase
provider_slug: compabase
slug: compabase-agentic-access
source_filename: compabase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/compabase-companies-api-openapi.yml, openapi/compabase-financials-api-openapi.yml,\n  openapi/compabase-health-api-openapi.yml, openapi/compabase-news-api-openapi.yml, openapi/compabase-persons-api-openapi.yml,\n  openapi/compabase-registers-api-openapi.yml, openapi/compabase-tenders-api-openapi.yml, openapi/compabase-usage-api-openapi.yml,\n  openapi/compabase-watchlist-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 43\n    acting: 2\n  by_consequence:\n    read: 43\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  operationId: getCompanies\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/count\n  method: get\n  operationId: getCompaniesCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}\n  method: get\n  operationId: getCompaniesKrsByKrs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/structure-people\n  method: get\n  operationId: getCompaniesKrsByKrsStructurePeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/connections\n  method: get\n  operationId: getCompaniesKrsByKrsConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/status\n  method: get\n  operationId: getCompaniesKrsByKrsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/group\n  method: get\n  operationId: getCompaniesKrsByKrsGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/export\n  method: get\n  operationId: getCompaniesExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ceidg/nip/{nip}\n  method: get\n  operationId: getCeidgNipByNip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /companies/krs/{krs}/financial-statements\n  method: get\n  operationId: getCompaniesKrsByKrsFinancialStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/statistics\n  method: get\n  operationId: getCompaniesKrsByKrsStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/financial-documents\n  method: get\n  operationId: getCompaniesKrsByKrsFinancialDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/news\n\
  \  method: get\n  operationId: getCompaniesKrsByKrsNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /persons/search\n  method: get\n  operationId: getPersonsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /persons/{personId}/connections\n  method: get\n  operationId: getPersonsByPersonIdConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/sanctions\n  method: get\n  operationId: getCompaniesKrsByKrsSanctions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/gpw\n  method: get\n  operationId: getCompaniesKrsByKrsGpw\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/nfz-contracts\n  method: get\n  operationId: getCompaniesKrsByKrsNfzContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/nfz-queues\n  method: get\n  operationId: getCompaniesKrsByKrsNfzQueues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/beneficiaries\n  method: get\n  operationId: getCompaniesKrsByKrsBeneficiaries\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/court-gazette\n  method: get\n  operationId: getCompaniesKrsByKrsCourtGazette\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/energy-licenses\n  method: get\n  operationId: getCompaniesKrsByKrsEnergyLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/eu-funds\n  method: get\n  operationId: getCompaniesKrsByKrsEuFunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/eu-grants\n  method: get\n  operationId: getCompaniesKrsByKrsEuGrants\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/financial-licenses\n  method: get\n  operationId: getCompaniesKrsByKrsFinancialLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/insolvency\n  method: get\n  operationId: getCompaniesKrsByKrsInsolvency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/public-aid\n  method: get\n  operationId: getCompaniesKrsByKrsPublicAid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/real-estate\n  method: get\n  operationId: getCompaniesKrsByKrsRealEstate\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/website-facts\n  method: get\n  operationId: getCompaniesKrsByKrsWebsiteFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/procurement-counterparties\n  method: get\n  operationId: getCompaniesKrsByKrsProcurementCounterparties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/filing-timeliness\n  method: get\n  operationId: getCompaniesKrsByKrsFilingTimeliness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/secured-liabilities\n  method: get\n  operationId: getCompaniesKrsByKrsSecuredLiabilities\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/tenders\n  method: get\n  operationId: getCompaniesKrsByKrsTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/krs/{krs}/waste-registry\n  method: get\n  operationId: getCompaniesKrsByKrsWasteRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ceidg/nip/{nip}/website-facts\n  method: get\n  operationId: getCeidgNipByNipWebsiteFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ceidg/nip/{nip}/procurement-counterparties\n  method: get\n  operationId: getCeidgNipByNipProcurementCounterparties\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ceidg/nip/{nip}/nfz-queues\n  method: get\n  operationId: getCeidgNipByNipNfzQueues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders\n  method: get\n  operationId: getTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/awards\n  method: get\n  operationId: getTendersAwards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist/krs/{krs}\n  method: post\n  operationId: postWatchlistKrsByKrs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist/krs/{krs}\n  method: delete\n  operationId: deleteWatchlistKrsByKrs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/compabase/agentic-access/compabase-agentic-access.yml
summary_line: 45 operations · 2 acting
tags:
- Company
- Data
- Polish
- Business
- Finance
- Risk Management
- Artificial Intelligence
---
