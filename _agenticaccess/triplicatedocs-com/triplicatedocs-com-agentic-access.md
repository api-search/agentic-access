---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: triplicatedocs-com-container-api-openapi.yml
  format: yaml
  label: Triplicate Container API
  slug: triplicatedocs-com-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-container-api-openapi.yml
- filename: triplicatedocs-com-documents-api-openapi.yml
  format: yaml
  label: Triplicate Documents API
  slug: triplicatedocs-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-documents-api-openapi.yml
- filename: triplicatedocs-com-draft-check-api-openapi.yml
  format: yaml
  label: Triplicate Draft Check API
  slug: triplicatedocs-com-draft-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-draft-check-api-openapi.yml
- filename: triplicatedocs-com-guides-api-openapi.yml
  format: yaml
  label: Triplicate Guides API
  slug: triplicatedocs-com-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-guides-api-openapi.yml
- filename: triplicatedocs-com-hs-api-openapi.yml
  format: yaml
  label: Triplicate Hs API
  slug: triplicatedocs-com-hs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-hs-api-openapi.yml
- filename: triplicatedocs-com-letter-of-credit-api-openapi.yml
  format: yaml
  label: Triplicate Letter Of Credit API
  slug: triplicatedocs-com-letter-of-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-letter-of-credit-api-openapi.yml
- filename: triplicatedocs-com-ports-api-openapi.yml
  format: yaml
  label: Triplicate Ports API
  slug: triplicatedocs-com-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-ports-api-openapi.yml
- filename: triplicatedocs-com-price-api-openapi.yml
  format: yaml
  label: Triplicate Price API
  slug: triplicatedocs-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-price-api-openapi.yml
- filename: triplicatedocs-com-shipment-api-openapi.yml
  format: yaml
  label: Triplicate Shipment API
  slug: triplicatedocs-com-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-shipment-api-openapi.yml
- filename: triplicatedocs-com-shipment-plan-api-openapi.yml
  format: yaml
  label: Triplicate Shipment Plan API
  slug: triplicatedocs-com-shipment-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-shipment-plan-api-openapi.yml
consequence_counts:
  physical: 6
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Triplicate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/container
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/documents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/draft-check
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/guides
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/letter-of-credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/shipment-plan
operation_count: 10
overview: 'Triplicate exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Triplicate
provider_slug: triplicatedocs-com
slug: triplicatedocs-com-agentic-access
source_filename: triplicatedocs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/triplicatedocs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    physical: 6\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/documents\n  method: post\n  operationId: createTradeDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shipment-plan\n  method: post\n\
  \  operationId: prepareShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/hs\n  method: post\n  operationId: lookupHsCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shipment\n  method: post\n  operationId: calculateShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/price\n  method: post\n  operationId: calculateExportPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/guides\n  method: post\n  operationId: searchTradeGuides\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/container\n  method: post\n  operationId: checkContainerNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/draft-check\n  method: post\n  operationId: checkTransportDocumentDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/letter-of-credit\n  method: post\n  operationId: readLetterOfCredit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ports\n  method: post\n  operationId: lookupPortCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/triplicatedocs-com/agentic-access/triplicatedocs-com-agentic-access.yml
summary_line: 10 operations · 6 acting
tags:
- Shipping Tools
- AI Assistant
- Proforma Invoice
---
