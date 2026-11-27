---
acting_count: 58
action_class_counts:
  acting: 58
  connected: 3
api_specs:
- filename: invoicexml-com-convert-api-openapi.yml
  format: yaml
  label: invoicexml-com Convert API
  slug: invoicexml-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-convert-api-openapi.yml
- filename: invoicexml-com-create-api-openapi.yml
  format: yaml
  label: invoicexml-com Create API
  slug: invoicexml-com-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-create-api-openapi.yml
- filename: invoicexml-com-embed-api-openapi.yml
  format: yaml
  label: invoicexml-com Embed API
  slug: invoicexml-com-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-embed-api-openapi.yml
- filename: invoicexml-com-extract-api-openapi.yml
  format: yaml
  label: invoicexml-com Extract API
  slug: invoicexml-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-extract-api-openapi.yml
- filename: invoicexml-com-home-api-openapi.yml
  format: yaml
  label: invoicexml-com Home API
  slug: invoicexml-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-home-api-openapi.yml
- filename: invoicexml-com-invoicexml-api-api-openapi.yml
  format: yaml
  label: invoicexml-com Invoice Xml.Api API
  slug: invoicexml-com-invoicexml-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-invoicexml-api-api-openapi.yml
- filename: invoicexml-com-me-api-openapi.yml
  format: yaml
  label: invoicexml-com Me API
  slug: invoicexml-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-me-api-openapi.yml
- filename: invoicexml-com-parse-api-openapi.yml
  format: yaml
  label: invoicexml-com Parse API
  slug: invoicexml-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-parse-api-openapi.yml
- filename: invoicexml-com-render-api-openapi.yml
  format: yaml
  label: invoicexml-com Render API
  slug: invoicexml-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-render-api-openapi.yml
- filename: invoicexml-com-transform-api-openapi.yml
  format: yaml
  label: invoicexml-com Transform API
  slug: invoicexml-com-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-transform-api-openapi.yml
- filename: invoicexml-com-validate-api-openapi.yml
  format: yaml
  label: invoicexml-com Validate API
  slug: invoicexml-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicexml-com/openapi/invoicexml-com-validate-api-openapi.yml
consequence_counts:
  physical: 12
  read: 3
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: invoicexml-com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/create/cii/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/create/order-x
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/create/ubl/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/create/xrechnung
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/render/cii/to/pdf
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/render/ubl/to/pdf
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/render/xml/to/pdf
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/render/xrechnung/to/pdf
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transform/to/facturx
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transform/to/zugferd
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/validate/order-x
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/validate/order-x/report
operation_count: 61
overview: 'invoicexml-com exposes 61 API operations that an AI agent could call, of which 58 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 46 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: invoicexml-com
provider_slug: invoicexml-com
slug: invoicexml-com-agentic-access
source_filename: invoicexml-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/invoicexml-com-convert-api-openapi.yml, openapi/invoicexml-com-create-api-openapi.yml,\n  openapi/invoicexml-com-embed-api-openapi.yml, openapi/invoicexml-com-extract-api-openapi.yml,\n  openapi/invoicexml-com-home-api-openapi.yml, openapi/invoicexml-com-invoicexml-api-api-openapi.yml,\n  openapi/invoicexml-com-me-api-openapi.yml, openapi/invoicexml-com-parse-api-openapi.yml, openapi/invoicexml-com-render-api-openapi.yml,\n  openapi/invoicexml-com-transform-api-openapi.yml, openapi/invoicexml-com-validate-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting: 58\n    connected: 3\n  by_consequence:\n    write: 46\n    physical: 12\n    read:\
  \ 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/convert/cii/to/ubl\n  method: post\n  operationId: postV1ConvertCiiToUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/ubl/to/cii\n  method: post\n  operationId: postV1ConvertUblToCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/xrechnung/to/ubl\n  method: post\n  operationId: postV1ConvertXrechnungToUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/xrechnung/to/cii\n  method: post\n  operationId: postV1ConvertXrechnungToCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/ubl/to/xrechnung\n  method: post\n  operationId: postV1ConvertUblToXrechnung\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/cii/to/xrechnung\n  method: post\n  operationId: postV1ConvertCiiToXrechnung\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/facturx/to/ubl\n  method: post\n  operationId: postV1ConvertFacturxToUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/facturx/to/cii\n  method: post\n  operationId: postV1ConvertFacturxToCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/convert/zugferd/to/ubl\n  method: post\n  operationId: postV1ConvertZugferdToUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/zugferd/to/cii\n  method: post\n  operationId: postV1ConvertZugferdToCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/cii/to/facturx\n  method: post\n  operationId: postV1ConvertCiiToFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/cii/to/zugferd\n  method: post\n  operationId: postV1ConvertCiiToZugferd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/ubl/to/facturx\n  method: post\n  operationId: postV1ConvertUblToFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/ubl/to/zugferd\n  method: post\n  operationId: postV1ConvertUblToZugferd\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/xrechnung/to/facturx\n  method: post\n  operationId: postV1ConvertXrechnungToFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert/xrechnung/to/zugferd\n  method: post\n  operationId: postV1ConvertXrechnungToZugferd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/create/ubl\n  method: post\n  operationId: postV1CreateUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/cii\n  method: post\n  operationId: postV1CreateCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/xrechnung\n  method: post\n  operationId: postV1CreateXrechnung\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/cio\n  method: post\n  operationId: postV1CreateCio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/order-x\n  method: post\n  operationId: postV1CreateOrderX\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/facturx\n  method: post\n  operationId: postV1CreateFacturx\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/zugferd\n  method: post\n  operationId: postV1CreateZugferd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/zugferd/email\n  method: post\n  operationId: postV1CreateZugferdEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/facturx/email\n  method:\
  \ post\n  operationId: postV1CreateFacturxEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/xrechnung/email\n  method: post\n  operationId: postV1CreateXrechnungEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/ubl/email\n  method: post\n  operationId: postV1CreateUblEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/cii/email\n  method: post\n  operationId: postV1CreateCiiEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/facturx\n  method: post\n  operationId: postV1EmbedFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/zugferd\n  method: post\n  operationId: postV1EmbedZugferd\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/xml\n  method: post\n  operationId: postV1EmbedXml\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/facturx/email\n  method: post\n  operationId: postV1EmbedFacturxEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed/zugferd/email\n  method: post\n\
  \  operationId: postV1EmbedZugferdEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract/xml\n  method: post\n  operationId: postV1ExtractXml\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract/json\n  method: post\n  operationId: postV1ExtractJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/extract/attachments\n  method: post\n  operationId: postV1ExtractAttachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobotsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/parse/json\n  method: post\n  operationId: postV1ParseJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render/xml/to/pdf\n  method: post\n  operationId: postV1RenderXmlToPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render/xrechnung/to/pdf\n  method: post\n  operationId: postV1RenderXrechnungToPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render/cii/to/pdf\n  method: post\n  operationId: postV1RenderCiiToPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render/ubl/to/pdf\n  method: post\n  operationId: postV1RenderUblToPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/transform/to/ubl\n  method: post\n  operationId: postV1TransformToUbl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transform/to/cii\n  method: post\n  operationId: postV1TransformToCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transform/to/xrechnung\n  method: post\n  operationId: postV1TransformToXrechnung\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transform/to/zugferd\n  method: post\n  operationId: postV1TransformToZugferd\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transform/to/facturx\n  method: post\n  operationId: postV1TransformToFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/ubl\n  method: post\n  operationId: postV1ValidateUbl\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/cii\n  method: post\n  operationId: postV1ValidateCii\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/xrechnung\n  method: post\n  operationId: postV1ValidateXrechnung\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/validate/order-x\n  method: post\n  operationId: postV1ValidateOrderX\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/facturx\n  method: post\n  operationId: postV1ValidateFacturx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/zugferd\n  method: post\n  operationId: postV1ValidateZugferd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/ubl/report\n  method: post\n  operationId: postV1ValidateUblReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/cii/report\n  method: post\n  operationId: postV1ValidateCiiReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/xrechnung/report\n  method: post\n  operationId: postV1ValidateXrechnungReport\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/order-x/report\n  method: post\n  operationId: postV1ValidateOrderXReport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/facturx/report\n  method: post\n  operationId: postV1ValidateFacturxReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/validate/zugferd/report\n  method: post\n  operationId: postV1ValidateZugferdReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/invoicexml-com/agentic-access/invoicexml-com-agentic-access.yml
summary_line: 61 operations · 58 acting
tags:
- Company
- E-Invoicing
- Finance
- Compliance
- European Standards
---
