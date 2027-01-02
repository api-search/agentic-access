---
acting_count: 16
action_class_counts:
  acting: 16
api_specs:
- filename: promptqualityscore-com-batch-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Batch API
  slug: promptqualityscore-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-batch-api-openapi.yml
- filename: promptqualityscore-com-compare-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Compare API
  slug: promptqualityscore-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-compare-api-openapi.yml
- filename: promptqualityscore-com-fix-injection-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Fix Injection API
  slug: promptqualityscore-com-fix-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-fix-injection-api-openapi.yml
- filename: promptqualityscore-com-free-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Free API
  slug: promptqualityscore-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-free-api-openapi.yml
- filename: promptqualityscore-com-full-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Full API
  slug: promptqualityscore-com-full-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-full-api-openapi.yml
- filename: promptqualityscore-com-grade-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Grade API
  slug: promptqualityscore-com-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-grade-api-openapi.yml
- filename: promptqualityscore-com-paid-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Paid API
  slug: promptqualityscore-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-paid-api-openapi.yml
- filename: promptqualityscore-com-preflight-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Preflight API
  slug: promptqualityscore-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-preflight-api-openapi.yml
- filename: promptqualityscore-com-score-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Score API
  slug: promptqualityscore-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-score-api-openapi.yml
- filename: promptqualityscore-com-variants-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Variants API
  slug: promptqualityscore-com-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-variants-api-openapi.yml
- filename: promptqualityscore-com-venice-proxy-api-openapi.yml
  format: yaml
  label: Prompt Quality Score Venice Proxy API
  slug: promptqualityscore-com-venice-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptqualityscore-com/openapi/promptqualityscore-com-venice-proxy-api-openapi.yml
consequence_counts:
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prompt Quality Score Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Prompt Quality Score exposes 16 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prompt Quality Score
provider_slug: promptqualityscore-com
slug: promptqualityscore-com-agentic-access
source_filename: promptqualityscore-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/promptqualityscore-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 16\n  by_consequence:\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/score/free\n  method: post\n  operationId: scoreFree\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score\n  method: post\n  operationId: score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/full\n  method: post\n  operationId: scoreFull\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/batch\n  method: post\n  operationId: scoreBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/compare\n  method: post\n  operationId: scoreCompare\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preflight\n  method: post\n  operationId: preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pqs-grade\n  method: post\n  operationId: pqsGrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/sol\n  method: post\n  operationId: scoreSol\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/full/sol\n  method: post\n  operationId: scoreFullSol\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/batch/sol\n  method: post\n  operationId: scoreBatchSol\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/score/compare/sol\n  method: post\n  operationId:\
  \ scoreCompareSol\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preflight/sol\n  method: post\n  operationId: preflightSol\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/variants\n  method: post\n  operationId: variants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fix-injection\n\
  \  method: post\n  operationId: fixInjection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/proxy/venice\n  method: post\n  operationId: veniceProxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/optimize\n  method: post\n  operationId: v1Optimize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n"
source_yaml_url: https://artifacts.apis.io/promptqualityscore-com/agentic-access/promptqualityscore-com-agentic-access.yml
summary_line: 16 operations · 16 acting
tags:
- Company
- Artificial Intelligence
- Prompt Engineering
- Quality Scoring
- Software-as-a-Service
---
