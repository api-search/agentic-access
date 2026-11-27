---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 10
api_specs:
- filename: 01mind-net-campaigns-api-openapi.yml
  format: yaml
  label: 01Mind Campaigns API
  slug: 01mind-net-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-campaigns-api-openapi.yml
- filename: 01mind-net-charon-api-openapi.yml
  format: yaml
  label: 01Mind Charon API
  slug: 01mind-net-charon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-charon-api-openapi.yml
- filename: 01mind-net-document-templates-api-openapi.yml
  format: yaml
  label: 01Mind Document Templates API
  slug: 01mind-net-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-document-templates-api-openapi.yml
- filename: 01mind-net-execute-api-openapi.yml
  format: yaml
  label: 01Mind Execute API
  slug: 01mind-net-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-execute-api-openapi.yml
- filename: 01mind-net-research-api-openapi.yml
  format: yaml
  label: 01Mind Research API
  slug: 01mind-net-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-research-api-openapi.yml
- filename: 01mind-net-sandbox-api-openapi.yml
  format: yaml
  label: 01Mind Sandbox API
  slug: 01mind-net-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-sandbox-api-openapi.yml
- filename: 01mind-net-token-topups-api-openapi.yml
  format: yaml
  label: 01Mind Token Topups API
  slug: 01mind-net-token-topups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-token-topups-api-openapi.yml
- filename: 01mind-net-tool-requests-api-openapi.yml
  format: yaml
  label: 01Mind Tool Requests API
  slug: 01mind-net-tool-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-tool-requests-api-openapi.yml
- filename: 01mind-net-venue-api-openapi.yml
  format: yaml
  label: 01Mind Venue API
  slug: 01mind-net-venue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01mind-net/openapi/01mind-net-venue-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 01Mind Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /execute/{listingId}
operation_count: 28
overview: '01Mind exposes 28 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 01Mind
provider_slug: 01mind-net
slug: 01mind-net-agentic-access
source_filename: 01mind-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/01mind-net-campaigns-api-openapi.yml, openapi/01mind-net-charon-api-openapi.yml,\n  openapi/01mind-net-document-templates-api-openapi.yml, openapi/01mind-net-execute-api-openapi.yml,\n  openapi/01mind-net-research-api-openapi.yml, openapi/01mind-net-sandbox-api-openapi.yml, openapi/01mind-net-token-topups-api-openapi.yml,\n  openapi/01mind-net-tool-requests-api-openapi.yml, openapi/01mind-net-venue-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 18\n    connected: 10\n  by_consequence:\n    write: 17\n    read: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /campaigns\n  method: post\n  operationId: startMarketingCampaign\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}\n  method: get\n  operationId: getMarketingCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/spend\n  method: post\n  operationId: spendCampaignTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/pause-for-fault\n  method: post\n  operationId: pauseCampaignForFault\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/resume\n  method: post\n  operationId: resumeCampaignAfterFaultVerifiedFixed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/complete\n  method: post\n  operationId: completeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /campaigns/{campaignId}/attach-topup\n  method: post\n  operationId: attachTopUpToCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charon/menu\n  method: get\n  operationId: getCatalogueMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-templates\n  method: get\n  operationId: getDocumentTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-templates\n  method: post\n  operationId: postDocumentTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document-templates/{templateId}\n  method: delete\n  operationId: deleteDocumentTemplatesByTemplateId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /execute/{listingId}\n  method: post\n  operationId: postExecuteByListingId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /research\n\
  \  method: get\n  operationId: getResearchWelcome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/converse\n  method: post\n  operationId: converseWithResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/execute/{listingId}\n  method: post\n  operationId: postSandboxExecuteByListingId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token-topups\n  method: post\n  operationId: requestTokenTopUp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token-topups/{requestId}/steward-reply\n  method: post\n  operationId: replyToTokenTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tool-requests\n  method: post\n  operationId: submitToolGenerationRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tool-requests/{requestId}\n  method: get\n  operationId: getToolGenerationRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool-requests/{requestId}/steward-reply\n  method: post\n  operationId: replyToToolGenerationApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tool-requests/catalogue-additions\n  method: get\n  operationId: listCatalogueAdditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool-requests/fault-log\n  method: get\n  operationId: getToolGenerationFaultLog\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool-requests/{requestId}/production-fault\n  method: post\n  operationId: reportToolProductionFault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tool-requests/format-guide\n  method: get\n  operationId: getToolRequestFormatGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venue/tasks\n  method: get\n  operationId: listOpenVenueTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venue/tasks/{taskId}\n  method: get\n\
  \  operationId: getVenueTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /venue/tasks/{taskId}/apply\n  method: post\n  operationId: applyToVenueTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /venue/tasks/{taskId}/close\n  method: post\n  operationId: closeResearchTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/01mind-net/agentic-access/01mind-net-agentic-access.yml
summary_line: 28 operations · 18 acting
tags:
- Agents
- Agentic Commerce
- A2A
- MCP
- x402
- Document Generation
- Email
- Legal Research
- Compliance
- Tool Generation
- Agent-Native
- Australia
---
