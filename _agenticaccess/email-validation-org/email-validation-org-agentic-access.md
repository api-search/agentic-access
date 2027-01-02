---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 13
api_specs:
- filename: email-validation-org-a2a-api-openapi.yml
  format: yaml
  label: Email-Validation.org A2A API
  slug: email-validation-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-a2a-api-openapi.yml
- filename: email-validation-org-account-api-openapi.yml
  format: yaml
  label: Email-Validation.org Account API
  slug: email-validation-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-account-api-openapi.yml
- filename: email-validation-org-bulk-jobs-api-openapi.yml
  format: yaml
  label: Email-Validation.org Bulk jobs API
  slug: email-validation-org-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-bulk-jobs-api-openapi.yml
- filename: email-validation-org-mcp-api-openapi.yml
  format: yaml
  label: Email-Validation.org MCP API
  slug: email-validation-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-mcp-api-openapi.yml
- filename: email-validation-org-service-api-openapi.yml
  format: yaml
  label: Email-Validation.org Service API
  slug: email-validation-org-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-service-api-openapi.yml
- filename: email-validation-org-validation-api-openapi.yml
  format: yaml
  label: Email-Validation.org Validation API
  slug: email-validation-org-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-validation-api-openapi.yml
consequence_counts:
  read: 13
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Email-Validation.org Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Email-Validation.org exposes 18 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Email-Validation.org
provider_slug: email-validation-org
slug: email-validation-org-agentic-access
source_filename: email-validation-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/email-validation-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 13\n    acting: 5\n  by_consequence:\n    read: 13\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/validate\n  method: get\n  operationId: validateEmailQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/validate\n  method: post\n  operationId: validateEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method:\
  \ get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk\n  method: post\n  operationId: createBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bulk/{id}\n  method: get\n  operationId: getBulkJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk/{id}\n  method: delete\n  operationId: cancelBulkJob\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bulk/{id}/start\n  method: post\n  operationId: startBulkJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bulk/{id}/results\n  method: get\n  operationId: getBulkJobResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getServiceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/latency\n  method: get\n  operationId: testLatency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.yaml\n  method: get\n  operationId: getOpenApiDocumentYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: a2aRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: get\n  operationId: a2aGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/email-validation-org/agentic-access/email-validation-org-agentic-access.yml
summary_line: 18 operations · 5 acting
tags:
- Company
- Email
- Validation
- Verification
---
