---
acting_count: 8
action_class_counts:
  acting: 8
api_specs:
- filename: getkin-io-check-checkout-api-openapi.yml
  format: yaml
  label: GetKin Check Checkout API
  slug: getkin-io-check-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-checkout-api-openapi.yml
- filename: getkin-io-check-mcp-server-api-openapi.yml
  format: yaml
  label: GetKin Check Mcp Server API
  slug: getkin-io-check-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-mcp-server-api-openapi.yml
- filename: getkin-io-check-page-api-openapi.yml
  format: yaml
  label: GetKin Check Page API
  slug: getkin-io-check-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-page-api-openapi.yml
- filename: getkin-io-check-payee-api-openapi.yml
  format: yaml
  label: GetKin Check Payee API
  slug: getkin-io-check-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-payee-api-openapi.yml
- filename: getkin-io-check-x402-endpoint-api-openapi.yml
  format: yaml
  label: GetKin Check X402 Endpoint API
  slug: getkin-io-check-x402-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-x402-endpoint-api-openapi.yml
- filename: getkin-io-report-missing-api-openapi.yml
  format: yaml
  label: GetKin Report Missing API
  slug: getkin-io-report-missing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-report-missing-api-openapi.yml
- filename: getkin-io-scan-tool-definitions-api-openapi.yml
  format: yaml
  label: GetKin Scan Tool Definitions API
  slug: getkin-io-scan-tool-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-scan-tool-definitions-api-openapi.yml
- filename: getkin-io-verify-report-api-openapi.yml
  format: yaml
  label: GetKin Verify Report API
  slug: getkin-io-verify-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-verify-report-api-openapi.yml
consequence_counts:
  physical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GetKin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/check_checkout
operation_count: 8
overview: 'GetKin exposes 8 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 write and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetKin
provider_slug: getkin-io
slug: getkin-io-agentic-access
source_filename: getkin-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/getkin-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 8\n  by_consequence:\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check_mcp_server\n  method: post\n  operationId: check_mcp_server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check_x402_endpoint\n  method: post\n  operationId: check_x402_endpoint\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scan_tool_definitions\n  method: post\n  operationId: scan_tool_definitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check_page\n  method: post\n  operationId: check_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check_payee\n  method: post\n  operationId: check_payee\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check_checkout\n  method: post\n  operationId: check_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify_report\n  method: post\n  operationId: verify_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/report_missing\n  method: post\n  operationId: report_missing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getkin-io/agentic-access/getkin-io-agentic-access.yml
summary_line: 8 operations · 8 acting
tags:
- Company
- AI Agents
- MCP
- Security
- Trust
- x402
- Payments
- Prompt Injection
---
