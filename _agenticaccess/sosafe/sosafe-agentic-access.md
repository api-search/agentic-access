---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: sosafe-analytics-api-openapi.yml
  format: yaml
  label: SoSafe Analytics API
  slug: sosafe-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-analytics-api-openapi.yml
- filename: sosafe-authentication-api-openapi.yml
  format: yaml
  label: SoSafe Authentication API
  slug: sosafe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-authentication-api-openapi.yml
- filename: sosafe-elearning-campaigns-api-openapi.yml
  format: yaml
  label: SoSafe eLearning Campaigns API
  slug: sosafe-elearning-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-elearning-campaigns-api-openapi.yml
- filename: sosafe-learning-api-openapi.yml
  format: yaml
  label: SoSafe Learning API
  slug: sosafe-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-learning-api-openapi.yml
- filename: sosafe-phishing-simulation-api-openapi.yml
  format: yaml
  label: SoSafe Phishing simulation API
  slug: sosafe-phishing-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-phishing-simulation-api-openapi.yml
- filename: sosafe-users-api-openapi.yml
  format: yaml
  label: SoSafe Users API
  slug: sosafe-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-users-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SoSafe Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'SoSafe exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SoSafe
provider_slug: sosafe
slug: sosafe-agentic-access
source_filename: sosafe-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sosafe-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 1\n    connected: 9\n  by_consequence:\n    write: 1\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth/login\n  method: post\n  operationId: sosafeApiLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/elearning\n  method: get\n  operationId: AnalyticsController_getElearningAnalytics\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/learning/analytics\n  method: post\n  operationId: AnalyticsControllerV2_getElearningAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/learning/analytics/expert-fields\n  method: get\n  operationId: AnalyticsControllerV2_getElearningExpertFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/elearning\n  method: get\n  operationId: elearningCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phishing-simulation/campaigns\n  method: get\n  operationId: CampaignsController_getPhishingSimulationCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phishing-simulation/analytics\n  method: get\n  operationId: AnalyticsController_getPhishingSimulationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing-simulation/analytics\n  method: post\n  operationId: AnalyticsControllerV2_getSimulationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/phishing-simulation/analytics/expert-fields\n  method: get\n  operationId: AnalyticsControllerV2_getSimulationExpertFields\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sosafe/agentic-access/sosafe-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Company
- Cybersecurity
- Security Awareness
- Human Risk Management
- Phishing Simulation
- E-Learning
- Germany
---
