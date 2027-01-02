---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 23
api_specs:
- filename: usaref-dev-alerts-api-openapi.yml
  format: yaml
  label: USAREF Alerts API
  slug: usaref-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-alerts-api-openapi.yml
- filename: usaref-dev-answers-api-openapi.yml
  format: yaml
  label: USAREF Answers API
  slug: usaref-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-answers-api-openapi.yml
- filename: usaref-dev-certified-api-openapi.yml
  format: yaml
  label: USAREF Certified API
  slug: usaref-dev-certified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-certified-api-openapi.yml
- filename: usaref-dev-discovery-api-openapi.yml
  format: yaml
  label: USAREF Discovery API
  slug: usaref-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-discovery-api-openapi.yml
- filename: usaref-dev-free-api-openapi.yml
  format: yaml
  label: USAREF Free API
  slug: usaref-dev-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-free-api-openapi.yml
- filename: usaref-dev-jobs-api-openapi.yml
  format: yaml
  label: USAREF Jobs API
  slug: usaref-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-jobs-api-openapi.yml
- filename: usaref-dev-keys-api-openapi.yml
  format: yaml
  label: USAREF Keys API
  slug: usaref-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-keys-api-openapi.yml
- filename: usaref-dev-reference-data-api-openapi.yml
  format: yaml
  label: USAREF Reference data API
  slug: usaref-dev-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-reference-data-api-openapi.yml
- filename: usaref-dev-x402-sellers-api-openapi.yml
  format: yaml
  label: USAREF x402 sellers API
  slug: usaref-dev-x402-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usaref-dev/openapi/usaref-dev-x402-sellers-api-openapi.yml
consequence_counts:
  physical: 4
  read: 23
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: USAREF Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/charge-sale
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/charge-sale/certified
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/invoice-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/invoice-payable
operation_count: 44
overview: 'USAREF exposes 44 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 17 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: USAREF
provider_slug: usaref-dev
slug: usaref-dev-agentic-access
source_filename: usaref-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/usaref-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 23\n    acting: 21\n  by_consequence:\n    read: 23\n    write: 17\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/public-holidays\n  method: get\n  operationId: getPublicHolidaysV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/holidays/{country}\n  method: get\n  operationId: getPublicHolidaysPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/{country}/holidays\n  method: get\n  operationId: getPublicHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provenance\n  method: get\n  operationId: getProvenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provenance/{country}/{series}\n  method: get\n  operationId: getProvenanceForSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/{series}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certified/{country}/{series}\n  method: get\n  operationId: getCertifiedExtract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certified/public-key\n  method: get\n  operationId: getCertifiedPublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/{series}/history\n  method: get\n  operationId: getSeriesHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brief/{country}\n  method: get\n  operationId: getCountryBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare\n  method: get\n  operationId: compareSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxid/validate\n  method: get\n  operationId: validateTaxId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxid/coverage\n  method: get\n  operationId: taxIdCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/all\n  method: get\n  operationId: getAllSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar\n  method: get\n  operationId: calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-days/is-business-day\n  method: get\n  operationId: isBusinessDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-days/add\n  method: get\n  operationId: addBusinessDays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-days/between\n  method: get\n  operationId: businessDaysBetween\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/answers/wage-check\n  method: post\n  operationId: answerWageCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/vat\n  method: post\n  operationId: answerVat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/working-days\n  method: post\n  operationId: answerWorkingDays\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/settlement-date\n  method: post\n  operationId: answerSettlementDate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settlement-conventions\n  method: get\n  operationId: settlementConventions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /label-rules\n  method: get\n  operationId: labelRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers/income-tax\n  method: post\n  operationId: answerIncomeTax\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/statutory-interest\n  method: post\n  operationId: answerStatutoryInterest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/employment-cost\n  method: post\n  operationId: answerEmploymentCost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vat/determine\n\
  \  method: post\n  operationId: determineCrossBorderVat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/free\n  method: post\n  operationId: requestFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/free/reissue\n  method: post\n  operationId: reissueFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/keys/free/verify\n  method: post\n  operationId: verifyFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/balance\n  method: get\n  operationId: keyBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: post\n  operationId: registerAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/cost-hire\n  method: post\n  operationId: jobCostHire\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/charge-sale\n  method: post\n  operationId: jobChargeSale\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/charge-sale/certified\n  method: post\n  operationId: jobChargeSaleCertified\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/invoice-payable\n  method: post\n  operationId: jobInvoicePayable\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/evidence-pack\n  method: post\n  operationId: jobEvidencePack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/hire-compare\n  method: post\n  operationId: jobHireCompare\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/hire-compare/multi\n  method: post\n  operationId: jobHireCompareMulti\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/next-filings\n  method: post\n  operationId: jobNextFilings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/invoice-check\n  method:\
  \ post\n  operationId: jobInvoiceCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/usaref-dev/agentic-access/usaref-dev-agentic-access.yml
summary_line: 44 operations · 21 acting
tags:
- Government
- Reference Data
- North America
---
