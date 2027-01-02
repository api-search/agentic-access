---
acting_count: 8
action_class_counts:
  acting: 8
api_specs:
- filename: revampverify-io-remake-api-openapi.yml
  format: yaml
  label: RevampVerify.io Remake API
  slug: revampverify-io-remake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-remake-api-openapi.yml
- filename: revampverify-io-scan-api-openapi.yml
  format: yaml
  label: RevampVerify.io Scan API
  slug: revampverify-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-scan-api-openapi.yml
- filename: revampverify-io-verify-api-openapi.yml
  format: yaml
  label: RevampVerify.io Verify API
  slug: revampverify-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-verify-api-openapi.yml
- filename: revampverify-io-x402-api-openapi.yml
  format: yaml
  label: RevampVerify.io X402 API
  slug: revampverify-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-x402-api-openapi.yml
consequence_counts:
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RevampVerify.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'RevampVerify.io exposes 8 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RevampVerify.io
provider_slug: revampverify-io
slug: revampverify-io-agentic-access
source_filename: revampverify-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: generated\nsource: openapi/revampverify-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 8\n  by_consequence:\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /remake\n  method: post\n  operationId: remake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/check\n  method: post\n  operationId: paidCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/scan\n  method: post\n  operationId: paid_scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/remake\n  method: post\n  operationId: paid_remake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/verify\n  method: post\n  operationId: paid_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/pack\n  method: post\n  operationId: buyPack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/revampverify-io/agentic-access/revampverify-io-agentic-access.yml
summary_line: 8 operations · 8 acting
tags:
- Company
- Security
- WebApp
- Verification
- Compliance
---
