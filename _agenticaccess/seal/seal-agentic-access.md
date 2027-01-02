---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: seal-eu-uk-gmp-api-openapi.yml
  format: yaml
  label: Seal Eu Uk Gmp API
  slug: seal-eu-uk-gmp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-eu-uk-gmp-api-openapi.yml
- filename: seal-fda-crl-api-openapi.yml
  format: yaml
  label: Seal Fda Crl API
  slug: seal-fda-crl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-fda-crl-api-openapi.yml
- filename: seal-fda-dmf-api-openapi.yml
  format: yaml
  label: Seal Fda Dmf API
  slug: seal-fda-dmf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-fda-dmf-api-openapi.yml
- filename: seal-gxp-api-openapi.yml
  format: yaml
  label: Seal Gxp API
  slug: seal-gxp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-gxp-api-openapi.yml
- filename: seal-md-api-openapi.yml
  format: yaml
  label: Seal Md API
  slug: seal-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-md-api-openapi.yml
- filename: seal-openfda-510k-api-openapi.yml
  format: yaml
  label: Seal Openfda 510k API
  slug: seal-openfda-510k-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-510k-api-openapi.yml
- filename: seal-openfda-api-openapi.yml
  format: yaml
  label: Seal Openfda API
  slug: seal-openfda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-api-openapi.yml
- filename: seal-openfda-device-class-api-openapi.yml
  format: yaml
  label: Seal Openfda Device Class API
  slug: seal-openfda-device-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-device-class-api-openapi.yml
- filename: seal-openfda-establishments-api-openapi.yml
  format: yaml
  label: Seal Openfda Establishments API
  slug: seal-openfda-establishments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-establishments-api-openapi.yml
- filename: seal-openfda-maude-api-openapi.yml
  format: yaml
  label: Seal Openfda Maude API
  slug: seal-openfda-maude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-maude-api-openapi.yml
- filename: seal-openfda-pma-api-openapi.yml
  format: yaml
  label: Seal Openfda Pma API
  slug: seal-openfda-pma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-pma-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Seal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Seal exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Seal
provider_slug: seal
slug: seal-agentic-access
source_filename: seal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/seal-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/gxp\n  method: get\n  operationId: querySealGxpData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/md\n  method: get\n  operationId: getPageAsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda\n  method: get\n  operationId: lookupOpenFdaSupplierRecalls\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda-510k\n  method: get\n  operationId: lookupOpenFda510kPredicates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda-device-class\n  method: get\n  operationId: lookupOpenFdaDeviceClassification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda-pma\n  method: get\n  operationId: searchOpenFdaPmaApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda-maude\n  method: get\n  operationId: searchOpenFdaMaudeEvents\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openfda-establishments\n  method: get\n  operationId: searchOpenFdaEstablishments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fda-dmf\n  method: get\n  operationId: searchFdaDrugMasterFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fda-crl\n  method: get\n  operationId: searchFdaCompleteResponseLetters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eu-uk-gmp\n  method: get\n  operationId: searchEuUkGmpInspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/seal/agentic-access/seal-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- GxP
- Life Sciences
- Quality Management
- Regulatory Compliance
- FDA
- Pharmaceuticals
- Medical Devices
- MCP
- Artificial Intelligence
---
