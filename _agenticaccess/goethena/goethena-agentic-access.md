---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: goethena-learner-training-campaigns-api-openapi.yml
  format: yaml
  label: Goethena Learner Training Campaigns API
  slug: goethena-learner-training-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learner-training-campaigns-api-openapi.yml
- filename: goethena-learner-training-modules-api-openapi.yml
  format: yaml
  label: Goethena Learner Training Modules API
  slug: goethena-learner-training-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learner-training-modules-api-openapi.yml
- filename: goethena-learners-api-openapi.yml
  format: yaml
  label: Goethena Learners API
  slug: goethena-learners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learners-api-openapi.yml
- filename: goethena-training-campaigns-api-openapi.yml
  format: yaml
  label: Goethena Training Campaigns API
  slug: goethena-training-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-training-campaigns-api-openapi.yml
- filename: goethena-webhooks-api-openapi.yml
  format: yaml
  label: Goethena Webhooks API
  slug: goethena-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-webhooks-api-openapi.yml
consequence_counts:
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ethena Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Ethena exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ethena
provider_slug: goethena
slug: goethena-agentic-access
source_filename: goethena-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/goethena-learner-training-campaigns-api-openapi.yml, openapi/goethena-learner-training-modules-api-openapi.yml,\n  openapi/goethena-learners-api-openapi.yml, openapi/goethena-training-campaigns-api-openapi.yml,\n  openapi/goethena-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/learner-training-campaigns\n  method: get\n  operationId: getLearnerTrainingCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/learner-training-campaigns/{id}\n  method: get\n  operationId: getLearnerTrainingCampaignById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/learner-training-modules\n  method: get\n  operationId: getLearnerTrainingModules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/learner-training-modules/{id}\n  method: get\n  operationId: getLearnerTrainingModuleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/learners\n  method: get\n  operationId: getLearners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/learners\n  method: post\n\
  \  operationId: createLearner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/learners/{id}\n  method: get\n  operationId: getLearnerById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/learners/{id}\n  method: patch\n  operationId: patchLearnerById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/learners/{id}\n  method: delete\n  operationId: deleteLearnerById\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/training-campaigns\n  method: get\n  operationId: getTrainingCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/training-campaigns/{id}\n  method: get\n  operationId: getTrainingCampaignById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: get\n  operationId: getWebhookById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: patchWebhookById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhookById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/trigger\n  method: post\n  operationId: triggerWebhookById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/goethena/agentic-access/goethena-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Company
- Compliance
- Training
- Human Resources
- Ethics
- LMS
- AI Agents
- Governance
- Workforce
- Governance Risk and Compliance
- Workflows
- Webhook
---
