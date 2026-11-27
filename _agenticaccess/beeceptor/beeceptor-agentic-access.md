---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 11
api_specs:
- filename: beeceptor-endpoint-settings-api-openapi.yml
  format: yaml
  label: Beeceptor Endpoint Settings API
  slug: beeceptor-endpoint-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-endpoint-settings-api-openapi.yml
- filename: beeceptor-mock-rules-api-openapi.yml
  format: yaml
  label: Beeceptor Mock Rules API
  slug: beeceptor-mock-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-mock-rules-api-openapi.yml
- filename: beeceptor-request-history-api-openapi.yml
  format: yaml
  label: Beeceptor Request History API
  slug: beeceptor-request-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-request-history-api-openapi.yml
- filename: beeceptor-state-store-api-openapi.yml
  format: yaml
  label: Beeceptor State Store API
  slug: beeceptor-state-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeceptor/openapi/beeceptor-state-store-api-openapi.yml
consequence_counts:
  read: 11
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Beeceptor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Beeceptor exposes 29 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Beeceptor
provider_slug: beeceptor
slug: beeceptor-agentic-access
source_filename: beeceptor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/beeceptor-endpoint-settings-api-openapi.yml, openapi/beeceptor-mock-rules-api-openapi.yml,\n  openapi/beeceptor-request-history-api-openapi.yml, openapi/beeceptor-state-store-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 11\n    acting: 18\n  by_consequence:\n    read: 11\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/endpoints/{endpoint}/settings\n  method: get\n  operationId: getV2EndpointsByEndpointSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/settings\n  method:\
  \ patch\n  operationId: patchV2EndpointsByEndpointSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/specs\n  method: get\n  operationId: getV2EndpointsByEndpointSpecs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/specs\n  method: post\n  operationId: postV2EndpointsByEndpointSpecs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/specs\n\
  \  method: delete\n  operationId: deleteV2EndpointsByEndpointSpecs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/jobs/{jobId}\n  method: get\n  operationId: getV2EndpointsByEndpointJobsByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/mtls/certificates\n  method: get\n  operationId: getV2EndpointsByEndpointMtlsCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/mtls/certificates\n  method: post\n  operationId: postV2EndpointsByEndpointMtlsCertificates\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/mtls/certificates/{certId}\n  method: delete\n  operationId: deleteV2EndpointsByEndpointMtlsCertificatesByCertId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules\n  method: get\n  operationId: getV2EndpointsByEndpointRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/rules\n  method: post\n\
  \  operationId: postV2EndpointsByEndpointRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules\n  method: put\n  operationId: putV2EndpointsByEndpointRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules\n  method: delete\n  operationId: deleteV2EndpointsByEndpointRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules/reorder\n  method: post\n  operationId: postV2EndpointsByEndpointRulesReorder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules/{ruleId}\n  method: get\n  operationId: getV2EndpointsByEndpointRulesByRuleId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/rules/{ruleId}\n  method: put\n  operationId: putV2EndpointsByEndpointRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules/{ruleId}\n  method: patch\n  operationId: patchV2EndpointsByEndpointRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/rules/{ruleId}\n  method: delete\n  operationId: deleteV2EndpointsByEndpointRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/blobs\n  method: post\n  operationId:\
  \ postV2EndpointsByEndpointBlobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/requests\n  method: get\n  operationId: getV2EndpointsByEndpointRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/requests\n  method: delete\n  operationId: deleteV2EndpointsByEndpointRequests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/requests/{requestId}\n\
  \  method: get\n  operationId: getV2EndpointsByEndpointRequestsByRequestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/requests/{requestId}\n  method: delete\n  operationId: deleteV2EndpointsByEndpointRequestsByRequestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/requests/{requestId}/multipart/download\n  method: get\n  operationId: getV2EndpointsByEndpointRequestsByRequestIdMultipartDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/state\n  method: get\n\
  \  operationId: getV2EndpointsByEndpointState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/state\n  method: put\n  operationId: putV2EndpointsByEndpointState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/state\n  method: delete\n  operationId: deleteV2EndpointsByEndpointState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/endpoints/{endpoint}/state/{type}/{key}\n\
  \  method: get\n  operationId: getV2EndpointsByEndpointStateByTypeByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/endpoints/{endpoint}/state/{type}/{key}\n  method: delete\n  operationId: deleteV2EndpointsByEndpointStateByTypeByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/beeceptor/agentic-access/beeceptor-agentic-access.yml
summary_line: 29 operations · 18 acting
tags:
- API Mocking
- Automation
- Debugging
- HTTP Proxy
- Integration
- Mock Servers
- Platform
- Testing
- Webhook
---
