---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 22
api_specs:
- filename: wimsta-com-calculation-api-openapi.yml
  format: yaml
  label: WIMSTA Health Calculators API Calculation API
  slug: wimsta-com-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wimsta-com/openapi/wimsta-com-calculation-api-openapi.yml
- filename: wimsta-com-registry-api-openapi.yml
  format: yaml
  label: WIMSTA Health Calculators API Registry API
  slug: wimsta-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wimsta-com/openapi/wimsta-com-registry-api-openapi.yml
consequence_counts:
  read: 22
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WIMSTA Health Calculators API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'WIMSTA Health Calculators API exposes 23 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WIMSTA Health Calculators API
provider_slug: wimsta-com
slug: wimsta-com-agentic-access
source_filename: wimsta-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/wimsta-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 22\n    acting: 1\n  by_consequence:\n    read: 22\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/registry.json\n  method: get\n  operationId: getRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formulas.json\n  method: get\n  operationId: listFormulas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formulas/{id}.json\n\
  \  method: get\n  operationId: getFormula\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formulas\n  method: get\n  operationId: queryFormulas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc\n  method: get\n  operationId: listCalculators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/bmi\n  method: get\n  operationId: calcBmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/body-fat\n  method: get\n  operationId: calcBodyFat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/calc/bmr\n  method: get\n  operationId: calcBmr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/tdee\n  method: get\n  operationId: calcTdee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/max-heart-rate\n  method: get\n  operationId: calcMaxHeartRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/waist-to-height\n  method: get\n  operationId: calcWaistToHeight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/ideal-weight\n  method: get\n  operationId: calcIdealWeight\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/ffmi\n  method: get\n  operationId: calcFfmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/bsa\n  method: get\n  operationId: calcBsa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/body-shape\n  method: get\n  operationId: calcBodyShape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/body-frame\n  method: get\n  operationId: calcBodyFrame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/protein\n\
  \  method: get\n  operationId: calcProtein\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/water\n  method: get\n  operationId: calcWater\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/creatine\n  method: get\n  operationId: calcCreatine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/one-rep-max\n  method: get\n  operationId: calcOneRepMax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/vo2max\n  method: get\n  operationId: calcVo2max\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/running-pace\n  method: get\n  operationId: calcRunningPace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/batch\n  method: post\n  operationId: calcBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wimsta-com/agentic-access/wimsta-com-agentic-access.yml
summary_line: 23 operations · 1 acting
tags:
- Health
- Nutrition
- Fitness
- Calculator
- Free
---
