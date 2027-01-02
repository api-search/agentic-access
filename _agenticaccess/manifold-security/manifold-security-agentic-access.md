---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: manifold-security-cost-api-openapi.yml
  format: yaml
  label: Manifold Security Cost API
  slug: manifold-security-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-cost-api-openapi.yml
- filename: manifold-security-devices-api-openapi.yml
  format: yaml
  label: Manifold Security Devices API
  slug: manifold-security-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-devices-api-openapi.yml
- filename: manifold-security-governance-api-openapi.yml
  format: yaml
  label: Manifold Security Governance API
  slug: manifold-security-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-governance-api-openapi.yml
- filename: manifold-security-threats-api-openapi.yml
  format: yaml
  label: Manifold Security Threats API
  slug: manifold-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-threats-api-openapi.yml
consequence_counts:
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Manifold Security Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Manifold Security exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Manifold Security
provider_slug: manifold-security
slug: manifold-security-agentic-access
source_filename: manifold-security-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/manifold-security-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 7\n    connected: 10\n  by_consequence:\n    write: 7\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /governance/policies\n  method: post\n  operationId: createGovernancePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:policies\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/policies\n  method: get\n  operationId: listGovernancePolicies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:policies\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/policies/{policyId}\n  method: get\n  operationId: getGovernancePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:policies\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/policies/{policyId}\n  method: patch\n  operationId: updateGovernancePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:policies\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/policies/{policyId}\n  method: delete\n  operationId: deleteGovernancePolicy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - write:policies\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threats/detection-rules\n  method: get\n  operationId: listThreatDetectionRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:threats\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threats/detection-rules/{ruleId}\n  method: get\n  operationId: getThreatDetectionRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:threats\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threats/detection-rules/{ruleId}\n  method: patch\n  operationId: updateThreatDetectionRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - write:threats\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cost/rates\n  method: get\n  operationId: listNegotiatedRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:org\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cost/rates\n  method: post\n  operationId: createNegotiatedRate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:org\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cost/rates/{rateId}\n  method: get\n  operationId: getNegotiatedRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - read:org\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cost/rates/{rateId}\n  method: put\n  operationId: updateNegotiatedRate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:org\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cost/rates/{rateId}\n  method: delete\n  operationId: deleteNegotiatedRate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:org\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cost/list-prices\n  method: get\n  operationId: getListPrice\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read:org\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cost/models\n  method: get\n  operationId: listCostModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:org\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cost/budget-policies\n  method: get\n  operationId: listBudgetPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:org\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/groups\n  method: get\n  operationId: listDeviceGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:fleet\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/manifold-security/agentic-access/manifold-security-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- AI Agents
- AI Security
- Runtime Security
- Agent Governance
- MCP
- Cybersecurity
- Endpoint Security
- Enterprise Security
---
