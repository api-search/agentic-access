---
acting_count: 12
action_class_counts:
  acting: 12
api_specs:
- filename: vrsai-tech-decision-optimization-api-openapi.yml
  format: yaml
  label: vrsai Decision Optimization API
  slug: vrsai-tech-decision-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-decision-optimization-api-openapi.yml
- filename: vrsai-tech-invoice-matching-api-openapi.yml
  format: yaml
  label: vrsai Invoice Matching API
  slug: vrsai-tech-invoice-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-invoice-matching-api-openapi.yml
- filename: vrsai-tech-package-security-api-openapi.yml
  format: yaml
  label: vrsai Package Security API
  slug: vrsai-tech-package-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-package-security-api-openapi.yml
- filename: vrsai-tech-payout-preflight-api-openapi.yml
  format: yaml
  label: vrsai Payout Preflight API
  slug: vrsai-tech-payout-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-payout-preflight-api-openapi.yml
- filename: vrsai-tech-sql-api-openapi.yml
  format: yaml
  label: vrsai Sql API
  slug: vrsai-tech-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-sql-api-openapi.yml
- filename: vrsai-tech-open-api-api-openapi.yml
  format: yaml
  label: vrsai Open API
  slug: vrsai-tech-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vrsai-tech/openapi/vrsai-tech-open-api-api-openapi.yml
consequence_counts:
  physical: 4
  safety-critical: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: vrsai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/capabilities/sql_preflight
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/capabilities/sql_preflight
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capabilities/invoice_match
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capabilities/invoice_match
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capabilities/payout_preflight
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capabilities/payout_preflight
operation_count: 12
overview: 'vrsai exposes 12 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 write, 4 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: vrsai
provider_slug: vrsai-tech
slug: vrsai-tech-agentic-access
source_filename: vrsai-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/openapi.json, openapi/vrsai-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 12\n  by_consequence:\n    write: 6\n    safety-critical: 2\n    physical: 4\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/capabilities/openapi_agent_readiness\n  method: post\n  operationId: openapi_agent_readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/sql_preflight\n  method: post\n\
  \  operationId: sql_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/capabilities/invoice_match\n  method: post\n  operationId: invoice_match\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/payout_preflight\n  method: post\n  operationId: payout_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/decision_optimization\n  method: post\n  operationId: decision_optimization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/package_install_preflight\n  method: post\n  operationId: package_install_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/openapi_agent_readiness\n\
  \  method: post\n  operationId: openapi_agent_readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/sql_preflight\n  method: post\n  operationId: sql_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/capabilities/invoice_match\n  method: post\n  operationId: invoice_match\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/payout_preflight\n  method: post\n  operationId: payout_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/decision_optimization\n  method: post\n  operationId: decision_optimization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities/package_install_preflight\n  method:\
  \ post\n  operationId: package_install_preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vrsai-tech/agentic-access/vrsai-tech-agentic-access.yml
summary_line: 12 operations · 12 acting · 2 human-in-the-loop
tags:
- Machine Commerce
- Infrastructure
- Autonomous Systems
- Payments
---
