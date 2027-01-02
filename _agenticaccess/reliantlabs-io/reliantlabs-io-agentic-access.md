---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 13
api_specs:
- filename: reliantlabs-io-reliant-engine-v1-engineapprovalservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Approval Service API
  slug: reliantlabs-io-reliant-engine-v1-engineapprovalservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineapprovalservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineenduserservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine End User Service API
  slug: reliantlabs-io-reliant-engine-v1-engineenduserservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineenduserservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-enginerunservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Run Service API
  slug: reliantlabs-io-reliant-engine-v1-enginerunservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-enginerunservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineusageservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Usage Service API
  slug: reliantlabs-io-reliant-engine-v1-engineusageservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineusageservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Webhook Endpoint Service API
  slug: reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineworkflowservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Workflow Service API
  slug: reliantlabs-io-reliant-engine-v1-engineworkflowservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineworkflowservice-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Reliant Forge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /engine/v1/webhook-endpoints/{endpointId}
operation_count: 30
overview: 'Reliant Forge exposes 30 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 16 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reliant Forge
provider_slug: reliantlabs-io
slug: reliantlabs-io-agentic-access
source_filename: reliantlabs-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/reliantlabs-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 17\n    connected: 13\n  by_consequence:\n    write: 16\n    read: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /engine/v1/approvals/{approvalId}:decide\n  method: post\n  operationId: reliant.engine.v1.EngineApprovalService.Decide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/end-users\n \
  \ method: get\n  operationId: reliant.engine.v1.EngineEndUserService.ListEndUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/end-users\n  method: post\n  operationId: reliant.engine.v1.EngineEndUserService.UpsertEndUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/end-users/{endUserId}\n  method: get\n  operationId: reliant.engine.v1.EngineEndUserService.GetEndUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/end-users/{endUserId}\n  method: delete\n  operationId: reliant.engine.v1.EngineEndUserService.DeleteEndUser\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/end-users/{endUserId}/session-tokens\n  method: post\n  operationId: reliant.engine.v1.EngineEndUserService.CreateSessionToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/end-users:lookup\n  method: get\n  operationId: reliant.engine.v1.EngineEndUserService.GetEndUser2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/end-users:lookup\n\
  \  method: delete\n  operationId: reliant.engine.v1.EngineEndUserService.DeleteEndUser2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/pending\n  method: get\n  operationId: reliant.engine.v1.EngineApprovalService.ListPending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/questions/{questionId}:answer\n  method: post\n  operationId: reliant.engine.v1.EngineApprovalService.Answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /engine/v1/runs\n  method: get\n  operationId: reliant.engine.v1.EngineRunService.ListRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/runs\n  method: post\n  operationId: reliant.engine.v1.EngineRunService.StartRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/runs/{runId}\n  method: get\n  operationId: reliant.engine.v1.EngineRunService.GetRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/runs/{runId}:cancel\n  method: post\n  operationId: reliant.engine.v1.EngineRunService.CancelRun\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/session-tokens\n  method: post\n  operationId: reliant.engine.v1.EngineEndUserService.CreateSessionToken2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/usage\n  method: get\n  operationId: reliant.engine.v1.EngineUsageService.GetUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/webhook-deliveries/{deliveryId}:redeliver\n  method:\
  \ post\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.RedeliverWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/webhook-endpoints\n  method: get\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.ListWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/webhook-endpoints\n  method: post\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.CreateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/webhook-endpoints/{endpointId}\n  method: get\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.GetWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/webhook-endpoints/{endpointId}\n  method: delete\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.DeleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/webhook-endpoints/{endpointId}\n  method: patch\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.UpdateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /engine/v1/webhook-endpoints/{endpointId}/deliveries\n  method: get\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.ListWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/webhook-endpoints/{endpointId}:rotateSecret\n  method: post\n  operationId: reliant.engine.v1.EngineWebhookEndpointService.RotateWebhookEndpointSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /engine/v1/workflows\n  method: get\n  operationId: reliant.engine.v1.EngineWorkflowService.ListWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/workflows\n  method: post\n  operationId: reliant.engine.v1.EngineWorkflowService.PublishWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/workflows/{name}\n  method: get\n  operationId: reliant.engine.v1.EngineWorkflowService.GetWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engine/v1/workflows/{name}/versions/{version}:deprecate\n\
  \  method: post\n  operationId: reliant.engine.v1.EngineWorkflowService.DeprecateWorkflowVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/workflows/{name}/versions/{version}:promote\n  method: post\n  operationId: reliant.engine.v1.EngineWorkflowService.PromoteWorkflowVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engine/v1/workflows:validate\n  method: post\n  operationId: reliant.engine.v1.EngineWorkflowService.ValidateWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reliantlabs-io/agentic-access/reliantlabs-io-agentic-access.yml
summary_line: 30 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- Cloud
- Platform
- Deployment
- Monitoring
---
