---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 13
api_specs:
- filename: mailwarm-account-api-openapi.yml
  format: yaml
  label: Mailwarm Account API
  slug: mailwarm-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-account-api-openapi.yml
- filename: mailwarm-campaigns-api-openapi.yml
  format: yaml
  label: Mailwarm Campaigns API
  slug: mailwarm-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-campaigns-api-openapi.yml
- filename: mailwarm-connection-api-openapi.yml
  format: yaml
  label: Mailwarm Connection API
  slug: mailwarm-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-connection-api-openapi.yml
- filename: mailwarm-content-api-openapi.yml
  format: yaml
  label: Mailwarm Content API
  slug: mailwarm-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-content-api-openapi.yml
- filename: mailwarm-deliverability-api-openapi.yml
  format: yaml
  label: Mailwarm Deliverability API
  slug: mailwarm-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-deliverability-api-openapi.yml
- filename: mailwarm-inbox-providers-api-openapi.yml
  format: yaml
  label: Mailwarm Inbox providers API
  slug: mailwarm-inbox-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-inbox-providers-api-openapi.yml
- filename: mailwarm-meta-api-openapi.yml
  format: yaml
  label: Mailwarm Meta API
  slug: mailwarm-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-meta-api-openapi.yml
- filename: mailwarm-schedule-api-openapi.yml
  format: yaml
  label: Mailwarm Schedule API
  slug: mailwarm-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-schedule-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mailwarm Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /campaigns/{campaign_id}/schedule/reset
operation_count: 27
overview: 'Mailwarm exposes 27 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mailwarm
provider_slug: mailwarm
slug: mailwarm-agentic-access
source_filename: mailwarm-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/mailwarm-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 13\n    acting: 14\n  by_consequence:\n    read: 13\n    write: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}\n  method: patch\n  operationId: updateCampaign\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/activate\n  method: post\n  operationId: activateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connection-options\n  method: get\n  operationId: listConnectionOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/connection\n  method: post\n  operationId: connectCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:credentials\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/schedule\n  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/schedule\n  method: put\n  operationId: applySchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/schedule/reset\n  method: post\n  operationId: resetSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /schedule/plan\n  method: post\n  operationId: planSchedule\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/provider-weights\n  method: get\n  operationId: getProviderWeights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/provider-weights\n  method: put\n  operationId: setProviderWeights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contents\n  method: get\n  operationId: listContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /contents\n  method: post\n  operationId: createContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contents/{content_id}\n  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contents/{content_id}\n  method: patch\n  operationId: updateContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contents/{content_id}\n  method: delete\n  operationId: deleteContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/content-strategy\n  method: get\n  operationId: getContentStrategy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/content-strategy\n  method: put\n  operationId: setContentStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/spam-score\n  method: get\n  operationId: getSpamScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/domain-report\n  method: get\n  operationId: getDomainReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign_id}/domain-report/refresh\n  method: post\n  operationId: refreshDomainReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/domain-report/dkim-selectors\n  method: put\n  operationId: setDkimSelectors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - platform:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mailwarm/agentic-access/mailwarm-agentic-access.yml
summary_line: 27 operations · 14 acting · 1 human-in-the-loop
tags:
- Company
- Email
- Email Deliverability
- Email Warm-up
- Sender Reputation
- Spam Prevention
- Y Combinator
---
