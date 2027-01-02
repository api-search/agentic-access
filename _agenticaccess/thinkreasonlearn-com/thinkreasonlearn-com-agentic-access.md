---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 13
api_specs:
- filename: thinkreasonlearn-com-creator-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Creator API
  slug: thinkreasonlearn-com-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-creator-api-openapi.yml
- filename: thinkreasonlearn-com-credits-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Credits API
  slug: thinkreasonlearn-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-credits-api-openapi.yml
- filename: thinkreasonlearn-com-decisions-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Decisions API
  slug: thinkreasonlearn-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-decisions-api-openapi.yml
- filename: thinkreasonlearn-com-improve-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Improve API
  slug: thinkreasonlearn-com-improve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-improve-api-openapi.yml
- filename: thinkreasonlearn-com-jobs-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Jobs API
  slug: thinkreasonlearn-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-jobs-api-openapi.yml
- filename: thinkreasonlearn-com-models-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Models API
  slug: thinkreasonlearn-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-models-api-openapi.yml
- filename: thinkreasonlearn-com-predict-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Predict API
  slug: thinkreasonlearn-com-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-predict-api-openapi.yml
- filename: thinkreasonlearn-com-chat-completions-api-openapi.yml
  format: yaml
  label: Think-Reason-Learn Chat Completions API
  slug: thinkreasonlearn-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinkreasonlearn-com/openapi/thinkreasonlearn-com-chat-completions-api-openapi.yml
consequence_counts:
  read: 13
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Think-Reason-Learn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Think-Reason-Learn exposes 27 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Think-Reason-Learn
provider_slug: thinkreasonlearn-com
slug: thinkreasonlearn-com-agentic-access
source_filename: thinkreasonlearn-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 13\n    acting: 14\n  by_consequence:\n    read: 13\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{author}/{slug}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/predict\n  method: post\n  operationId:\
  \ predict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/improve\n  method: post\n  operationId: improve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/creator\n\
  \  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creator/models\n  method: get\n  operationId: listCreatorModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creator/models\n  method: post\n  operationId: createCreatorModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/creator/models/{slug}\n  method: get\n  operationId: getCreatorModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/creator/models/{slug}/versions\n  method: post\n  operationId: createCreatorModelVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions\n  method: get\n  operationId: listDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions\n  method: post\n  operationId: buildDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/estimate\n  method: post\n  operationId: estimateDecision\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{id}\n  method: get\n  operationId: getDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{id}\n  method: delete\n  operationId: deleteDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/predict\n  method: post\n  operationId: predictDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/feedback\n  method: post\n  operationId: decisionFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/retrain\n  method: post\n  operationId: retrainDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/policy\n  method: post\n  operationId: editDecisionPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/versions\n  method: get\n  operationId: listDecisionVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{id}/versions/{n}/promote\n  method: post\n  operationId: promoteDecisionVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decisions/{id}/batch\n  method: get\n  operationId: listBulkJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/decisions/{id}/batch\n  method: post\n  operationId: scoreBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/results\n  method: get\n  operationId: getBulkResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: delete\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thinkreasonlearn-com/agentic-access/thinkreasonlearn-com-agentic-access.yml
summary_line: 27 operations · 14 acting
tags:
- Machine Learning
- Open Source
- Decision Harness
- Predictive Analytics
- Research
---
