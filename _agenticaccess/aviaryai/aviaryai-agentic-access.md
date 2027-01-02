---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 22
api_specs:
- filename: aviaryai-actionlogs-api-openapi.yml
  format: yaml
  label: AviaryAI Action Logs API
  slug: aviaryai-actionlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-actionlogs-api-openapi.yml
- filename: aviaryai-actions-api-openapi.yml
  format: yaml
  label: AviaryAI Actions API
  slug: aviaryai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-actions-api-openapi.yml
- filename: aviaryai-callactions-api-openapi.yml
  format: yaml
  label: AviaryAI Call Actions API
  slug: aviaryai-callactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-callactions-api-openapi.yml
- filename: aviaryai-callmetrics-api-openapi.yml
  format: yaml
  label: AviaryAI Call Metrics API
  slug: aviaryai-callmetrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-callmetrics-api-openapi.yml
- filename: aviaryai-calls-api-openapi.yml
  format: yaml
  label: AviaryAI Calls API
  slug: aviaryai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-calls-api-openapi.yml
- filename: aviaryai-customer-data-api-openapi.yml
  format: yaml
  label: AviaryAI Customer Data API
  slug: aviaryai-customer-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-customer-data-api-openapi.yml
- filename: aviaryai-customers-api-openapi.yml
  format: yaml
  label: AviaryAI Customers API
  slug: aviaryai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-customers-api-openapi.yml
- filename: aviaryai-integrations-api-openapi.yml
  format: yaml
  label: AviaryAI Integrations API
  slug: aviaryai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-integrations-api-openapi.yml
- filename: aviaryai-mappings-api-openapi.yml
  format: yaml
  label: AviaryAI Mappings API
  slug: aviaryai-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-mappings-api-openapi.yml
- filename: aviaryai-output-api-openapi.yml
  format: yaml
  label: AviaryAI Output API
  slug: aviaryai-output-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-output-api-openapi.yml
- filename: aviaryai-schedulingrules-api-openapi.yml
  format: yaml
  label: AviaryAI Scheduling Rules API
  slug: aviaryai-schedulingrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-schedulingrules-api-openapi.yml
- filename: aviaryai-use-cases-api-openapi.yml
  format: yaml
  label: AviaryAI Use Cases API
  slug: aviaryai-use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-use-cases-api-openapi.yml
consequence_counts:
  read: 22
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AviaryAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'AviaryAI exposes 46 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AviaryAI
provider_slug: aviaryai
slug: aviaryai-agentic-access
source_filename: aviaryai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/aviaryai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 22\n    acting: 24\n  by_consequence:\n    read: 22\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/use-cases/{id}\n  method: get\n  operationId: getUseCaseExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/use-cases\n  method: get\n  operationId: listUseCasesInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/use-cases/{id}\n\
  \  method: get\n  operationId: getUseCaseInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/use-cases/{id}\n  method: patch\n  operationId: patchUseCaseInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}\n  method: get\n  operationId: getCallExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{id}\n  method: patch\n  operationId: patchCallExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}\n  method: delete\n  operationId: deleteCallExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/calls\n  method: get\n  operationId: listCallsInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/calls/{id}\n  method: get\n  operationId: getCallInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers\n  method: post\n  operationId:\
  \ postCustomerExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{id}\n  method: get\n  operationId: getCustomerExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{id}\n  method: patch\n  operationId: patchCustomerExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/customers/{id}\n  method: get\n  operationId: getCustomerInternalV1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/call-metrics/{call_id}\n  method: get\n  operationId: getCallMetricsInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations\n  method: get\n  operationId: listIntegrationsExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/integrations\n  method: get\n  operationId: listIntegrationsInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/action-logs\n  method: get\n  operationId: listActionLogsExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/action-logs\n  method: get\n  operationId: listActionLogsInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/actions\n  method: get\n  operationId: listActionsInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/actions\n  method: post\n  operationId: postActionInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/actions/{id}\n  method: get\n  operationId: getActionInternalV1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/actions/{id}\n  method: patch\n  operationId: patchActionInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/actions/{id}\n  method: delete\n  operationId: deleteActionInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scheduling-rules\n  method: get\n  operationId: listSchedulingRulesExternalV1\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduling-rules\n  method: post\n  operationId: postSchedulingRuleExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scheduling-rules/{id}\n  method: get\n  operationId: getSchedulingRuleExternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduling-rules/{id}\n  method: patch\n  operationId: patchSchedulingRuleExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scheduling-rules/{id}\n  method: delete\n  operationId: deleteSchedulingRuleExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/scheduling-rules\n  method: get\n  operationId: listSchedulingRulesInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/scheduling-rules\n  method: post\n  operationId: postSchedulingRuleInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/scheduling-rules/{id}\n  method: get\n  operationId: getSchedulingRuleInternalV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/scheduling-rules/{id}\n  method: patch\n  operationId: patchSchedulingRuleInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/scheduling-rules/{id}\n  method: delete\n  operationId: deleteSchedulingRuleInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/actions/pause\n  method: post\n  operationId: postPauseCallsExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/actions/unpause\n  method: post\n  operationId: postUnpauseCallsExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/use-cases/{id}/freeze\n  method: post\n  operationId: postFreezeUseCaseExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/use-cases/{id}/freeze\n  method: patch\n  operationId: patchFreezeUseCaseExternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/calls/actions/pause\n  method: post\n  operationId: postPauseCallsInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/calls/actions/unpause\n  method: post\n\
  \  operationId: postUnpauseCallsInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/use-cases/{id}/freeze\n  method: post\n  operationId: postFreezeUseCaseInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/use-cases/{id}/freeze\n  method: patch\n  operationId: patchFreezeUseCaseInternalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getMapping\n  method: get\n  operationId: getMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /singleAccountCallStart\n  method: post\n  operationId: singleAccountCallStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /multipleAccountCallStart\n  method: post\n  operationId: multipleAccountCallStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /getOutputFile\n  method: get\n  operationId: getOutputFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getOutputFileByCallID\n  method: get\n  operationId: getOutputFileByCallID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aviaryai/agentic-access/aviaryai-agentic-access.yml
summary_line: 46 operations · 24 acting
tags:
- Company
- Artificial Intelligence
- Voice Agents
- Conversational AI
- Financial Services
- Credit Union
- Banking
- Collection
---
