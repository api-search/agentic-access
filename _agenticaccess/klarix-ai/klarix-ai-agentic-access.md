---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 10
api_specs:
- filename: klarix-ai-competitive-intelligence-api-openapi.yml
  format: yaml
  label: Klarix Competitive intelligence API
  slug: klarix-ai-competitive-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-competitive-intelligence-api-openapi.yml
- filename: klarix-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Klarix Diagnostics API
  slug: klarix-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-diagnostics-api-openapi.yml
- filename: klarix-ai-prospect-universe-api-openapi.yml
  format: yaml
  label: Klarix Prospect universe API
  slug: klarix-ai-prospect-universe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarix-ai/openapi/klarix-ai-prospect-universe-api-openapi.yml
consequence_counts:
  read: 10
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Klarix Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Klarix exposes 18 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Klarix
provider_slug: klarix-ai
slug: klarix-ai-agentic-access
source_filename: klarix-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/klarix-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 10\n    acting: 8\n  by_consequence:\n    read: 10\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/prospects/match\n  method: post\n  operationId: find_matched_prospects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/company\n  method: post\n  operationId: get_company_intelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/intelligence/battlecard\n  method: post\n  operationId: get_competitor_battlecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/head-to-head\n  method: post\n  operationId: analyze_head_to_head\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/swot\n  method: post\n  operationId: generate_swot_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/prospect-fit\n\
  \  method: post\n  operationId: score_prospect_fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/outreach\n  method: post\n  operationId: generate_outreach_sequence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/deep-research\n  method: post\n  operationId: get_deep_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/science-evidence\n  method: post\n  operationId:\
  \ search_scientific_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/market-landscape\n  method: post\n  operationId: get_market_landscape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/buying-committee\n  method: post\n  operationId: get_buying_committee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/triggers\n  method: post\n  operationId: detect_account_triggers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/intelligence/tech-stack\n  method: post\n  operationId: teardown_tech_stack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/displacement-playbook\n  method: post\n  operationId: generate_displacement_playbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intelligence/product-spec\n  method: post\n  operationId: teardown_product_spec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/klarix-ai/agentic-access/klarix-ai-agentic-access.yml
summary_line: 18 operations · 8 acting
tags:
- Competitive Intelligence
- Software-as-a-Service
- Manufacturing
- Recruiting
- Fintech
- Healthcare
- Logistics
- Energy
---
