---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 11
api_specs:
- filename: kpmg-locations-api-openapi.yml
  format: yaml
  label: KPMG Locations API
  slug: kpmg-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-locations-api-openapi.yml
- filename: kpmg-organizations-api-openapi.yml
  format: yaml
  label: KPMG Organizations API
  slug: kpmg-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-organizations-api-openapi.yml
- filename: kpmg-producttemplates-api-openapi.yml
  format: yaml
  label: KPMG Product Templates API
  slug: kpmg-producttemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-producttemplates-api-openapi.yml
- filename: kpmg-token-api-openapi.yml
  format: yaml
  label: KPMG Token API
  slug: kpmg-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-token-api-openapi.yml
consequence_counts:
  read: 11
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KPMG Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'KPMG exposes 28 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KPMG
provider_slug: kpmg
slug: kpmg-agentic-access
source_filename: kpmg-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kpmg-locations-api-openapi.yml, openapi/kpmg-organizations-api-openapi.yml,\n  openapi/kpmg-producttemplates-api-openapi.yml, openapi/kpmg-token-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 17\n    connected: 11\n  by_consequence:\n    write: 17\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /cr/client-api/v1/locations\n  method: post\n  operationId: postCrClientApiV1Locations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /cr/client-api/v1/locations\n  method: get\n  operationId: getCrClientApiV1Locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/locations/{clientId}\n  method: patch\n  operationId: patchCrClientApiV1LocationsByClientId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/locations/{id}\n  method: get\n  operationId: getCrClientApiV1LocationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/locations/{id}/images\n  method: post\n  operationId:\
  \ postCrClientApiV1LocationsByIdImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/images/locations/{id}/{imageId}\n  method: get\n  operationId: getCrClientApiV1ImagesLocationsByIdByImageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/locations/{id}/images/{imageId}\n  method: delete\n  operationId: deleteCrClientApiV1LocationsByIdImagesByImageId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /cr/client-api/v1/locations/{id}/archive\n  method: put\n  operationId: putCrClientApiV1LocationsByIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/locations/{id}/unarchive\n  method: put\n  operationId: putCrClientApiV1LocationsByIdUnarchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/organizations/{id}\n  method: get\n  operationId: getCrClientApiV1OrganizationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/organizations\n  method: get\n  operationId: getCrClientApiV1Organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/organizations\n  method: post\n  operationId: postCrClientApiV1Organizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/organizations/{clientId}\n  method: patch\n  operationId: patchCrClientApiV1OrganizationsByClientId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/organizations/{clientId}/images\n  method: put\n  operationId: putCrClientApiV1OrganizationsByClientIdImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/organizations/images/{imageId}\n  method: get\n  operationId: getCrClientApiV1OrganizationsImagesByImageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/product-templates\n  method: post\n  operationId: postCrClientApiV1ProductTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates\n  method: get\n  operationId: getCrClientApiV1ProductTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/product-templates/{clientId}\n  method: patch\n  operationId: patchCrClientApiV1ProductTemplatesByClientId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/{clientId}\n  method: get\n  operationId: getCrClientApiV1ProductTemplatesByClientId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/product-templates/{id}/images\n  method: post\n  operationId: postCrClientApiV1ProductTemplatesByIdImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/{id}/images\n  method: put\n  operationId: putCrClientApiV1ProductTemplatesByIdImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/{id}/images/{imageId}\n  method:\
  \ get\n  operationId: getCrClientApiV1ProductTemplatesByIdImagesByImageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/product-templates/{id}/images/{imageId}\n  method: delete\n  operationId: deleteCrClientApiV1ProductTemplatesByIdImagesByImageId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/{id}/archive\n  method: put\n  operationId: putCrClientApiV1ProductTemplatesByIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/{id}/unarchive\n  method: put\n  operationId: putCrClientApiV1ProductTemplatesByIdUnarchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cr/client-api/v1/product-templates/reference-data\n  method: get\n  operationId: getCrClientApiV1ProductTemplatesReferenceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/product-templates/gs1-reference-data\n  method: get\n  operationId: getCrClientApiV1ProductTemplatesGs1ReferenceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /cr/client-api/v1/token\n  method: post\n  operationId: postCrClientApiV1Token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kpmg/agentic-access/kpmg-agentic-access.yml
summary_line: 28 operations · 17 acting
tags:
- Consulting
- Audit
- Tax
- Legal
- Professional Services
- Big Four
- Advisory
- Artificial Intelligence
- Trusted AI
- ESG
- Sustainability
- Risk Management
- Regulations
- Cybersecurity
- Strategy
- Technology
- Workforce
- Research
- Insights
- Industry Analysis
- Transformation
- Pillar Two
- Waste Tracking
---
