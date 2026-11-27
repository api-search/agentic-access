---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 28
api_specs:
- filename: obraaberta-com-br-construtoras-api-openapi.yml
  format: yaml
  label: ObraAberta Construtoras API
  slug: obraaberta-com-br-construtoras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-construtoras-api-openapi.yml
- filename: obraaberta-com-br-dados-api-openapi.yml
  format: yaml
  label: ObraAberta Dados API
  slug: obraaberta-com-br-dados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-dados-api-openapi.yml
- filename: obraaberta-com-br-metabuscador-api-openapi.yml
  format: yaml
  label: ObraAberta Metabuscador API
  slug: obraaberta-com-br-metabuscador-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-metabuscador-api-openapi.yml
- filename: obraaberta-com-br-partner-api-api-openapi.yml
  format: yaml
  label: ObraAberta Partner API
  slug: obraaberta-com-br-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-partner-api-api-openapi.yml
- filename: obraaberta-com-br-projetos-api-openapi.yml
  format: yaml
  label: ObraAberta Projetos API
  slug: obraaberta-com-br-projetos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-projetos-api-openapi.yml
- filename: obraaberta-com-br-sistema-api-openapi.yml
  format: yaml
  label: ObraAberta Sistema API
  slug: obraaberta-com-br-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-sistema-api-openapi.yml
- filename: obraaberta-com-br-transpar-ncia-condominial-api-openapi.yml
  format: yaml
  label: ObraAberta Transparência condominial API
  slug: obraaberta-com-br-transpar-ncia-condominial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-transpar-ncia-condominial-api-openapi.yml
consequence_counts:
  read: 28
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ObraAberta Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'ObraAberta exposes 38 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ObraAberta
provider_slug: obraaberta-com-br
slug: obraaberta-com-br-agentic-access
source_filename: obraaberta-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/obraaberta-com-br-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 28\n    acting: 10\n  by_consequence:\n    read: 28\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/search\n  method: get\n  operationId: searchProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/by-city/{city}\n  method: get\n  operationId: projectsByCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/by-state/{state}\n  method: get\n  operationId: projectsByState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /projects/by-region\n  method: get\n  operationId: projectsByRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/timeline\n  method: get\n  operationId: projectTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/ratings\n  method: get\n  operationId: projectRatings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/nearby-services\n  method: get\n  operationId: projectNearbyServices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/enrich\n  method: post\n  operationId: enrichProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /builders\n  method: get\n  operationId: listBuilders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /builders/{id}\n  method: get\n  operationId: getBuilder\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /builders/{id}/projects\n  method: get\n  operationId: builderProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /builders/{id}/reputation\n  method: get\n  operationId: builderReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/offers\n  method: get\n  operationId: searchMarketplaceOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/integrations\n  method: post\n  operationId: createMarketplaceIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/catalog\n  method: post\n  operationId: ingestMarketplaceCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/offers/{id}/click\n  method: post\n  operationId: registerMarketplaceOfferClick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/reports\n  method: get\n  operationId: marketplaceReports\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliate/postbacks\n  method: post\n  operationId: affiliatePostback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/partner-apps\n  method: post\n  operationId: createPartnerSandboxApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/oauth/token\n  method: post\n  operationId: partnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/program\n  method: get\n  operationId: partnerProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/terms/current\n  method: get\n  operationId: partnerTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/catalog/products:validate\n  method: post\n  operationId: partnerValidateProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalog:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/catalog/products:batchUpsert\n  method: post\n  operationId: partnerBatchUpsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalog:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/catalog/products/{merchant_product_id}\n  method: get\n  operationId: partnerGetProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/catalog/products/{merchant_product_id}\n  method: delete\n  operationId: partnerDeleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - catalog:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/catalog/ingestions/{ingestion_run_id}\n  method: get\n  operationId: partnerGetIngestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/catalog/errors\n  method: get\n  operationId: partnerGetErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - catalog:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /condominiums/{slug}/transparency\n  method: get\n  operationId: condominiumTransparency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /condominiums/{slug}/contracts\n\
  \  method: get\n  operationId: condominiumContractsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/mcmv\n  method: get\n  operationId: mcmvData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/public-sources\n  method: get\n  operationId: publicSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/obraaberta-com-br/agentic-access/obraaberta-com-br-agentic-access.yml
summary_line: 38 operations · 10 acting
tags:
- Construction
- Transparency
- Brazil
- Real Estate
- Public Data
---
