---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 36
api_specs:
- filename: firmsee-com-companies-api-openapi.yml
  format: yaml
  label: Firmsee Companies API
  slug: firmsee-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-companies-api-openapi.yml
- filename: firmsee-com-enrichment-api-openapi.yml
  format: yaml
  label: Firmsee Enrichment API
  slug: firmsee-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-enrichment-api-openapi.yml
- filename: firmsee-com-meta-api-openapi.yml
  format: yaml
  label: Firmsee Meta API
  slug: firmsee-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-meta-api-openapi.yml
- filename: firmsee-com-tenders-api-openapi.yml
  format: yaml
  label: Firmsee Tenders API
  slug: firmsee-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-tenders-api-openapi.yml
consequence_counts:
  read: 36
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Firmsee Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Firmsee exposes 37 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Firmsee
provider_slug: firmsee-com
slug: firmsee-com-agentic-access
source_filename: firmsee-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/firmsee-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 36\n    acting: 1\n  by_consequence:\n    read: 36\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /se/company/{orgnr}\n  method: get\n  operationId: getSECompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /no/company/{orgnr}\n  method: get\n  operationId:\
  \ getNOCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fr/company/{siren}\n  method: get\n  operationId: getFRCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uk/company/{number}\n  method: get\n  operationId: getUKCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fi/company/{businessId}\n  method: get\n  operationId: getFICompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ie/company/{number}\n  method: get\n  operationId: getIECompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /cz/company/{ico}\n  method: get\n  operationId: getCZCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pl/company/{krs}\n  method: get\n  operationId: getPLCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ee/company/{code}\n  method: get\n  operationId: getEECompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lv/company/{regcode}\n  method: get\n  operationId: getLVCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ch/company/{uid}\n  method: get\n  operationId: getCHCompany\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sk/company/{ico}\n  method: get\n  operationId: getSKCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /si/company/{maticna}\n  method: get\n  operationId: getSICompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cy/company/{number}\n  method: get\n  operationId: getCYCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /us/company/{number}\n  method: get\n  operationId: getUSCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ca/company/{number}\n  method: get\n  operationId: getCACompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /au/company/{number}\n  method: get\n  operationId: getAUCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sg/company/{number}\n  method: get\n  operationId: getSGCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fi/search\n  method: get\n  operationId: searchFICompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ie/search\n  method: get\n  operationId: searchIECompanies\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cz/search\n  method: get\n  operationId: searchCZCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lv/search\n  method: get\n  operationId: searchLVCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ch/search\n  method: get\n  operationId: searchCHCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /si/search\n  method: get\n  operationId: searchSICompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cy/search\n  method: get\n  operationId: searchCYCompanies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /us/search\n  method: get\n  operationId: searchUSCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /au/search\n  method: get\n  operationId: searchAUCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sg/search\n  method: get\n  operationId: searchSGCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/find\n  method: get\n  operationId: findCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /industries\n  method: get\n  operationId: lookupIndustry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/eu\n  method: get\n  operationId: searchEuTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/uk\n  method: get\n  operationId: searchUkTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cy/tenders\n  method: get\n  operationId: searchCyTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cy/tenders/{id}\n  method: get\n  operationId: getCyTender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instantly/enrich\n  method: get\n  operationId: enrichLeadGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instantly/enrich\n  method: post\n  operationId: enrichLeadPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/firmsee-com/agentic-access/firmsee-com-agentic-access.yml
summary_line: 37 operations · 1 acting
tags:
- B2B
- Lead Lists
- Financial Data
- Europe
- Company Data
- Public Tenders
- Hiring signals
- Sales Enrichment
- Procurement
- Compliance
- Market Research
---
