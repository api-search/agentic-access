---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 12
api_specs:
- filename: egoist-machines-academic-api-openapi.yml
  format: yaml
  label: Egoist Machines Academic API
  slug: egoist-machines-academic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-academic-api-openapi.yml
- filename: egoist-machines-agent-api-openapi.yml
  format: yaml
  label: Egoist Machines Agent API
  slug: egoist-machines-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-agent-api-openapi.yml
- filename: egoist-machines-models-api-openapi.yml
  format: yaml
  label: Egoist Machines Models API
  slug: egoist-machines-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-models-api-openapi.yml
- filename: egoist-machines-partner-api-openapi.yml
  format: yaml
  label: Egoist Machines Partner API
  slug: egoist-machines-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-partner-api-openapi.yml
- filename: egoist-machines-rewrites-api-openapi.yml
  format: yaml
  label: Egoist Machines Rewrites API
  slug: egoist-machines-rewrites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-rewrites-api-openapi.yml
- filename: egoist-machines-writes-api-openapi.yml
  format: yaml
  label: Egoist Machines Writes API
  slug: egoist-machines-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-writes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Egoist Machines Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/v1/users
operation_count: 37
overview: 'Egoist Machines exposes 37 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 24 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Egoist Machines
provider_slug: egoist-machines
slug: egoist-machines-agentic-access
source_filename: egoist-machines-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/egoist-machines-ink-openapi.yml, openapi/egoist-machines-passport-partner-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 12\n    acting: 25\n  by_consequence:\n    read: 12\n    write: 24\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/models\n  method: get\n  operationId: list-models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rewrites\n  method: post\n  operationId: create-rewrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rewrites/{id}\n  method: get\n  operationId: get-rewrite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rewrites/{id}\n  method: delete\n  operationId: cancel-rewrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rewrites/{id}/feedback\n  method: get\n  operationId: get-feedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rewrites/{id}/feedback\n\
  \  method: post\n  operationId: save-feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/writes\n  method: post\n  operationId: create-write\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/academic/documents\n  method: post\n  operationId: create-academic-document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/academic/documents\n  method: get\n  operationId: list-academic-documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/academic/documents/{id}\n  method: get\n  operationId: get-academic-document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/academic/documents/{id}\n  method: delete\n  operationId: delete-academic-document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/academic/documents/{id}/answers\n  method: post\n  operationId: answer-academic-questions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/academic/documents/{id}/outline\n  method: post\n  operationId: review-academic-outline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/academic/documents/{id}/rounds\n  method: post\n  operationId: start-academic-round\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /api/v1/academic/documents/{id}/done\n  method: post\n  operationId: finish-academic-document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/signup\n  method: post\n  operationId: agent-signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/me\n  method: get\n  operationId: getPartnerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/users\n\
  \  method: post\n  operationId: provisionPartnerUser\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/events\n  method: post\n  operationId: pollPartnerEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/link/tickets\n  method: post\n  operationId: mintLinkTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/link/tickets/{id}/redeem\n  method: post\n  operationId: redeemLinkTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/connectors\n  method: get\n  operationId: listPartnerConnectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/catalog/connectors\n  method: get\n  operationId: listPartnerConnectorCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/connectors/connect\n  method: post\n  operationId:\
  \ connectPartnerConnector\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/connectors/connect-key\n  method: post\n  operationId: mintConnectorKeyTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/connectors/{connector}/activities\n  method: get\n  operationId: listPartnerActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/connectors/{connector}/activities/{ref}/samples\n\
  \  method: get\n  operationId: getPartnerActivitySamples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/source/items\n  method: post\n  operationId: pushPartnerSourceItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/recall\n  method: post\n  operationId: recallPartnerMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/store/items\n  method: post\n  operationId: saveWorkspaceItems\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/store/items\n  method: get\n  operationId: listWorkspaceItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/store/recall\n  method: post\n  operationId: recallWorkspaceItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/store/items/{id}\n  method: delete\n  operationId: forgetWorkspaceItem\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/mcp\n  method: post\n  operationId: partnerWorkspaceMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/mcp\n  method: get\n  operationId: rejectPartnerWorkspaceMcpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/mcp\n  method: delete\n  operationId: rejectPartnerWorkspaceMcpDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/structured-recall\n  method: post\n  operationId: structuredRecallPartnerMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/egoist-machines/agentic-access/egoist-machines-agentic-access.yml
summary_line: 37 operations · 25 acting
tags:
- Company
- Artificial Intelligence
- AI Writing
- Personal Context
- MCP
- Identity
- Y Combinator
---
