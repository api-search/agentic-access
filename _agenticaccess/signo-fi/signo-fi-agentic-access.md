---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 12
api_specs:
- filename: signo-fi-account-api-openapi.yml
  format: yaml
  label: Signo Account API
  slug: signo-fi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-account-api-openapi.yml
- filename: signo-fi-agents-api-openapi.yml
  format: yaml
  label: Signo Agents API
  slug: signo-fi-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-agents-api-openapi.yml
- filename: signo-fi-create-an-agent-api-openapi.yml
  format: yaml
  label: Signo Create an agent API
  slug: signo-fi-create-an-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-create-an-agent-api-openapi.yml
- filename: signo-fi-execution-api-openapi.yml
  format: yaml
  label: Signo Execution API
  slug: signo-fi-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-execution-api-openapi.yml
- filename: signo-fi-partner-surfaces-api-openapi.yml
  format: yaml
  label: Signo Partner surfaces API
  slug: signo-fi-partner-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-partner-surfaces-api-openapi.yml
- filename: signo-fi-planning-api-openapi.yml
  format: yaml
  label: Signo Planning API
  slug: signo-fi-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-planning-api-openapi.yml
- filename: signo-fi-positions-api-openapi.yml
  format: yaml
  label: Signo Positions API
  slug: signo-fi-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-positions-api-openapi.yml
- filename: signo-fi-shield-api-openapi.yml
  format: yaml
  label: Signo Shield API
  slug: signo-fi-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-shield-api-openapi.yml
- filename: signo-fi-telegram-api-openapi.yml
  format: yaml
  label: Signo Telegram API
  slug: signo-fi-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-telegram-api-openapi.yml
- filename: signo-fi-webhook-delivery-api-openapi.yml
  format: yaml
  label: Signo Webhook delivery API
  slug: signo-fi-webhook-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-webhook-delivery-api-openapi.yml
consequence_counts:
  read: 12
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Signo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Signo exposes 27 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Signo
provider_slug: signo-fi
slug: signo-fi-agentic-access
source_filename: signo-fi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/signo-fi-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 15\n    connected: 12\n  by_consequence:\n    write: 15\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /agent-drafts\n  method: post\n  operationId: draftAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intent\n  method: post\n  operationId: createIntent\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plan\n  method: post\n  operationId: createPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /steps/reencode\n  method: post\n  operationId: reencodeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /simulate\n  method: post\n  operationId: simulateSteps\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-catalog\n  method: get\n  operationId: listAgentCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surfaces/resolve\n  method: post\n  operationId: resolvePartnerSurface\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surfaces/activate\n  method: post\n  operationId: activatePartnerSurface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surfaces/review\n  method: post\n  operationId: createSurfaceReviewExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: post\n  operationId: createAgent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}\n  method: patch\n  operationId: updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /agents/{id}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}/test\n  method: post\n  operationId: testFireAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-events\n  method: get\n  operationId: listAgentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints\n  method: post\n  operationId:\
  \ createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints/{id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /positions\n  method: get\n  operationId: listPositions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telegram/link-status\n  method: get\n  operationId: getTelegramLinkStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shield/proposals\n  method: post\n  operationId: draftShieldPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shield/proposals/{id}\n  method: get\n  operationId: getShieldProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shield/proposals/{id}/permission\n  method: get\n  operationId: getShieldPermission\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shield/proposals/{id}/runs\n  method: get\n  operationId: listShieldRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/signo-fi/agentic-access/signo-fi-agentic-access.yml
summary_line: 27 operations · 15 acting
tags:
- DeFi
- Artificial Intelligence
- Monitoring
- Automation
- Finance
---
