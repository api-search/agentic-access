---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 9
api_specs:
- filename: pagaconquickpay-com-cobros-api-openapi.yml
  format: yaml
  label: QuickPay Cobros API
  slug: pagaconquickpay-com-cobros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-cobros-api-openapi.yml
- filename: pagaconquickpay-com-configuraci-n-api-openapi.yml
  format: yaml
  label: QuickPay Configuración API
  slug: pagaconquickpay-com-configuraci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-configuraci-n-api-openapi.yml
- filename: pagaconquickpay-com-consultas-api-openapi.yml
  format: yaml
  label: QuickPay Consultas API
  slug: pagaconquickpay-com-consultas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-consultas-api-openapi.yml
- filename: pagaconquickpay-com-links-de-cobro-api-openapi.yml
  format: yaml
  label: QuickPay Links de cobro API
  slug: pagaconquickpay-com-links-de-cobro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-links-de-cobro-api-openapi.yml
- filename: pagaconquickpay-com-onboarding-api-openapi.yml
  format: yaml
  label: QuickPay Onboarding API
  slug: pagaconquickpay-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-onboarding-api-openapi.yml
- filename: pagaconquickpay-com-pagos-api-openapi.yml
  format: yaml
  label: QuickPay Pagos API
  slug: pagaconquickpay-com-pagos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-pagos-api-openapi.yml
- filename: pagaconquickpay-com-webhooks-api-openapi.yml
  format: yaml
  label: QuickPay Webhooks API
  slug: pagaconquickpay-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-webhooks-api-openapi.yml
- filename: pagaconquickpay-com-whatsapp-flows-kit-t2-api-openapi.yml
  format: yaml
  label: QuickPay WhatsApp Flows (Kit T2) API
  slug: pagaconquickpay-com-whatsapp-flows-kit-t2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-whatsapp-flows-kit-t2-api-openapi.yml
consequence_counts:
  read: 9
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QuickPay Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'QuickPay exposes 24 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QuickPay
provider_slug: pagaconquickpay-com
slug: pagaconquickpay-com-agentic-access
source_filename: pagaconquickpay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pagaconquickpay-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 15\n    connected: 9\n  by_consequence:\n    write: 15\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /switch/v1/cobrar/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/cobrar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/links\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/links\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/lotes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /switch/v1/lotes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/lotes/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/lotes/{id}/cancelar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/links/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/verificar/{codigo}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/links/{id}/cancelar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/links/{id}/simular\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/pagar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/consultar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/webhooks/{id}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/webhooks/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/webhooks/{id}/deliveries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/config\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /switch/v1/config\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/comercios/registrar\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /switch/v1/flows/cobro/{flowId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pagaconquickpay-com/agentic-access/pagaconquickpay-com-agentic-access.yml
summary_line: 24 operations · 15 acting
tags:
- Payments
- Fintech
- Venezuela
- WhatsApp
- QR
---
