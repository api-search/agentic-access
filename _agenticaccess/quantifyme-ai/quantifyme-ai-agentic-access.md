---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 21
api_specs:
- filename: quantifyme-ai-ai-agents-api-openapi.yml
  format: yaml
  label: QuantifyMe AI agents API
  slug: quantifyme-ai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-ai-agents-api-openapi.yml
- filename: quantifyme-ai-auth-api-openapi.yml
  format: yaml
  label: QuantifyMe Auth API
  slug: quantifyme-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-auth-api-openapi.yml
- filename: quantifyme-ai-community-api-openapi.yml
  format: yaml
  label: QuantifyMe Community API
  slug: quantifyme-ai-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-community-api-openapi.yml
- filename: quantifyme-ai-data-api-openapi.yml
  format: yaml
  label: QuantifyMe Data API
  slug: quantifyme-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-data-api-openapi.yml
- filename: quantifyme-ai-deploy-api-openapi.yml
  format: yaml
  label: QuantifyMe Deploy API
  slug: quantifyme-ai-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-deploy-api-openapi.yml
- filename: quantifyme-ai-discovery-api-openapi.yml
  format: yaml
  label: QuantifyMe Discovery API
  slug: quantifyme-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-discovery-api-openapi.yml
- filename: quantifyme-ai-models-api-openapi.yml
  format: yaml
  label: QuantifyMe Models API
  slug: quantifyme-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-models-api-openapi.yml
- filename: quantifyme-ai-prediction-api-openapi.yml
  format: yaml
  label: QuantifyMe Prediction API
  slug: quantifyme-ai-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-prediction-api-openapi.yml
- filename: quantifyme-ai-strategy-api-openapi.yml
  format: yaml
  label: QuantifyMe Strategy API
  slug: quantifyme-ai-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-strategy-api-openapi.yml
- filename: quantifyme-ai-training-api-openapi.yml
  format: yaml
  label: QuantifyMe Training API
  slug: quantifyme-ai-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantifyme-ai/openapi/quantifyme-ai-training-api-openapi.yml
consequence_counts:
  physical: 6
  read: 21
  safety-critical: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: QuantifyMe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/deploy/{model}/channels
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/generate/from-template
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/channels/{channel}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/deploy/{model}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/one_shot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/one_shot/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/share
operation_count: 39
overview: 'QuantifyMe exposes 39 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 10 write, 6 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QuantifyMe
provider_slug: quantifyme-ai
slug: quantifyme-ai-agentic-access
source_filename: quantifyme-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quantifyme-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 21\n    acting: 18\n  by_consequence:\n    read: 21\n    physical: 6\n    safety-critical: 2\n    write: 10\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/activity\n  method: get\n  operationId: activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/activity/stream\n  method: get\n  operationId: activityStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v1/caps\n  method: get\n  operationId: caps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/channels/{channel}/test\n  method: post\n  operationId: testChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community.json\n  method: get\n  operationId: communityJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deploy\n  method: post\n  operationId: deploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deploy/{model}\n  method: delete\n  operationId: undeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deploy/{model}/channels\n  method: post\n  operationId: changeChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/v1/deployed\n  method: get\n  operationId: listDeployed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples\n  method: get\n  operationId: examples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fork/{community_id}\n  method: post\n  operationId: fork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate\n  method: post\n  operationId: generateStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate/from-template\n  method: post\n  operationId: generateFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/generate/stream\n  method: post\n  operationId: generateStrategyStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/indicator-schema\n  method:\
  \ get\n  operationId: indicatorSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/indicators\n  method: post\n  operationId: computeIndicators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/indicators/custom\n  method: post\n  operationId: customIndicator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/key/generate\n  method: post\n  operationId: generateKey\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/key/trial\n  method: post\n  operationId: createTrialKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/key/usage\n  method: get\n  operationId: keyUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboard\n  method: get\n  operationId: leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/lineage/{community_id}\n  method: get\n  operationId: lineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models/{name}\n  method: delete\n  operationId: deleteModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ohlc\n  method: get\n  operationId: getOhlc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/one_shot\n  method: post\n  operationId: oneShot\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/one_shot/start\n  method: post\n  operationId: oneShotStart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/one_shot/status\n  method: get\n  operationId: oneShotStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payouts\n  method: get\n  operationId: payouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/predict\n  method: post\n  operationId: predict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/presets\n  method: get\n  operationId: presets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/{model}\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/share\n  method: post\n  operationId: share\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/signals/{model}\n  method: get\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/telegram/code\n  method: get\n  operationId: telegramCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ticks\n  method: get\n  operationId: getTicks\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/train\n  method: post\n  operationId: train\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/train/{job_id}\n  method: get\n  operationId: trainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whoami-key\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/quantifyme-ai/agentic-access/quantifyme-ai-agentic-access.yml
summary_line: 39 operations · 18 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Trading
- Foreign Exchange
- Cryptocurrency
- Platform
---
