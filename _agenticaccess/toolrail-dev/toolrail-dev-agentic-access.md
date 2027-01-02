---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 31
api_specs:
- filename: toolrail-dev-alertas-api-openapi.yml
  format: yaml
  label: Toolrail Alertas API
  slug: toolrail-dev-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-alertas-api-openapi.yml
- filename: toolrail-dev-ar-api-openapi.yml
  format: yaml
  label: Toolrail Ar API
  slug: toolrail-dev-ar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-ar-api-openapi.yml
- filename: toolrail-dev-br-api-openapi.yml
  format: yaml
  label: Toolrail Br API
  slug: toolrail-dev-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-br-api-openapi.yml
- filename: toolrail-dev-cl-api-openapi.yml
  format: yaml
  label: Toolrail Cl API
  slug: toolrail-dev-cl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-cl-api-openapi.yml
- filename: toolrail-dev-co-api-openapi.yml
  format: yaml
  label: Toolrail Co API
  slug: toolrail-dev-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-co-api-openapi.yml
- filename: toolrail-dev-days-api-openapi.yml
  format: yaml
  label: Toolrail Days API
  slug: toolrail-dev-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-days-api-openapi.yml
- filename: toolrail-dev-fx-api-openapi.yml
  format: yaml
  label: Toolrail Fx API
  slug: toolrail-dev-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-fx-api-openapi.yml
- filename: toolrail-dev-guia-api-openapi.yml
  format: yaml
  label: Toolrail Guia API
  slug: toolrail-dev-guia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-guia-api-openapi.yml
- filename: toolrail-dev-historial-api-openapi.yml
  format: yaml
  label: Toolrail Historial API
  slug: toolrail-dev-historial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-historial-api-openapi.yml
- filename: toolrail-dev-latam-api-openapi.yml
  format: yaml
  label: Toolrail Latam API
  slug: toolrail-dev-latam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-latam-api-openapi.yml
- filename: toolrail-dev-mx-api-openapi.yml
  format: yaml
  label: Toolrail Mx API
  slug: toolrail-dev-mx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-mx-api-openapi.yml
- filename: toolrail-dev-pdf-api-openapi.yml
  format: yaml
  label: Toolrail PDF API
  slug: toolrail-dev-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-pdf-api-openapi.yml
- filename: toolrail-dev-pe-api-openapi.yml
  format: yaml
  label: Toolrail Pe API
  slug: toolrail-dev-pe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-pe-api-openapi.yml
- filename: toolrail-dev-qr-api-openapi.yml
  format: yaml
  label: Toolrail Qr API
  slug: toolrail-dev-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-qr-api-openapi.yml
- filename: toolrail-dev-validate-api-openapi.yml
  format: yaml
  label: Toolrail Validate API
  slug: toolrail-dev-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-validate-api-openapi.yml
- filename: toolrail-dev-vat-api-openapi.yml
  format: yaml
  label: Toolrail Vat API
  slug: toolrail-dev-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolrail-dev/openapi/toolrail-dev-vat-api-openapi.yml
consequence_counts:
  physical: 1
  read: 31
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Toolrail Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pdf
operation_count: 41
overview: 'Toolrail exposes 41 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Toolrail
provider_slug: toolrail-dev
slug: toolrail-dev-agentic-access
source_filename: toolrail-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/toolrail-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 10\n    connected: 31\n  by_consequence:\n    physical: 1\n    read: 31\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /pdf\n  method: post\n  operationId: post_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vat/rates\n  method: get\n  operationId: get_vat_rates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vat/validate\n  method: post\n  operationId: post_vat_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vat/price\n  method: post\n  operationId: post_vat_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fx/convert\n  method: get\n  operationId: get_fx_convert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /fx/rates\n  method: get\n  operationId: get_fx_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /days/holidays\n  method: get\n  operationId: get_days_holidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /days/business-days\n  method: get\n  operationId: get_days_business_days\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validate/iban\n  method: post\n  operationId: post_validate_iban\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /validate/phone\n  method: post\n  operationId: post_validate_phone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate/tax-id\n  method: post\n  operationId: post_validate_tax_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /latam/indexacion\n  method: get\n  operationId: get_latam_indexacion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /latam/dolar-argentina\n  method: get\n  operationId: get_latam_dolar_argentina\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latam/fx\n  method: get\n  operationId: get_latam_fx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latam/iva\n  method: get\n  operationId: get_latam_iva\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latam/unidades-tributarias\n  method: get\n  operationId: get_latam_unidades_tributarias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latam/tasas-politica\n  method: get\n  operationId: get_latam_tasas_politica\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /br/indices\n  method: get\n  operationId: get_br_indices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /br/cep\n  method: get\n  operationId: get_br_cep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /br/cnpj\n  method: get\n  operationId: get_br_cnpj\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ar/indices\n  method: get\n  operationId: get_ar_indices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /co/trm\n  method: get\n  operationId:\
  \ get_co_trm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pe/tipo-cambio\n  method: get\n  operationId: get_pe_tipo_cambio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mx/indicadores\n  method: get\n  operationId: get_mx_indicadores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/reajuste\n  method: get\n  operationId: get_cl_reajuste\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qr\n  method: post\n  operationId: post_qr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cl/indicadores\n  method: get\n  operationId: get_cl_indicadores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/uf\n  method: get\n  operationId: get_cl_uf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/dias-habiles\n  method: get\n  operationId: get_cl_dias_habiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/feriados\n  method: get\n  operationId: get_cl_feriados\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /cl/rut\n  method: post\n  operationId: post_cl_rut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cl/sueldo-liquido\n  method: post\n  operationId: post_cl_sueldo_liquido\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cl/honorarios\n  method: get\n  operationId: get_cl_honorarios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guia/pdf\n  method: get\n  operationId: get_guia_pdf\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/finiquito\n  method: get\n  operationId: get_cl_finiquito\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/costo-empleador\n  method: get\n  operationId: get_cl_costo_empleador\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/tasa-maxima\n  method: get\n  operationId: get_cl_tasa_maxima\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cl/deuda\n  method: get\n  operationId: get_cl_deuda\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ar/alquiler\n  method: get\n  operationId: get_ar_alquiler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /historial\n  method: get\n  operationId: get_historial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alertas\n  method: post\n  operationId: post_alertas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/toolrail-dev/agentic-access/toolrail-dev-agentic-access.yml
summary_line: 41 operations · 10 acting
tags:
- Utility
- Artificial Intelligence
- Payments
- Data
---
