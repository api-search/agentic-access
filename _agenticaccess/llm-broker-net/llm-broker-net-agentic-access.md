---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 10
api_specs:
- filename: llm-broker-net-account-api-openapi.yml
  format: yaml
  label: LLM Broker Account API
  slug: llm-broker-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-account-api-openapi.yml
- filename: llm-broker-net-account-payment-api-openapi.yml
  format: yaml
  label: LLM Broker Account & payment API
  slug: llm-broker-net-account-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-account-payment-api-openapi.yml
- filename: llm-broker-net-chat-api-openapi.yml
  format: yaml
  label: LLM Broker Chat API
  slug: llm-broker-net-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-chat-api-openapi.yml
- filename: llm-broker-net-models-api-openapi.yml
  format: yaml
  label: LLM Broker Models API
  slug: llm-broker-net-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-models-api-openapi.yml
- filename: llm-broker-net-openai-compatible-api-openapi.yml
  format: yaml
  label: LLM Broker Open AI Compatible API
  slug: llm-broker-net-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-openai-compatible-api-openapi.yml
- filename: llm-broker-net-routing-api-openapi.yml
  format: yaml
  label: LLM Broker Routing API
  slug: llm-broker-net-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-routing-api-openapi.yml
- filename: llm-broker-net-status-api-openapi.yml
  format: yaml
  label: LLM Broker Status API
  slug: llm-broker-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-status-api-openapi.yml
- filename: llm-broker-net-video-api-openapi.yml
  format: yaml
  label: LLM Broker Video API
  slug: llm-broker-net-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-broker-net/openapi/llm-broker-net-video-api-openapi.yml
consequence_counts:
  physical: 4
  read: 10
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LLM Broker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/broker/accounts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/broker/billing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/broker/card
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/broker/card
operation_count: 22
overview: 'LLM Broker exposes 22 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 8 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LLM Broker
provider_slug: llm-broker-net
slug: llm-broker-net-agentic-access
source_filename: llm-broker-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/llm-broker-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 12\n    connected: 10\n  by_consequence:\n    write: 8\n    physical: 4\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/audio/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/accounts\n  method: post\n  operationId: AstrionWeb.BrokerApiController.create_account\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/accounts/{session_id}\n  method: get\n  operationId: AstrionWeb.BrokerApiController.account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broker/billing\n  method:\
  \ get\n  operationId: AstrionWeb.BrokerApiController.billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broker/billing\n  method: patch\n  operationId: AstrionWeb.BrokerApiController.update_billing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/card\n  method: delete\n  operationId: AstrionWeb.BrokerApiController.card_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/card\n  method: post\n  operationId: AstrionWeb.BrokerApiController.card_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/currencies\n  method: get\n  operationId: AstrionWeb.BrokerApiController.currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broker/feedback\n  method: post\n  operationId: reportOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/broker/models\n  method: get\n  operationId: AstrionWeb.BrokerApiController.models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broker/recommend\n  method: get\n  operationId: AstrionWeb.BrokerApiController.recommend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/broker/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/videos/{id}/content\n  method: get\n  operationId: getVideoContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/llm-broker-net/agentic-access/llm-broker-net-agentic-access.yml
summary_line: 22 operations · 12 acting
tags:
- Company
---
