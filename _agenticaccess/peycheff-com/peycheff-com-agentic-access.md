---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 10
api_specs:
- filename: peycheff-com-agent-api-openapi.yml
  format: yaml
  label: Peycheff Realty Agent API
  slug: peycheff-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-agent-api-openapi.yml
- filename: peycheff-com-ari-api-openapi.yml
  format: yaml
  label: Peycheff Realty Ari API
  slug: peycheff-com-ari-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-ari-api-openapi.yml
- filename: peycheff-com-benchmarks-api-openapi.yml
  format: yaml
  label: Peycheff Realty Benchmarks API
  slug: peycheff-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-benchmarks-api-openapi.yml
- filename: peycheff-com-briefs-api-openapi.yml
  format: yaml
  label: Peycheff Realty Briefs API
  slug: peycheff-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-briefs-api-openapi.yml
- filename: peycheff-com-building-api-openapi.yml
  format: yaml
  label: Peycheff Realty Building API
  slug: peycheff-com-building-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-building-api-openapi.yml
- filename: peycheff-com-compare-api-openapi.yml
  format: yaml
  label: Peycheff Realty Compare API
  slug: peycheff-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-compare-api-openapi.yml
- filename: peycheff-com-eu-markets-api-openapi.yml
  format: yaml
  label: Peycheff Realty Eu Markets API
  slug: peycheff-com-eu-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-eu-markets-api-openapi.yml
- filename: peycheff-com-lawyers-api-openapi.yml
  format: yaml
  label: Peycheff Realty Lawyers API
  slug: peycheff-com-lawyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-lawyers-api-openapi.yml
- filename: peycheff-com-offers-api-openapi.yml
  format: yaml
  label: Peycheff Realty Offers API
  slug: peycheff-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-offers-api-openapi.yml
- filename: peycheff-com-pair-api-openapi.yml
  format: yaml
  label: Peycheff Realty Pair API
  slug: peycheff-com-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-pair-api-openapi.yml
- filename: peycheff-com-principal-api-openapi.yml
  format: yaml
  label: Peycheff Realty Principal API
  slug: peycheff-com-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-principal-api-openapi.yml
- filename: peycheff-com-proactive-api-openapi.yml
  format: yaml
  label: Peycheff Realty Proactive API
  slug: peycheff-com-proactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-proactive-api-openapi.yml
- filename: peycheff-com-replay-api-openapi.yml
  format: yaml
  label: Peycheff Realty Replay API
  slug: peycheff-com-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-replay-api-openapi.yml
- filename: peycheff-com-reply-api-openapi.yml
  format: yaml
  label: Peycheff Realty Reply API
  slug: peycheff-com-reply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-reply-api-openapi.yml
- filename: peycheff-com-verify-unit-api-openapi.yml
  format: yaml
  label: Peycheff Realty Verify Unit API
  slug: peycheff-com-verify-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-verify-unit-api-openapi.yml
- filename: peycheff-com-visit-api-openapi.yml
  format: yaml
  label: Peycheff Realty Visit API
  slug: peycheff-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-visit-api-openapi.yml
- filename: peycheff-com-watch-api-openapi.yml
  format: yaml
  label: Peycheff Realty Watch API
  slug: peycheff-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-watch-api-openapi.yml
- filename: peycheff-com-xray-api-openapi.yml
  format: yaml
  label: Peycheff Realty Xray API
  slug: peycheff-com-xray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peycheff-com/openapi/peycheff-com-xray-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Peycheff Realty Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/briefs
operation_count: 28
overview: 'Peycheff Realty exposes 28 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Peycheff Realty
provider_slug: peycheff-com
slug: peycheff-com-agentic-access
source_filename: peycheff-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/peycheff-openapi.json, openapi/realty-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 10\n    acting: 18\n  by_consequence:\n    read: 10\n    write: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/info\n  method: get\n  operationId: site_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/entries\n  method: get\n  operationId: list_entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/agent/search\n  method: get\n  operationId: search_entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/entry\n  method: get\n  operationId: read_entry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/benchmarks\n  method: get\n  operationId: sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: get\n  operationId: compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pair\n  method: post\n  operationId: compareAds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/visit\n  method: post\n  operationId: screenAdvert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/offers\n  method: post\n  operationId: offers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/xray\n  method: post\n  operationId: price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/watch\n  method: post\n  operationId: recheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/briefs\n  method: post\n  operationId: invite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reply\n  method: post\n  operationId: receipt\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lawyers/status\n  method: get\n  operationId: lawyerStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lawyers/apply\n  method: post\n  operationId: lawyerApply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/principal/intake\n  method: post\n  operationId: principalIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/principal/thread\n  method: post\n  operationId: principalThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/principal/opt-in\n  method: post\n  operationId: principalOptIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/building\n  method: get\n  operationId: buildingLedger\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replay\n  method: get\n  operationId: actionReplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verify-unit\n  method: post\n  operationId: verifyUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ari\n  method: post\n  operationId: askAriEurope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/eu-markets\n  method: get\n  operationId: euMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ari/agent\n  method: post\n  operationId: ariAutonomousAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/watch/subscribe\n  method: post\n  operationId: watchSubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/proactive/feed\n  method: post\n  operationId: proactiveFeed\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/proactive/ack\n  method: post\n  operationId: proactiveAck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/principal/ask\n  method: post\n  operationId: principalAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/peycheff-com/agentic-access/peycheff-com-agentic-access.yml
summary_line: 28 operations · 18 acting
tags:
- Company
- Real Estate
- Portfolio
- AI Projects
- Music
---
