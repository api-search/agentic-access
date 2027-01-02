---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: airdropterverifikasi-com-bsc-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Bsc API
  slug: airdropterverifikasi-com-bsc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-bsc-api-openapi.yml
- filename: airdropterverifikasi-com-health-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Health API
  slug: airdropterverifikasi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-health-api-openapi.yml
- filename: airdropterverifikasi-com-pembayaran-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Pembayaran API
  slug: airdropterverifikasi-com-pembayaran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-pembayaran-api-openapi.yml
- filename: airdropterverifikasi-com-phishing-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Phishing API
  slug: airdropterverifikasi-com-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-phishing-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Airdrop Terverifikasi Safety Checks Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Airdrop Terverifikasi Safety Checks exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Airdrop Terverifikasi Safety Checks
provider_slug: airdropterverifikasi-com
slug: airdropterverifikasi-com-agentic-access
source_filename: airdropterverifikasi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/airdropterverifikasi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pembayaran\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/cek-kontrak\n  method: get\n  operationId: cekKontrak\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/cek-approval\n  method: get\n  operationId: cekApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/cek-link\n  method: get\n  operationId: cekLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/vonis-lengkap\n  method: get\n  operationId: vonisLengkap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/airdropterverifikasi-com/agentic-access/airdropterverifikasi-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Cryptocurrency
- Airdrop
- Security
- Indonesia
---
