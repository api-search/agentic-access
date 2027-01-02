---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 21
api_specs:
- filename: zigpoll-com-account-api-openapi.yml
  format: yaml
  label: Zigpoll Account API
  slug: zigpoll-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-account-api-openapi.yml
- filename: zigpoll-com-accounts-api-openapi.yml
  format: yaml
  label: Zigpoll Accounts API
  slug: zigpoll-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-accounts-api-openapi.yml
- filename: zigpoll-com-commit-api-openapi.yml
  format: yaml
  label: Zigpoll Commit API
  slug: zigpoll-com-commit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-commit-api-openapi.yml
- filename: zigpoll-com-emails-api-openapi.yml
  format: yaml
  label: Zigpoll Emails API
  slug: zigpoll-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-emails-api-openapi.yml
- filename: zigpoll-com-generate-survey-link-api-openapi.yml
  format: yaml
  label: Zigpoll Generate Survey Link API
  slug: zigpoll-com-generate-survey-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-generate-survey-link-api-openapi.yml
- filename: zigpoll-com-insights-api-openapi.yml
  format: yaml
  label: Zigpoll Insights API
  slug: zigpoll-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-insights-api-openapi.yml
- filename: zigpoll-com-me-api-openapi.yml
  format: yaml
  label: Zigpoll Me API
  slug: zigpoll-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-me-api-openapi.yml
- filename: zigpoll-com-participants-api-openapi.yml
  format: yaml
  label: Zigpoll Participants API
  slug: zigpoll-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-participants-api-openapi.yml
- filename: zigpoll-com-poll-api-openapi.yml
  format: yaml
  label: Zigpoll Poll API
  slug: zigpoll-com-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-poll-api-openapi.yml
- filename: zigpoll-com-polls-api-openapi.yml
  format: yaml
  label: Zigpoll Polls API
  slug: zigpoll-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-polls-api-openapi.yml
- filename: zigpoll-com-research-api-openapi.yml
  format: yaml
  label: Zigpoll Research API
  slug: zigpoll-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-research-api-openapi.yml
- filename: zigpoll-com-responses-api-openapi.yml
  format: yaml
  label: Zigpoll Responses API
  slug: zigpoll-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-responses-api-openapi.yml
- filename: zigpoll-com-send-email-api-openapi.yml
  format: yaml
  label: Zigpoll Send Email API
  slug: zigpoll-com-send-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-email-api-openapi.yml
- filename: zigpoll-com-send-sms-api-openapi.yml
  format: yaml
  label: Zigpoll Send Sms API
  slug: zigpoll-com-send-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-sms-api-openapi.yml
- filename: zigpoll-com-slide-api-openapi.yml
  format: yaml
  label: Zigpoll Slide API
  slug: zigpoll-com-slide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slide-api-openapi.yml
- filename: zigpoll-com-slides-api-openapi.yml
  format: yaml
  label: Zigpoll Slides API
  slug: zigpoll-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slides-api-openapi.yml
- filename: zigpoll-com-webhooks-api-openapi.yml
  format: yaml
  label: Zigpoll Webhooks API
  slug: zigpoll-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zigpoll Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send-email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send-sms
operation_count: 37
overview: 'Zigpoll exposes 37 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 14 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zigpoll
provider_slug: zigpoll-com
slug: zigpoll-com-agentic-access
source_filename: zigpoll-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zigpoll-com-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 21\n    acting: 16\n  by_consequence:\n    read: 21\n    write: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate-survey-link\n  method: post\n  operationId: generateSurveyLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /participants\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /poll/action-logic\n  method: get\n  operationId: getPollActionLogic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/action-logic\n\
  \  method: post\n  operationId: setPollActionLogic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /poll/attribution\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/devices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/locations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/metadata\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/patterns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/slides/reorder\n  method: post\n  operationId: reorderSlides\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /poll/translations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/translations/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /poll/trends\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poll/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polls\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/cancel\n  method: post\n  operationId: cancelSyntheticResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /research/duplicate\n  method: post\n  operationId: duplicatePollForResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /research/start\n  method: post\n  operationId: startSyntheticResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /research/status\n  method: get\n  operationId: getSyntheticResearchStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /send-email\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /send-sms\n  method: post\n  operationId: sendSms\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /slide\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /slide\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /slide/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /slides\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zigpoll-com/agentic-access/zigpoll-com-agentic-access.yml
summary_line: 37 operations · 16 acting
tags:
- Surveys
- E-Commerce
- Shopify
- Customer Feedback
- Analytics
---
