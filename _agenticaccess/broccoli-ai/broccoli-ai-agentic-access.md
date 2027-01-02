---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: broccoli-ai-calls-api-openapi.yml
  format: yaml
  label: Broccoli AI Calls API
  slug: broccoli-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broccoli-ai/openapi/broccoli-ai-calls-api-openapi.yml
- filename: broccoli-ai-campaigns-api-openapi.yml
  format: yaml
  label: Broccoli AI Campaigns API
  slug: broccoli-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broccoli-ai/openapi/broccoli-ai-campaigns-api-openapi.yml
- filename: broccoli-ai-leads-api-openapi.yml
  format: yaml
  label: Broccoli AI Leads API
  slug: broccoli-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broccoli-ai/openapi/broccoli-ai-leads-api-openapi.yml
- filename: broccoli-ai-me-api-openapi.yml
  format: yaml
  label: Broccoli AI Me API
  slug: broccoli-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broccoli-ai/openapi/broccoli-ai-me-api-openapi.yml
- filename: broccoli-ai-tasks-api-openapi.yml
  format: yaml
  label: Broccoli AI Tasks API
  slug: broccoli-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broccoli-ai/openapi/broccoli-ai-tasks-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Broccoli AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Broccoli AI exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Broccoli AI
provider_slug: broccoli-ai
slug: broccoli-ai-agentic-access
source_filename: broccoli-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/broccoli-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: publicGetMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: publicListTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/counts\n  method: get\n  operationId: publicGetTaskCounts\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/by-number/{taskNumber}\n  method: get\n  operationId: publicGetTaskByNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{taskId}\n  method: get\n  operationId: publicGetTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{taskId}/activity\n  method: get\n  operationId: publicGetTaskActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: get\n  operationId: publicListCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{callId}\n  method: get\n  operationId: publicGetCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{callId}/transcript\n  method: get\n  operationId: publicGetCallTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{callId}/qa\n  method: get\n  operationId: publicGetCallQa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: get\n  operationId: publicListLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/{leadId}\n  method: get\n  operationId:\
  \ publicGetLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns\n  method: get\n  operationId: publicListCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaignId}\n  method: get\n  operationId: publicGetCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/broccoli-ai/agentic-access/broccoli-ai-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Artificial Intelligence
- Voice Assistant
- Trades Industry
- Construction
---
