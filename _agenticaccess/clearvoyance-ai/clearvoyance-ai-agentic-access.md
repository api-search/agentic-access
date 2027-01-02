---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 8
api_specs:
- filename: clearvoyance-ai-account-api-openapi.yml
  format: yaml
  label: Clearvoyance Account API
  slug: clearvoyance-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-account-api-openapi.yml
- filename: clearvoyance-ai-accounts-api-openapi.yml
  format: yaml
  label: Clearvoyance Accounts API
  slug: clearvoyance-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-accounts-api-openapi.yml
- filename: clearvoyance-ai-campaigns-api-openapi.yml
  format: yaml
  label: Clearvoyance Campaigns API
  slug: clearvoyance-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-campaigns-api-openapi.yml
- filename: clearvoyance-ai-pricing-api-openapi.yml
  format: yaml
  label: Clearvoyance Pricing API
  slug: clearvoyance-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-pricing-api-openapi.yml
- filename: clearvoyance-ai-surveys-api-openapi.yml
  format: yaml
  label: Clearvoyance Surveys API
  slug: clearvoyance-ai-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-surveys-api-openapi.yml
- filename: clearvoyance-ai-top-ups-api-openapi.yml
  format: yaml
  label: Clearvoyance Top Ups API
  slug: clearvoyance-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-top-ups-api-openapi.yml
consequence_counts:
  physical: 6
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clearvoyance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /account/close
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /account/topups
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /account/wallet
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{id}/close
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{id}/invites
operation_count: 18
overview: 'Clearvoyance exposes 18 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clearvoyance
provider_slug: clearvoyance-ai
slug: clearvoyance-ai-agentic-access
source_filename: clearvoyance-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/clearvoyance-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 8\n    acting: 10\n  by_consequence:\n    read: 8\n    write: 4\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/ledger\n  method: get\n  operationId: getLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/close\n  method: post\n  operationId: closeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/wallet\n  method: post\n  operationId: setDepositWallet\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/topups\n  method: post\n  operationId: createCardTopup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/topups/{sessionId}\n  method: get\n  operationId: checkCardTopup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topups/{sessionId}/status\n  method: get\n  operationId:\
  \ topupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/quote\n  method: post\n  operationId: quoteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: post\n  operationId: launchCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/results\n  method: get\n  operationId: getCampaignResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/analyze\n  method: post\n  operationId: analyzeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/close\n  method: post\n  operationId: closeCampaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/invites\n  method: post\n  operationId: addInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveys/{id}/invites\n  method: post\n  operationId: addSurveyInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/clearvoyance-ai/agentic-access/clearvoyance-ai-agentic-access.yml
summary_line: 18 operations · 10 acting
tags:
- Company
- Customer Feedback
- Surveys
- NPS
- Artificial Intelligence
- MCP
- Agents
- Voice
---
