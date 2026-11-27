---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 64
api_specs:
- filename: tensorust-com-crates-api-openapi.yml
  format: yaml
  label: Tensorust LLC Crates API
  slug: tensorust-com-crates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-crates-api-openapi.yml
- filename: tensorust-com-data-api-openapi.yml
  format: yaml
  label: Tensorust LLC Data API
  slug: tensorust-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-data-api-openapi.yml
- filename: tensorust-com-datasets-api-openapi.yml
  format: yaml
  label: Tensorust LLC Datasets API
  slug: tensorust-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-datasets-api-openapi.yml
- filename: tensorust-com-healthcare-api-openapi.yml
  format: yaml
  label: Tensorust LLC Healthcare API
  slug: tensorust-com-healthcare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-healthcare-api-openapi.yml
- filename: tensorust-com-history-api-openapi.yml
  format: yaml
  label: Tensorust LLC History API
  slug: tensorust-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-history-api-openapi.yml
- filename: tensorust-com-llm-api-openapi.yml
  format: yaml
  label: Tensorust LLC Llm API
  slug: tensorust-com-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-llm-api-openapi.yml
- filename: tensorust-com-manual-api-openapi.yml
  format: yaml
  label: Tensorust LLC Manual API
  slug: tensorust-com-manual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-manual-api-openapi.yml
- filename: tensorust-com-ontology-api-openapi.yml
  format: yaml
  label: Tensorust LLC Ontology API
  slug: tensorust-com-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-ontology-api-openapi.yml
- filename: tensorust-com-openapi-json-api-openapi.yml
  format: yaml
  label: Tensorust LLC Openapi.json API
  slug: tensorust-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-openapi-json-api-openapi.yml
- filename: tensorust-com-private-credit-api-openapi.yml
  format: yaml
  label: Tensorust LLC Private Credit API
  slug: tensorust-com-private-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-private-credit-api-openapi.yml
- filename: tensorust-com-property-api-openapi.yml
  format: yaml
  label: Tensorust LLC Property API
  slug: tensorust-com-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-property-api-openapi.yml
- filename: tensorust-com-records-api-openapi.yml
  format: yaml
  label: Tensorust LLC Records API
  slug: tensorust-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-records-api-openapi.yml
- filename: tensorust-com-reports-api-openapi.yml
  format: yaml
  label: Tensorust LLC Reports API
  slug: tensorust-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-reports-api-openapi.yml
- filename: tensorust-com-research-api-openapi.yml
  format: yaml
  label: Tensorust LLC Research API
  slug: tensorust-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-research-api-openapi.yml
- filename: tensorust-com-research-exposure-api-openapi.yml
  format: yaml
  label: Tensorust LLC Research Exposure API
  slug: tensorust-com-research-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-research-exposure-api-openapi.yml
- filename: tensorust-com-restricted-vendors-api-openapi.yml
  format: yaml
  label: Tensorust LLC Restricted Vendors API
  slug: tensorust-com-restricted-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-restricted-vendors-api-openapi.yml
- filename: tensorust-com-search-api-openapi.yml
  format: yaml
  label: Tensorust LLC Search API
  slug: tensorust-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-search-api-openapi.yml
- filename: tensorust-com-tools-api-openapi.yml
  format: yaml
  label: Tensorust LLC Tools API
  slug: tensorust-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorust-com/openapi/tensorust-com-tools-api-openapi.yml
consequence_counts:
  physical: 3
  read: 64
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tensorust LLC Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/screen-purchases
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /investigations/{tier}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wll/match-1099da
operation_count: 69
overview: 'Tensorust LLC exposes 69 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 2 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tensorust LLC
provider_slug: tensorust-com
slug: tensorust-com-agentic-access
source_filename: tensorust-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/api_tensorust_com.json, openapi/shop_tensorust_com.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    connected: 64\n    acting: 5\n  by_consequence:\n    read: 64\n    write: 2\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crates\n  method: get\n  operationId: listCrates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crates/compare\n\
  \  method: get\n  operationId: compareCrates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crates/{name}\n  method: get\n  operationId: getCrate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/models/{model}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/cheapest\n  method: get\n  operationId: cheapestModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /llm/changes\n  method: get\n  operationId: priceChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manual\n  method: get\n  operationId: manualIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manual/{slug}\n  method: get\n  operationId: getManualPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /money\n  method: get\n  operationId: moneySize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{tool}\n  method: get\n  operationId: runToolGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{tool}\n  method: post\n  operationId: runTool\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gpu\n  method: get\n  operationId: gpuPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gpu/{gpu}\n  method: get\n  operationId: gpuPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: serviceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/{service}\n  method: get\n  operationId: oneServiceStatus\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investigations\n  method: get\n  operationId: investigationTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investigations/{tier}\n  method: post\n  operationId: orderInvestigation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wll\n  method: get\n  operationId: walletLotLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wll/exposure/{chain}/{address}\n  method: get\n  operationId:\
  \ transferInExposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wll/lots/{chain}/{address}\n  method: get\n  operationId: walletLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wll/match-1099da\n  method: post\n  operationId: match1099da\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /findings\n  method: get\n  operationId: findingsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /research\n  method: get\n  operationId: researchSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/events\n  method: get\n  operationId: researchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /findings/{slug}\n  method: get\n  operationId: findingPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/pack\n  method: get\n  operationId: findingPackQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: historyIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/crates/{name}\n  method: get\n  operationId: crateHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/llm\n  method: get\n  operationId: llmHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/llm/{model}\n  method: get\n  operationId: llmModelHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/gpu\n  method: get\n  operationId: gpuHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/gpu/{gpu}\n  method: get\n  operationId: gpuOneHistory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/uptime\n  method: get\n  operationId: uptimeHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/uptime/{service}\n  method: get\n  operationId: uptimeOneHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/crates\n  method: get\n  operationId: cratesBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit/cargo-lock\n  method: post\n  operationId: auditCargoLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crates/{name}/check\n  method: get\n  operationId: crateCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advisories/{name}/{version}\n  method: get\n  operationId: advisoryCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gpu/{gpu}/cheapest\n  method: get\n  operationId: gpuCheapest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/compare\n  method: get\n  operationId: compareModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /articles/search\n  method: get\n  operationId: articleSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{slug}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screen-vendor\n  method: get\n  operationId: screenVendor\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screen-purchases\n  method: post\n  operationId: screenPurchases\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/organization\n  method: get\n  operationId: lookupOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lender-marks\n  method: get\n  operationId: lenderMarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contractor-credit\n  method:\
  \ get\n  operationId: contractorCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ontology/search\n  method: get\n  operationId: searchOntology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ontology/object\n  method: get\n  operationId: getObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/exposure\n  method: get\n  operationId: researchExposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/owner\n  method: get\n  operationId: whoOwnsHome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credit/marks\n  method: get\n  operationId: lenderMarksSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contractor-credit\n  method: get\n  operationId: contractorCreditPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/idr/scorecard\n  method: get\n  operationId: idrScorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ontology/full\n  method: get\n  operationId: ontologyFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ontology/rule\n  method: get\n  operationId:\
  \ ontologyRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/idr/offer\n  method: get\n  operationId: idrOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/idr/entity-pick\n  method: get\n  operationId: idrEntityPick\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contractor-credit/full\n  method: get\n  operationId: contractorCreditFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{slug}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tensorust-com/agentic-access/tensorust-com-agentic-access.yml
summary_line: 69 operations · 5 acting
tags:
- Data
- Datasets
- Money Recovery
- Compliance
- AI Pricing
- Rust Crates
---
