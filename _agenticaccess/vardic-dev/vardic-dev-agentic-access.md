---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 21
api_specs:
- filename: vardic-dev-account-api-openapi.yml
  format: yaml
  label: Vardic Account API
  slug: vardic-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-account-api-openapi.yml
- filename: vardic-dev-companies-api-openapi.yml
  format: yaml
  label: Vardic Companies API
  slug: vardic-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-companies-api-openapi.yml
- filename: vardic-dev-fuel-api-openapi.yml
  format: yaml
  label: Vardic Fuel API
  slug: vardic-dev-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-fuel-api-openapi.yml
- filename: vardic-dev-postcodes-api-openapi.yml
  format: yaml
  label: Vardic Postcodes API
  slug: vardic-dev-postcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-postcodes-api-openapi.yml
- filename: vardic-dev-sanctions-api-openapi.yml
  format: yaml
  label: Vardic Sanctions API
  slug: vardic-dev-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-sanctions-api-openapi.yml
- filename: vardic-dev-vat-api-openapi.yml
  format: yaml
  label: Vardic VAT API
  slug: vardic-dev-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vat-api-openapi.yml
- filename: vardic-dev-vehicles-api-openapi.yml
  format: yaml
  label: Vardic Vehicles API
  slug: vardic-dev-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-vehicles-api-openapi.yml
- filename: vardic-dev-watches-api-openapi.yml
  format: yaml
  label: Vardic Watches API
  slug: vardic-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vardic-dev/openapi/vardic-dev-watches-api-openapi.yml
consequence_counts:
  physical: 1
  read: 21
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vardic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/watches/test-event
operation_count: 30
overview: 'Vardic exposes 30 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vardic
provider_slug: vardic-dev
slug: vardic-dev-agentic-access
source_filename: vardic-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/vardic-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 21\n    acting: 9\n  by_consequence:\n    read: 21\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/vehicles/{registration}\n  method: get\n  operationId: getVehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/bulk\n  method: post\n  operationId: bulkVehicles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches\n  method: get\n  operationId: listWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n  method: post\n  operationId: createWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches/{id}\n  method: delete\n  operationId: deleteWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/watches/test-event\n  method: post\n  operationId: testEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}\n  method: get\n  operationId: checkCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}/officers\n  method: get\n  operationId: listOfficers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}/persons-with-significant-control\n  method: get\n  operationId: listPsc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}/charges\n  method: get\n  operationId: listCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}/filing-history\n  method: get\n  operationId: listFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{number}/ownership\n  method: get\n  operationId: ownershipCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/companies/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eori/{eori}\n  method: get\n  operationId: checkEori\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vat/{vatNumber}\n  method: get\n  operationId: checkVat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/screen\n  method: post\n  operationId: screenSanctions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sanctions/screen/bulk\n  method: post\n  operationId: screenSanctionsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sanctions/screen/csv\n  method: post\n  operationId: screenSanctionsCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sanctions/checks\n  method: get\n  operationId: listSanctionsChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/checks/{id}\n\
  \  method: get\n  operationId: getSanctionsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/checks/{id}\n  method: delete\n  operationId: deleteSanctionsCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sanctions/checks/{id}/certificate\n  method: get\n  operationId: sanctionsCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/checks/{id}/results.csv\n  method: get\n  operationId: sanctionsCheckCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions/lists\n  method: get\n  operationId: sanctionsLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches/bulk\n  method: post\n  operationId: bulkWatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/postcodes/{postcode}\n  method: get\n  operationId: checkPostcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel/nearest\n  method: get\n  operationId: fuelNearest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel/stations/{id}\n  method: get\n  operationId: fuelStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel/stations/{id}/history\n  method: get\n  operationId: fuelHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vardic-dev/agentic-access/vardic-dev-agentic-access.yml
summary_line: 30 operations · 9 acting
tags:
- Company
- United Kingdom
- Vehicle Data
- Company Info
- Sanctions
---
