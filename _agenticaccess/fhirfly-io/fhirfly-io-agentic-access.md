---
acting_count: 0
action_class_counts:
  connected: 50
api_specs:
- filename: fhirfly-io-claims-api-openapi.yml
  format: yaml
  label: FHIRfly Claims API
  slug: fhirfly-io-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-claims-api-openapi.yml
- filename: fhirfly-io-connectivity-api-openapi.yml
  format: yaml
  label: FHIRfly Connectivity API
  slug: fhirfly-io-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-connectivity-api-openapi.yml
- filename: fhirfly-io-cvx-api-openapi.yml
  format: yaml
  label: FHIRfly CVX API
  slug: fhirfly-io-cvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-cvx-api-openapi.yml
- filename: fhirfly-io-ddi-api-openapi.yml
  format: yaml
  label: FHIRfly DDI API
  slug: fhirfly-io-ddi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ddi-api-openapi.yml
- filename: fhirfly-io-dm-d-api-openapi.yml
  format: yaml
  label: FHIRfly Dm+d API
  slug: fhirfly-io-dm-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-dm-d-api-openapi.yml
- filename: fhirfly-io-fda-labels-api-openapi.yml
  format: yaml
  label: FHIRfly FDA Labels API
  slug: fhirfly-io-fda-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-fda-labels-api-openapi.yml
- filename: fhirfly-io-hcc-api-openapi.yml
  format: yaml
  label: FHIRfly HCC API
  slug: fhirfly-io-hcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-hcc-api-openapi.yml
- filename: fhirfly-io-icd-10-api-openapi.yml
  format: yaml
  label: FHIRfly ICD 10 API
  slug: fhirfly-io-icd-10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-icd-10-api-openapi.yml
- filename: fhirfly-io-loinc-api-openapi.yml
  format: yaml
  label: FHIRfly LOINC API
  slug: fhirfly-io-loinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-loinc-api-openapi.yml
- filename: fhirfly-io-mvx-api-openapi.yml
  format: yaml
  label: FHIRfly MVX API
  slug: fhirfly-io-mvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-mvx-api-openapi.yml
- filename: fhirfly-io-ndc-api-openapi.yml
  format: yaml
  label: FHIRfly NDC API
  slug: fhirfly-io-ndc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ndc-api-openapi.yml
- filename: fhirfly-io-npi-api-openapi.yml
  format: yaml
  label: FHIRfly NPI API
  slug: fhirfly-io-npi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-npi-api-openapi.yml
- filename: fhirfly-io-opcs-4-api-openapi.yml
  format: yaml
  label: FHIRfly OPCS 4 API
  slug: fhirfly-io-opcs-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-opcs-4-api-openapi.yml
- filename: fhirfly-io-rxnorm-api-openapi.yml
  format: yaml
  label: FHIRfly Rx Norm API
  slug: fhirfly-io-rxnorm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-rxnorm-api-openapi.yml
- filename: fhirfly-io-search-api-openapi.yml
  format: yaml
  label: FHIRfly Search API
  slug: fhirfly-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-search-api-openapi.yml
- filename: fhirfly-io-sma-api-openapi.yml
  format: yaml
  label: FHIRfly SMA API
  slug: fhirfly-io-sma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-sma-api-openapi.yml
- filename: fhirfly-io-snomed-ct-api-openapi.yml
  format: yaml
  label: FHIRfly SNOMED CT API
  slug: fhirfly-io-snomed-ct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-snomed-ct-api-openapi.yml
consequence_counts:
  read: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FHIRfly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'FHIRfly exposes 50 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FHIRfly
provider_slug: fhirfly-io
slug: fhirfly-io-agentic-access
source_filename: fhirfly-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fhirfly-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 50\n  by_consequence:\n    read: 50\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ndc/{code}\n  method: get\n  operationId: getNdc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ndc/_batch\n  method: post\n  operationId: getNdcBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ndc/search\n  method: get\n  operationId: searchNdc\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/npi/{npi}\n  method: get\n  operationId: getNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/npi/_batch\n  method: post\n  operationId: getNpiBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/npi/search\n  method: get\n  operationId: searchNpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/npi/{npi}/connectivity\n  method: get\n  operationId: getNpiConnectivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rxnorm/{rxcui}\n\
  \  method: get\n  operationId: getRxnorm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rxnorm/_batch\n  method: post\n  operationId: getRxnormBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rxnorm/search\n  method: get\n  operationId: searchRxnorm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/loinc/{code}\n  method: get\n  operationId: getLoinc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/loinc/_batch\n  method: post\n  operationId: getLoincBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/loinc/search\n  method: get\n  operationId: searchLoinc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd10/{code}\n  method: get\n  operationId: getIcd10\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd10/_batch\n  method: post\n  operationId: getIcd10Batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd10/search\n  method: get\n  operationId: searchIcd10\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cvx/{code}\n  method: get\n  operationId: getCvx\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cvx/_batch\n  method: post\n  operationId: getCvxBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cvx/search\n  method: get\n  operationId: searchCvx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mvx/{code}\n  method: get\n  operationId: getMvx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mvx/_batch\n  method: post\n  operationId: getMvxBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mvx/search\n  method: get\n  operationId:\
  \ searchMvx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fda-label/{id}\n  method: get\n  operationId: getFdaLabel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fda-label/search\n  method: get\n  operationId: searchFdaLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snomed/{concept_id}\n  method: get\n  operationId: getSnomedConcept\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snomed/_batch\n  method: post\n  operationId: getSnomedBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snomed/{concept_id}/mappings\n  method: get\n  operationId: getSnomedMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snomed/categories\n  method: get\n  operationId: getSnomedCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snomed/search\n  method: get\n  operationId: searchSnomed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hcc/{code}\n  method: get\n  operationId: getHcc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hcc/_batch\n  method: post\n  operationId: getHccBatch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hcc/reverse/{ccNumber}\n  method: get\n  operationId: getHccReverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hcc/search\n  method: get\n  operationId: searchHcc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opcs4/{code}\n  method: get\n  operationId: getOpcs4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opcs4/_batch\n  method: post\n  operationId: getOpcs4Batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/opcs4/search\n  method: get\n  operationId: searchOpcs4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dmd/{code}\n  method: get\n  operationId: getDmd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dmd/_batch\n  method: post\n  operationId: getDmdBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dmd/search\n  method: get\n  operationId: searchDmd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sma/states\n  method: get\n  operationId: listSmaStates\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sma/states/{state}\n  method: get\n  operationId: getSmaState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sma/stats\n  method: get\n  operationId: getSmaStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ncci/validate\n  method: get\n  operationId: validateNcci\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mue/{hcpcs}\n  method: get\n  operationId: getMue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mue/_batch\n  method: post\n  operationId: getMueBatch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pfs/{hcpcs}\n  method: get\n  operationId: getPfs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pfs/_batch\n  method: post\n  operationId: getPfsBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/check\n  method: get\n  operationId: checkCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ddi/reference/{identifier}\n  method: get\n  operationId: getDdiReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/ddi/reference\n  method: post\n  operationId: getDdiReferenceBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fhirfly-io/agentic-access/fhirfly-io-agentic-access.yml
summary_line: 50 operations
tags:
- Company
- Healthcare
- Clinical Terminology
- Drug Data
- Medical Coding
- FHIR
- MCP
- Reference Data
---
