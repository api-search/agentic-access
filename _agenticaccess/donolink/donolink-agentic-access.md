---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: donolink-activity-api-openapi.yml
  format: yaml
  label: DonoLink Activity API
  slug: donolink-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-activity-api-openapi.yml
- filename: donolink-alerts-api-openapi.yml
  format: yaml
  label: DonoLink Alerts API
  slug: donolink-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-alerts-api-openapi.yml
- filename: donolink-bot-api-openapi.yml
  format: yaml
  label: DonoLink Bot API
  slug: donolink-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-bot-api-openapi.yml
- filename: donolink-me-api-openapi.yml
  format: yaml
  label: DonoLink Me API
  slug: donolink-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-me-api-openapi.yml
- filename: donolink-stats-api-openapi.yml
  format: yaml
  label: DonoLink Stats API
  slug: donolink-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-stats-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  safety-critical: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: DonoLink Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /alerts/wachtrij
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /bot/music
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alerts/test
operation_count: 10
overview: 'DonoLink exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 2 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DonoLink
provider_slug: donolink
slug: donolink-agentic-access
source_filename: donolink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/donolink-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    write: 2\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity\n  method: get\n  operationId: listActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot\n  method: get\n\
  \  operationId: getBotConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot\n  method: put\n  operationId: replaceBotConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bot/music\n  method: get\n  operationId: getBotMusic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot/music\n  method: post\n  operationId: changeBotMusic\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /alerts/wachtrij\n  method: post\n  operationId: controlAlertQueue\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /alerts/replay\n  method: post\n  operationId: replayDonationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alerts/test\n  method: post\n  operationId: sendTestAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats/totaal\n  method: get\n  operationId: getDonationTotal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/donolink/agentic-access/donolink-agentic-access.yml
summary_line: 10 operations · 5 acting · 2 human-in-the-loop
tags:
- Company
- Streaming
- Donations
- Europe
---
