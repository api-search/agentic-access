---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 24
api_specs:
- filename: tlaloc-sh-cep-api-openapi.yml
  format: yaml
  label: Tlaloc CEP API
  slug: tlaloc-sh-cep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cep-api-openapi.yml
- filename: tlaloc-sh-cfdi-api-openapi.yml
  format: yaml
  label: Tlaloc CFDI API
  slug: tlaloc-sh-cfdi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-cfdi-api-openapi.yml
- filename: tlaloc-sh-curp-api-openapi.yml
  format: yaml
  label: Tlaloc CURP API
  slug: tlaloc-sh-curp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-curp-api-openapi.yml
- filename: tlaloc-sh-dof-api-openapi.yml
  format: yaml
  label: Tlaloc DOF API
  slug: tlaloc-sh-dof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-dof-api-openapi.yml
- filename: tlaloc-sh-geo-api-openapi.yml
  format: yaml
  label: Tlaloc Geo API
  slug: tlaloc-sh-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-geo-api-openapi.yml
- filename: tlaloc-sh-healthz-api-openapi.yml
  format: yaml
  label: Tlaloc Healthz API
  slug: tlaloc-sh-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-healthz-api-openapi.yml
- filename: tlaloc-sh-mexico-api-api-openapi.yml
  format: yaml
  label: Tlaloc Mexico API
  slug: tlaloc-sh-mexico-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-mexico-api-api-openapi.yml
- filename: tlaloc-sh-phone-numbers-api-openapi.yml
  format: yaml
  label: Tlaloc Phone Numbers API
  slug: tlaloc-sh-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-phone-numbers-api-openapi.yml
- filename: tlaloc-sh-readyz-api-openapi.yml
  format: yaml
  label: Tlaloc Readyz API
  slug: tlaloc-sh-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-readyz-api-openapi.yml
- filename: tlaloc-sh-rfc-api-openapi.yml
  format: yaml
  label: Tlaloc RFC API
  slug: tlaloc-sh-rfc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-rfc-api-openapi.yml
- filename: tlaloc-sh-zip-codes-api-openapi.yml
  format: yaml
  label: Tlaloc ZIP Codes API
  slug: tlaloc-sh-zip-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlaloc-sh/openapi/tlaloc-sh-zip-codes-api-openapi.yml
consequence_counts:
  read: 24
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tlaloc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Tlaloc exposes 28 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tlaloc
provider_slug: tlaloc-sh
slug: tlaloc-sh-agentic-access
source_filename: tlaloc-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tlaloc-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 24\n    acting: 4\n  by_consequence:\n    read: 24\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cfdi/query\n  method: post\n  operationId: query_v1_cfdi_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cfdi/query/{request_id}\n  method: get\n  operationId: query_status_v1_cfdi_query__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/cfdi/status/{uuid}\n  method: get\n  operationId: cfdi_status_sync_v1_cfdi_status__uuid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/curp/batch\n  method: post\n  operationId: create_curp_batch_v1_curp_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/curp/batch/{batch_id}\n  method: get\n  operationId: get_curp_batch_v1_curp_batch__batch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/curp/batch/{batch_id}\n  method: delete\n  operationId: delete_curp_batch_v1_curp_batch__batch_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/curp/batch/{batch_id}/items\n  method: get\n  operationId: list_curp_batch_items_v1_curp_batch__batch_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_check_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_check_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zip\n  method: get\n  operationId: get_zip_code_v1_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone\n  method: get\n  operationId: get_phone_number_v1_phone_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/curp\n  method: get\n  operationId: get_curp_data_v1_curp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rfc\n  method: get\n  operationId: validate_rfc_v1_rfc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cep\n  method: get\n  operationId: download_cep_v1_cep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cep_query\n  method: get\n  operationId: query_cep_v1_cep_query_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cep/instituciones\n  method: get\n  operationId: get_instituciones_v1_cep_instituciones_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dof/search\n  method: get\n  operationId: dof_search_v1_dof_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/dof/search/deep\n  method: get\n  operationId: dof_search_deep_v1_dof_search_deep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dof/entities\n  method: get\n  operationId: dof_entities_v1_dof_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dof/entities/units\n  method: get\n  operationId: dof_entities_units_v1_dof_entities_units_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dof/units/{unit_id}\n  method: get\n  operationId: dof_unit_v1_dof_units__unit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dof/ejemplares/{ejemplar_id}\n\
  \  method: get\n  operationId: dof_ejemplar_v1_dof_ejemplares__ejemplar_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/geocode\n  method: get\n  operationId: geo_geocode_v1_geo_geocode_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/geocode\n  method: post\n  operationId: geo_geocode_structured_v1_geo_geocode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/geo/reverse\n  method: get\n  operationId: geo_reverse_v1_geo_reverse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/zip\n  method: get\n  operationId: geo_zip_v1_geo_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/batch\n  method: post\n  operationId: geo_batch_v1_geo_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tlaloc-sh/agentic-access/tlaloc-sh-agentic-access.yml
summary_line: 28 operations · 4 acting
tags:
- Company
- Data Validation
- Mexico
- Payments
- Services
---
