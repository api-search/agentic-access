---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 25
api_specs:
- filename: osigu-account-receivables-api-openapi.yml
  format: yaml
  label: Osigu Account Receivables API
  slug: osigu-account-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-account-receivables-api-openapi.yml
- filename: osigu-accounts-receivable-api-openapi.yml
  format: yaml
  label: Osigu Accounts Receivable API
  slug: osigu-accounts-receivable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-accounts-receivable-api-openapi.yml
- filename: osigu-arc-api-openapi.yml
  format: yaml
  label: Osigu Arc API
  slug: osigu-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-arc-api-openapi.yml
- filename: osigu-cashout-requests-api-openapi.yml
  format: yaml
  label: Osigu Cashout Requests API
  slug: osigu-cashout-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-cashout-requests-api-openapi.yml
- filename: osigu-charges-api-openapi.yml
  format: yaml
  label: Osigu Charges API
  slug: osigu-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-charges-api-openapi.yml
- filename: osigu-claims-api-openapi.yml
  format: yaml
  label: Osigu Claims API
  slug: osigu-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-claims-api-openapi.yml
- filename: osigu-countries-api-openapi.yml
  format: yaml
  label: Osigu Countries API
  slug: osigu-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-countries-api-openapi.yml
- filename: osigu-documents-api-openapi.yml
  format: yaml
  label: Osigu Documents API
  slug: osigu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-documents-api-openapi.yml
- filename: osigu-drugs-interactions-api-openapi.yml
  format: yaml
  label: Osigu Drugs Interactions API
  slug: osigu-drugs-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-drugs-interactions-api-openapi.yml
- filename: osigu-ehr-api-openapi.yml
  format: yaml
  label: Osigu Ehr API
  slug: osigu-ehr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-ehr-api-openapi.yml
- filename: osigu-oauth-api-openapi.yml
  format: yaml
  label: Osigu OAuth API
  slug: osigu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-oauth-api-openapi.yml
- filename: osigu-providers-api-openapi.yml
  format: yaml
  label: Osigu Providers API
  slug: osigu-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-providers-api-openapi.yml
- filename: osigu-registration-requests-api-openapi.yml
  format: yaml
  label: Osigu Registration Requests API
  slug: osigu-registration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-registration-requests-api-openapi.yml
- filename: osigu-settlements-api-openapi.yml
  format: yaml
  label: Osigu Settlements API
  slug: osigu-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-settlements-api-openapi.yml
- filename: osigu-sponsors-api-openapi.yml
  format: yaml
  label: Osigu Sponsors API
  slug: osigu-sponsors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-sponsors-api-openapi.yml
- filename: osigu-support-files-api-openapi.yml
  format: yaml
  label: Osigu Support Files API
  slug: osigu-support-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-support-files-api-openapi.yml
consequence_counts:
  physical: 5
  read: 25
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Osigu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /arc/v1/authorizations/{AuthorizationId}/payment-type
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/account-receivables
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/accounts-receivable/{account_receivable_invoice_id}/additional-info
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/accounts-receivable/{account_receivable_invoice_id}/additional-info/file
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/charges/{chargeCode}
operation_count: 46
overview: 'Osigu exposes 46 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 16 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Osigu
provider_slug: osigu
slug: osigu-agentic-access
source_filename: osigu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/osigu-autorizaciones-api-openapi.yml, openapi/osigu-beneficiary-lookup-api-openapi.yml,\n  openapi/osigu-dispensaci-n-api-openapi.yml, openapi/osigu-gen-rico-api-openapi.yml, openapi/osigu-medical-catalogs-api-openapi.yml,\n  openapi/osigu-payer-api-openapi.yml, openapi/osigu-payments-api-openapi.yml, openapi/osigu-pre-authorizations-api-openapi.yml,\n  openapi/osigu-proveedores-api-openapi.yml, openapi/osigu-radicaciones-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 25\n    acting: 21\n  by_consequence:\n    read: 25\n    write: 16\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/providers/{provider_slug}/authorizacions\n\
  \  method: get\n  operationId: listado-de-autorizaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{provider_slug}/outpatient-care-claim/{claim_id}\n  method: get\n  operationId: obtener-un-reclamo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{provider_slug}/outpatient-care-claim/{claim_id}/complete\n  method: post\n  operationId: completar-reclamo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sponsors/{sponsor_slug}/forms\n  method: get\n  operationId: formularios\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/files\n  method: post\n  operationId: adjuntando-archivos-a-dispensacion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{code}\n  method: get\n  operationId: obteniendo-recetas-y-pre-autorizaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arc/v1/authorizations/{AuthorizationId}/payment-type\n  method: put\n  operationId: modificacion-de-canje-de-autorizacion\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ehr/v1/patients/bulk\n  method: post\n  operationId: ehr-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ehr/v1/patients/bulk/{id}\n  method: get\n  operationId: ehr-consulta-de-proceso-de-carga-de-pacientes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ehr/v1/patients/temporal-id\n  method: post\n  operationId: ehr-identificador-de-paciente\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ehr/v1/prescriptions\n  method: get\n  operationId: recetas-emitidas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ehr/v1/prescriptions/{id}/documents/{code}\n  method: get\n  operationId: obtener-documentos-de-una-receta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/charges/{chargeCode}\n  method: delete\n  operationId: 6-eliminar-un-cargo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token?grant_type=client_credentials\n  method: post\n  operationId: client-credentials-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/{provider_slug}/products\n  method: post\n  operationId: submit-a-provider-product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/{provider_slug}/products/{id}\n  method: delete\n  operationId: submit-a-removal-prov\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/support-files/upload\n  method: post\n  operationId: 5-cargar-documento-de-soporte-a-cargos-ingresos-o-cuenta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/interactions\n  method: get\n  operationId: getProductInteractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/interactions\n  method: post\n  operationId: getATCProductInteractionsChatGPT\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/interactions-cache\n  method: get\n  operationId: getCachedProductInteractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/interactions-cache\n  method: post\n  operationId: getATCProductInteractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/claims\n  method: post\n  operationId: getting-started-with-your-api-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account-receivables\n\
  \  method: post\n  operationId: register-invoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account-receivables\n  method: get\n  operationId: list-invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-receivables/{account_receivable_invoice_id}\n  method: get\n  operationId: retrieve-an-invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts-receivable/{account_receivable_invoice_id}/additional-info\n  method: post\n  operationId: submitting-additional-data-information\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts-receivable/{account_receivable_invoice_id}/additional-info/file\n  method: post\n  operationId: submitting-additional-file-information\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashout-requests\n  method: get\n  operationId: list-cashout-requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashout-requests/{cashout_request_id}\n  method: get\n  operationId: retrive-a-cashout-request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashout-requests/{cashout_request_id}/invoices\n  method: get\n  operationId: retrieve-invoices-included\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arc/v1/authorization-requests/\n  method: post\n  operationId: solicitud-de-autorizaciones\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /arc/v1/authorization-requests/{authorization_request_id}\n\
  \  method: get\n  operationId: obtener-preautorizaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arc/v1/authorization-requests/{authorization_request_id}/complete\n  method: post\n  operationId: completar-preautorizaciones\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /arc/v1/authorization-requests/{authorization_request_id}/files\n  method: post\n  operationId: agregar-archivos-a-preautorizaciones\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /arc/v1/authorizations/{authorization_id}/document-policy\n  method: get\n  operationId: obteniendo-la-politica-de-documentos-de-soporte-para-una-autorizacion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{provider_slug}/sponsors\n  method: get\n  operationId: afiliaciones-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/countries/{country_code}/states\n  method: get\n  operationId: estados\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/countries/{country_code}/states/{state_code}/cities\n  method: get\n  operationId: ciudades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/countries/{country_code}/states/{state_code}/cities/{city_code}/subdivisions\n  method: get\n  operationId: subdivisiones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/registration-requests\n  method: post\n  operationId: solicitud-de-registro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/registration-requests/{registration_request_id}/documents\n  method: post\n  operationId: documentos-de-soporte\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/settlements\n  method: get\n  operationId: solicitud-de-radicaciones-registradas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/settlements/pending-authorizations\n  method: get\n  operationId: obtener-autorizaciones-pendientes-de-radicar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/settlements/{settlement_id}/claims\n  method: post\n  operationId: agregando-canjes-a-radicaciones\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v3/settlements/{settlement_id}/claims\n  method: delete\n  operationId: eliminado-canjes-de-una-radicaciones\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/settlements/{settlement_id}/transactions\n  method: get\n  operationId: transacciones-por-radicacion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/osigu/agentic-access/osigu-agentic-access.yml
summary_line: 46 operations · 21 acting
tags:
- Company
- Healthcare
- Artificial Intelligence
- Revenue Cycle
- Claims Management
---
