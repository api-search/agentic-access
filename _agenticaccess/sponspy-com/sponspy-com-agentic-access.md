---
acting_count: 4
action_class_counts:
  acting: 4
api_specs:
- filename: sponspy-com-tools-api-openapi.yml
  format: yaml
  label: SponSpy Tools API
  slug: sponspy-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponspy-com/openapi/sponspy-com-tools-api-openapi.yml
consequence_counts:
  physical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SponSpy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/enrich_verified_creator_email
operation_count: 4
overview: 'SponSpy exposes 4 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 write and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SponSpy
provider_slug: sponspy-com
slug: sponspy-com-agentic-access
source_filename: sponspy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/sponspy-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 4\n  by_consequence:\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools/sponspy_quote\n  method: post\n  operationId: sponspy_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/discover_tiktok_shop_hooks\n  method: post\n  operationId: discover_tiktok_shop_hooks\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/audit_youtube_brand_sponsors\n  method: post\n  operationId: audit_youtube_brand_sponsors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/enrich_verified_creator_email\n  method: post\n  operationId: enrich_verified_creator_email\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sponspy-com/agentic-access/sponspy-com-agentic-access.yml
summary_line: 4 operations · 4 acting
tags:
- Company
- Creator Economy
- Influencer Marketing
- TikTok Shop
- YouTube
- Email Verification
- MCP
- x402
- Pay-per-call
---
