---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: meridary-com-agent-api-openapi.yml
  format: yaml
  label: Meridary Agent API
  slug: meridary-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meridary-com/openapi/meridary-com-agent-api-openapi.yml
- filename: meridary-com-calculators-api-openapi.yml
  format: yaml
  label: Meridary Calculators API
  slug: meridary-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meridary-com/openapi/meridary-com-calculators-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Meridary Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/checkout
operation_count: 17
overview: 'Meridary exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Meridary
provider_slug: meridary-com
slug: meridary-com-agentic-access
source_filename: meridary-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/meridary-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/calculators/rmd\n  method: post\n  operationId: calculateRmd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculators/retirement-readiness\n  method: post\n  operationId: assessRetirementReadiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/offer\n  method: get\n  operationId: getAgentOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/access\n  method: get\n  operationId: getAgentAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/checkout\n  method: post\n  operationId: startAgentCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - agent:checkout\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/agent/current-finances\n  method: get\n  operationId: getAgentCurrentFinances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:plans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/current-finances\n  method: put\n  operationId: setAgentCurrentFinances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:plans:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/current-finances\n  method: delete\n  operationId: deleteAgentCurrentFinances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:plans:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/account\n  method: delete\n  operationId: deleteAgentAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:account:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/plans\n  method: get\n  operationId: listAgentPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:plans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/plans\n  method: post\n  operationId: createAgentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:plans:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/plans/{id}\n  method: get\n  operationId: getAgentPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:plans:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/plans/{id}\n  method: patch\n  operationId: updateAgentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:plans:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/plans/{id}\n  method: delete\n  operationId: deleteAgentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    scope:\n    - agent:plans:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/analyses/projection\n  method: post\n  operationId: runAgentProjection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:analysis\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/analyses/compare\n  method: post\n  operationId: compareAgentPlans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent:analysis\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/agent/analyses/retirement-age\n  method: post\n  operationId: findAgentRetirementAge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agent:analysis\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/meridary-com/agentic-access/meridary-com-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Finance
- Retirement
- Planning
- Calculator
- Software-as-a-Service
---
