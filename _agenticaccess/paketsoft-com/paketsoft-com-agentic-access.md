---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: paketsoft-com-katalog-api-openapi.yml
  format: yaml
  label: PaketSoft Katalog API
  slug: paketsoft-com-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-katalog-api-openapi.yml
- filename: paketsoft-com-kuponlar-api-openapi.yml
  format: yaml
  label: PaketSoft Kuponlar API
  slug: paketsoft-com-kuponlar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-kuponlar-api-openapi.yml
- filename: paketsoft-com-m-teriler-api-openapi.yml
  format: yaml
  label: PaketSoft Müşteriler API
  slug: paketsoft-com-m-teriler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-m-teriler-api-openapi.yml
- filename: paketsoft-com-r-nler-api-openapi.yml
  format: yaml
  label: PaketSoft Ürünler API
  slug: paketsoft-com-r-nler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-r-nler-api-openapi.yml
- filename: paketsoft-com-rapor-api-openapi.yml
  format: yaml
  label: PaketSoft Rapor API
  slug: paketsoft-com-rapor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-rapor-api-openapi.yml
- filename: paketsoft-com-sipari-ler-api-openapi.yml
  format: yaml
  label: PaketSoft Siparişler API
  slug: paketsoft-com-sipari-ler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-sipari-ler-api-openapi.yml
- filename: paketsoft-com-webhooklar-api-openapi.yml
  format: yaml
  label: PaketSoft Webhooklar API
  slug: paketsoft-com-webhooklar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-webhooklar-api-openapi.yml
consequence_counts:
  read: 11
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PaketSoft Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'PaketSoft exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PaketSoft
provider_slug: paketsoft-com
slug: paketsoft-com-agentic-access
source_filename: paketsoft-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/paketsoft-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 11\n    acting: 9\n  by_consequence:\n    read: 11\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /urunler\n  method: get\n  operationId: get_urunler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urunler\n  method: post\n  operationId: post_urunler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urunler/{id}\n  method: get\n  operationId: get_urunler_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /urunler/{id}\n  method: patch\n  operationId: patch_urunler_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /urunler/toplu\n  method: post\n  operationId: post_urunler_toplu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /stok\n  method: post\n  operationId: post_stok\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /siparisler\n  method: get\n  operationId: get_siparisler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /siparisler/{no}\n  method: get\n  operationId: get_siparisler_no\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /siparisler/{no}\n  method: patch\n  operationId: patch_siparisler_no\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /siparisler/durum\n  method: post\n  operationId: post_siparisler_durum\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /musteriler\n  method: get\n  operationId: get_musteriler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /musteriler/{id}\n  method: get\n  operationId: get_musteriler_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kategoriler\n  method: get\n  operationId: get_kategoriler\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markalar\n  method: get\n  operationId: get_markalar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kuponlar\n  method: get\n  operationId: get_kuponlar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kuponlar\n  method: post\n  operationId: post_kuponlar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rapor/ozet\n  method: get\n  operationId: get_rapor_ozet\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooklar\n  method: get\n  operationId: get_webhooklar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooklar\n  method: post\n  operationId: post_webhooklar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooklar\n  method: delete\n  operationId: delete_webhooklar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/paketsoft-com/agentic-access/paketsoft-com-agentic-access.yml
summary_line: 20 operations · 9 acting
tags:
- E-Commerce
- Turkish
- Store
- Webhook
- MCP
- Order
- Inventory
---
