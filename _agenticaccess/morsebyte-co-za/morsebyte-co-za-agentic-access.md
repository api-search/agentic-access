---
acting_count: 8
action_class_counts:
  acting: 8
api_specs:
- filename: morsebyte-co-za-digest-api-openapi.yml
  format: yaml
  label: MorseByte Digest API
  slug: morsebyte-co-za-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-digest-api-openapi.yml
- filename: morsebyte-co-za-ephemeral-store-api-openapi.yml
  format: yaml
  label: MorseByte Ephemeral Store API
  slug: morsebyte-co-za-ephemeral-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-ephemeral-store-api-openapi.yml
- filename: morsebyte-co-za-extract-json-api-openapi.yml
  format: yaml
  label: MorseByte Extract Json API
  slug: morsebyte-co-za-extract-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-extract-json-api-openapi.yml
- filename: morsebyte-co-za-quant-regime-api-openapi.yml
  format: yaml
  label: MorseByte Quant Regime API
  slug: morsebyte-co-za-quant-regime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-quant-regime-api-openapi.yml
- filename: morsebyte-co-za-refine-api-openapi.yml
  format: yaml
  label: MorseByte Refine API
  slug: morsebyte-co-za-refine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-refine-api-openapi.yml
- filename: morsebyte-co-za-router-api-openapi.yml
  format: yaml
  label: MorseByte Router API
  slug: morsebyte-co-za-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-router-api-openapi.yml
- filename: morsebyte-co-za-snapshot-api-openapi.yml
  format: yaml
  label: MorseByte Snapshot API
  slug: morsebyte-co-za-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-snapshot-api-openapi.yml
- filename: morsebyte-co-za-verify-links-api-openapi.yml
  format: yaml
  label: MorseByte Verify Links API
  slug: morsebyte-co-za-verify-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-verify-links-api-openapi.yml
consequence_counts:
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MorseByte Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'MorseByte exposes 8 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MorseByte
provider_slug: morsebyte-co-za
slug: morsebyte-co-za-agentic-access
source_filename: morsebyte-co-za-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/morsebyte-co-za-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 8\n  by_consequence:\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/refine\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify-links\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract-json\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quant-regime\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ephemeral-store\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/router\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/digest\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/snapshot\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/morsebyte-co-za/agentic-access/morsebyte-co-za-agentic-access.yml
summary_line: 8 operations · 8 acting
tags:
- Technology Services
- AI Automation
- Cloud Architecture
- DevOps
- Cybersecurity
---
