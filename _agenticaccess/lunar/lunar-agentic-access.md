---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: lunar-configuration-api-openapi.yml
  format: yaml
  label: Lunar Configuration API
  slug: lunar-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-configuration-api-openapi.yml
- filename: lunar-discovery-api-openapi.yml
  format: yaml
  label: Lunar Discovery API
  slug: lunar-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-discovery-api-openapi.yml
- filename: lunar-doctor-api-openapi.yml
  format: yaml
  label: Lunar Doctor API
  slug: lunar-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-doctor-api-openapi.yml
- filename: lunar-flows-api-openapi.yml
  format: yaml
  label: Lunar Flows API
  slug: lunar-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-flows-api-openapi.yml
- filename: lunar-handshake-api-openapi.yml
  format: yaml
  label: Lunar Handshake API
  slug: lunar-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-handshake-api-openapi.yml
- filename: lunar-policies-api-openapi.yml
  format: yaml
  label: Lunar Policies API
  slug: lunar-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-policies-api-openapi.yml
- filename: lunar-health-api-openapi.yml
  format: yaml
  label: Lunar Health API
  slug: lunar-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-health-api-openapi.yml
- filename: lunar-proxy-api-openapi.yml
  format: yaml
  label: Lunar Proxy API
  slug: lunar-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lunar/openapi/lunar-proxy-api-openapi.yml
consequence_counts:
  read: 8
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lunar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Lunar exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lunar
provider_slug: lunar
slug: lunar-agentic-access
source_filename: lunar-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lunar-configuration-api-openapi.yml, openapi/lunar-discovery-api-openapi.yml,\n  openapi/lunar-doctor-api-openapi.yml, openapi/lunar-flows-api-openapi.yml, openapi/lunar-handshake-api-openapi.yml,\n  openapi/lunar-health-api-openapi.yml, openapi/lunar-policies-api-openapi.yml, openapi/lunar-proxy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 12\n    connected: 8\n  by_consequence:\n    write: 12\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /configuration\n  method: post\n  operationId: applyConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discover\n  method: get\n  operationId: getDiscoveryState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /remedy_stats\n  method: get\n  operationId: getRemedyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /doctor\n  method: get\n  operationId: getDoctorReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /load_flows\n  method: post\n  operationId: loadFlows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate_flows\n  method: post\n  operationId: validateFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apply_flows\n  method: put\n  operationId: applyFlows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apply_flows\n  method: post\n  operationId: postApplyFlows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /on_haproxy_error\n  method: put\n  operationId: reportHAProxyError\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handshake\n  method: get\n  operationId: getHandshake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthcheck\n  method: get\n  operationId: getHealthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apply_policies\n  method: post\n  operationId: applyPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate_policies\n  method: post\n  operationId: validatePolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revert_to_diagnosis_free\n  method: post\n  operationId: revertToDiagnosisFree\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /revert_to_last_loaded\n  method: post\n  operationId: revertToLastLoaded\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: get\n  operationId: proxyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{path}\n  method: post\n  operationId: proxyPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: put\n  operationId: proxyPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{path}\n  method: delete\n  operationId: proxyDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{path}\n  method: patch\n  operationId: proxyPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lunar/agentic-access/lunar-agentic-access.yml
summary_line: 20 operations · 12 acting
tags:
- API Management
- API Gateway
- AI Gateway
- MCP Gateway
- Rate Limiting
- Quota Enforcement
- API Monetization
- Traffic Management
- API Governance
- Cost Controls
- Observability
---
