---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 13
api_specs:
- filename: robutler-ai-access-tokens-api-openapi.yml
  format: yaml
  label: Robutler Access Tokens API
  slug: robutler-ai-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-access-tokens-api-openapi.yml
- filename: robutler-ai-agents-api-openapi.yml
  format: yaml
  label: Robutler Agents API
  slug: robutler-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-agents-api-openapi.yml
- filename: robutler-ai-auth-api-openapi.yml
  format: yaml
  label: Robutler Auth API
  slug: robutler-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-auth-api-openapi.yml
- filename: robutler-ai-chat-api-openapi.yml
  format: yaml
  label: Robutler Chat API
  slug: robutler-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-chat-api-openapi.yml
- filename: robutler-ai-discovery-api-openapi.yml
  format: yaml
  label: Robutler Discovery API
  slug: robutler-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-discovery-api-openapi.yml
- filename: robutler-ai-domains-api-openapi.yml
  format: yaml
  label: Robutler Domains API
  slug: robutler-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-domains-api-openapi.yml
- filename: robutler-ai-integrations-api-openapi.yml
  format: yaml
  label: Robutler Integrations API
  slug: robutler-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-integrations-api-openapi.yml
- filename: robutler-ai-payments-api-openapi.yml
  format: yaml
  label: Robutler Payments API
  slug: robutler-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-payments-api-openapi.yml
consequence_counts:
  physical: 3
  read: 13
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Robutler Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/delegate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/lock
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments/settle
operation_count: 31
overview: 'Robutler exposes 31 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Robutler
provider_slug: robutler-ai
slug: robutler-ai-agentic-access
source_filename: robutler-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/robutler-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 13\n    acting: 18\n  by_consequence:\n    read: 13\n    write: 15\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}\n  method: patch\n  operationId: updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/agents/{id}/username\n  method: get\n  operationId: getAgentUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}/username\n  method: put\n  operationId: setAgentUsername\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}/api-key\n  method: get\n  operationId: getAgentApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}/api-key\n  method: post\n  operationId: createAgentApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}/revisions\n  method: get\n  operationId: listAgentRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}/chat/completions\n  method: post\n  operationId: chatCompletionsOpenaicompatible\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}/uamp\n  method: post\n  operationId: uampMessaging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}/integrations\n  method: get\n  operationId: listAgentIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{id}/integrations\n  method: post\n  operationId: addIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{id}/content\n  method: get\n  operationId: listAgentContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domains\n  method: get\n\
  \  operationId: listDomainVerifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domains\n  method: post\n  operationId: initiateDomainVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/domains/{id}/check\n  method: post\n  operationId: checkDomainVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/lock\n  method: post\n  operationId: lockCredits\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/settle\n  method: post\n  operationId: settleCharges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/delegate\n  method: post\n  operationId: delegateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/jwks.json\n  method: get\n  operationId: jwksEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discovery\n  method: post\n  operationId: discoverySearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/discovery/agents\n  method: get\n  operationId: discoverAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intents/search\n  method: post\n  operationId: searchIntents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intents/create\n  method: post\n  operationId: registerIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intents/subscribe\n  method: post\n  operationId: subscribeToIntents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intents/subscribe\n  method: get\n  operationId: listIntentSubscriptions\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intents/subscribe\n  method: delete\n  operationId: cancelIntentSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/access-tokens\n  method: get\n  operationId: listAccessTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/access-tokens\n  method: post\n  operationId: createAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/robutler-ai/agentic-access/robutler-ai-agentic-access.yml
summary_line: 31 operations · 18 acting
tags:
- Artificial Intelligence
- Platform
- Marketplace
- Remix
- Beta
---
