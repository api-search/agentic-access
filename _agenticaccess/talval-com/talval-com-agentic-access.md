---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: talval-com-agent-api-openapi.yml
  format: yaml
  label: Talval Agent API
  slug: talval-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talval-com/openapi/talval-com-agent-api-openapi.yml
- filename: talval-com-daily-api-openapi.yml
  format: yaml
  label: Talval Daily API
  slug: talval-com-daily-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talval-com/openapi/talval-com-daily-api-openapi.yml
- filename: talval-com-learn-feed-api-openapi.yml
  format: yaml
  label: Talval Learn Feed API
  slug: talval-com-learn-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talval-com/openapi/talval-com-learn-feed-api-openapi.yml
- filename: talval-com-superinvestors-api-openapi.yml
  format: yaml
  label: Talval Superinvestors API
  slug: talval-com-superinvestors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talval-com/openapi/talval-com-superinvestors-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Talval Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/subscriptions/checkout-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/subscriptions/checkout-link
operation_count: 20
overview: 'Talval exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 8 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Talval
provider_slug: talval-com
slug: talval-com-agentic-access
source_filename: talval-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/openapi.json, openapi/talval-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 10\n    acting: 10\n  by_consequence:\n    read: 10\n    write: 8\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/daily\n  method: get\n  operationId: getStocksOfTheWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/superinvestors\n  method: get\n  operationId: listSuperinvestors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /learn-feed\n  method: get\n  operationId: getLearnGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/reports/{ticker}\n  method: get\n  operationId: buyResearchReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/reports/{ticker}/pdf\n  method: get\n  operationId: buyResearchReportPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/access/premium/month\n  method: post\n  operationId: buyPremiumMonthPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/premium/year\n  method: post\n  operationId: buyPremiumYearPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/pro/month\n  method: post\n  operationId: buyProMonthPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/pro/year\n  method: post\n  operationId: buyProYearPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/subscriptions/checkout-link\n  method: post\n  operationId: getSubscriptionCheckoutLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/daily\n  method: get\n  operationId: getStocksOfTheWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/superinvestors\n  method: get\n  operationId: listSuperinvestors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /learn-feed\n  method: get\n  operationId: getLearnGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/reports/{ticker}\n  method: get\n  operationId: buyResearchReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/reports/{ticker}/pdf\n  method: get\n  operationId: buyResearchReportPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/access/premium/month\n  method: post\n  operationId: buyPremiumMonthPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/premium/year\n  method: post\n  operationId: buyPremiumYearPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/pro/month\n  method: post\n  operationId: buyProMonthPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/access/pro/year\n  method: post\n  operationId: buyProYearPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/subscriptions/checkout-link\n  method: post\n  operationId: getSubscriptionCheckoutLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/talval-com/agentic-access/talval-com-agentic-access.yml
summary_line: 20 operations · 10 acting
tags:
- Finance
- Stock Research
- Value Investing
- Financial Data
- Analytics
---
