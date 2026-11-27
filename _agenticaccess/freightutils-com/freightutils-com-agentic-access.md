---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 35
api_specs:
- filename: freightutils-com-adr-api-openapi.yml
  format: yaml
  label: FreightUtils ADR API
  slug: freightutils-com-adr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-adr-api-openapi.yml
- filename: freightutils-com-calculators-api-openapi.yml
  format: yaml
  label: FreightUtils Calculators API
  slug: freightutils-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-calculators-api-openapi.yml
- filename: freightutils-com-composite-api-openapi.yml
  format: yaml
  label: FreightUtils Composite API
  slug: freightutils-com-composite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-composite-api-openapi.yml
- filename: freightutils-com-consignment-api-openapi.yml
  format: yaml
  label: FreightUtils Consignment API
  slug: freightutils-com-consignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-consignment-api-openapi.yml
- filename: freightutils-com-customs-api-openapi.yml
  format: yaml
  label: FreightUtils Customs API
  slug: freightutils-com-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-customs-api-openapi.yml
- filename: freightutils-com-reference-api-openapi.yml
  format: yaml
  label: FreightUtils Reference API
  slug: freightutils-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-reference-api-openapi.yml
- filename: freightutils-com-reference-data-api-openapi.yml
  format: yaml
  label: FreightUtils Reference Data API
  slug: freightutils-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightutils-com/openapi/freightutils-com-reference-data-api-openapi.yml
consequence_counts:
  physical: 1
  read: 35
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FreightUtils Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/shipment/summary
operation_count: 40
overview: 'FreightUtils exposes 40 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FreightUtils
provider_slug: freightutils-com
slug: freightutils-com-agentic-access
source_filename: freightutils-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/freightutils-com-adr-api-openapi.yml, openapi/freightutils-com-calculators-api-openapi.yml,\n  openapi/freightutils-com-composite-api-openapi.yml, openapi/freightutils-com-consignment-api-openapi.yml,\n  openapi/freightutils-com-customs-api-openapi.yml, openapi/freightutils-com-reference-api-openapi.yml,\n  openapi/freightutils-com-reference-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 35\n    acting: 5\n  by_consequence:\n    read: 35\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/adr\n  method: get\n  operationId: lookupAdr\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr-calculator\n  method: get\n  operationId: calculateAdrExemptionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr-calculator\n  method: post\n  operationId: calculateAdrExemption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/lq-check\n  method: post\n  operationId: checkLqEq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/adr/codes\n  method: get\n  operationId: listAdrCodes\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/codes/{family}/{code}\n  method: get\n  operationId: getAdrCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/consignment-check\n  method: post\n  operationId: checkAdrConsignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ldm\n  method: get\n  operationId: calculateLdm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cbm\n  method: get\n  operationId: calculateCbm\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chargeable-weight\n  method: get\n  operationId: calculateChargeableWeight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pallet\n  method: get\n  operationId: calculatePalletFitting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/convert\n  method: get\n  operationId: convertUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/emissions\n  method: get\n  operationId: calculateEmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/validate\n  method: get\n  operationId: validateIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validate\n  method: post\n  operationId: validateConsignmentObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ics2-check\n  method: get\n  operationId: checkIcs2StopWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/receipts/{check_id}\n  method: get\n  operationId: getCheckReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/receipts/{check_id}/verify\n  method: get\n  operationId: verifyCheckReceipt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/shipment/summary\n  method: post\n  operationId: shipmentSummary\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/consignment\n  method: post\n  operationId: calculateConsignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/duty\n  method: post\n  operationId: estimateDuty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/unlocode\n  method:\
  \ get\n  operationId: searchUnlocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr\n  method: get\n  operationId: lookupAdr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr-calculator\n  method: get\n  operationId: calculateAdrExemptionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr-calculator\n  method: post\n  operationId: calculateAdrExemption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airlines\n  method: get\n  operationId: searchAirlines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incoterms\n  method: get\n  operationId: lookupIncoterms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hs\n  method: get\n  operationId: lookupHsCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/containers\n  method: get\n  operationId: getContainers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/uld\n  method: get\n  operationId: getULDs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vehicles\n  method: get\n  operationId: getVehicles\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/lq-check\n  method: post\n  operationId: checkLqEq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/airports\n  method: get\n  operationId: lookupAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nearest-airport\n  method: get\n  operationId: nearestAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/resolve\n  method: get\n  operationId: resolveReference\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/codes\n  method: get\n  operationId: listAdrCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/codes/{family}/{code}\n  method: get\n  operationId: getAdrCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr/consignment-check\n  method: post\n  operationId: checkAdrConsignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/coverage\n  method: get\n  operationId: getCoverageMatrix\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-licensing\n  method: get\n  operationId: getDataLicensing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/freightutils-com/agentic-access/freightutils-com-agentic-access.yml
summary_line: 40 operations · 5 acting
tags:
- Company
- Logistics
- Freight
- Data
---
