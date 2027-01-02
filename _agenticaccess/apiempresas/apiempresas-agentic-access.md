---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 25
api_specs:
- filename: apiempresas-openapi.yml
  format: yaml
  label: APIEmpresas API
  slug: apiempresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiempresas/openapi/apiempresas-openapi.yml
consequence_counts:
  read: 25
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: APIEmpresas Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'APIEmpresas exposes 33 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: APIEmpresas
provider_slug: apiempresas
slug: apiempresas-agentic-access
source_filename: apiempresas-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/apiempresas-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 25\n    acting: 8\n  by_consequence:\n    read: 25\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  operationId: 3306da725bbecc96cbd63f46540e56ae\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/search\n  method: get\n  operationId: 7505c6f7c5eb0d2af39a3177326b5617\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /companies/batch\n  method: post\n  operationId: ab63d5b004ffec1d0ccdeb1319290ed6\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/verify\n  method: get\n  operationId: 2da67e1c20cd904deb2c1a7f950150e0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/reconcile\n  method: post\n  operationId: edfe0dea4333c3fb1a4aa9dbe2dff1af\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/verify/batch\n\
  \  method: post\n  operationId: 403b3c12fb46ef4ccae81f263c3b881a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/borme\n  method: get\n  operationId: f655ee02cbbfc1cc1de85653490940b2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: 5cddf48714e0485ee422d9cfb0161d05\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/signals\n  method: get\n  operationId: 03e9cb58fe9920dd2a821da49ddd7921\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /companies/network\n  method: get\n  operationId: b5b7a1477c590925db6c3751ca3660ec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/risk-profile\n  method: get\n  operationId: 7b9f77b80bc5fc065e5157fe0cee8b54\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/contracts\n  method: get\n  operationId: 913bc49002ae09495216682d7892e506\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/subsidies\n  method: get\n  operationId: 1bdd38c7e14ce52457c1080917f116f0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tenders\n  method: get\n  operationId: 0a8b86cb3634e5f120a576cedb9d2003\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sanctions/screen\n  method: get\n  operationId: 4aaa0e78a2f60ba1a49a0624939ccc9b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/score\n  method: get\n  operationId: 9b4661101275cf401d165674ea348e66\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/radar\n  method: get\n  operationId: b31701f7df831631439af15c6b6ed8f8\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/filter\n  method: get\n  operationId: 4a2297c1f54968df341b945005cccb45\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/insights\n  method: get\n  operationId: 18786d5e2d8d8be91882f39936c5756d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/contact-prep\n  method: get\n  operationId: 85cf72fa9acdc26beeb7147ec1e768b3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/match\n  method: get\n  operationId: 428873cb6ca45cc2398f1735bfe78ef1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist\n  method: get\n  operationId: dd6f7698727f31a6be34b2156248fcdc\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist\n  method: post\n  operationId: d00dfb1037ef1da2693eb233aad23522\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist/{cif}\n  method: delete\n  operationId: 9f0c0491682af32e7f4be91941b43aae\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist/events\n  method: get\n  operationId: d390d199944f4742139af2667c5a64c2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/changes\n  method: get\n  operationId: 6262ff38a4f1ad6b1cd81b4890e24b9a\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: d29beef27f3b961d8b638f50e5f41291\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: 9f3b040ea012169a4f2fea1c1551f351\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: bd8eb0a560078f7b3e1067fe2214eb77\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n  operationId: 84f636f336a23bc8cc89aa63f8fc601b\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: 3ef076df3688a1cc1a57b1e02a840df6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: b6bcfa2d29a0781f934d7e1095aa95d3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apiempresas/agentic-access/apiempresas-agentic-access.yml
summary_line: 33 operations · 8 acting
tags:
- Company
- Company Data
- Risk Assessment
- Spanish
- KYB
- Business Registry
- Sanctions Screening
- Public Procurement
- MCP
---
