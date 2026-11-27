---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 29
api_specs:
- filename: coppica-com-clients-api-openapi.yml
  format: yaml
  label: Coppica Clients API
  slug: coppica-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-clients-api-openapi.yml
- filename: coppica-com-deploy-track-api-openapi.yml
  format: yaml
  label: Coppica Deploy & track API
  slug: coppica-com-deploy-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-deploy-track-api-openapi.yml
- filename: coppica-com-generation-api-openapi.yml
  format: yaml
  label: Coppica Generation API
  slug: coppica-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-generation-api-openapi.yml
- filename: coppica-com-learning-loop-api-openapi.yml
  format: yaml
  label: Coppica Learning loop API
  slug: coppica-com-learning-loop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-learning-loop-api-openapi.yml
- filename: coppica-com-reference-api-openapi.yml
  format: yaml
  label: Coppica Reference API
  slug: coppica-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-reference-api-openapi.yml
- filename: coppica-com-resources-api-openapi.yml
  format: yaml
  label: Coppica Resources API
  slug: coppica-com-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-resources-api-openapi.yml
- filename: coppica-com-webhooks-api-openapi.yml
  format: yaml
  label: Coppica Webhooks API
  slug: coppica-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coppica-com/openapi/coppica-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 29
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coppica Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /clients/{clientId}/outputs/{outputId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientId}/performance-brief
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientId}/tracking-links
operation_count: 60
overview: 'Coppica exposes 60 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 28 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coppica
provider_slug: coppica-com
slug: coppica-com-agentic-access
source_filename: coppica-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coppica-com-clients-api-openapi.yml, openapi/coppica-com-deploy-track-api-openapi.yml,\n  openapi/coppica-com-generation-api-openapi.yml, openapi/coppica-com-learning-loop-api-openapi.yml,\n  openapi/coppica-com-reference-api-openapi.yml, openapi/coppica-com-resources-api-openapi.yml,\n  openapi/coppica-com-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 29\n    acting: 31\n  by_consequence:\n    read: 29\n    write: 28\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /clients\n  method: get\n  operationId: getClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: post\n  operationId: postClients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}\n  method: get\n  operationId: getClientsByClientId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}\n  method: patch\n  operationId: patchClientsByClientId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/pixel-snippet\n\
  \  method: get\n  operationId: getClientsByClientIdPixelSnippet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/tracking-links\n  method: post\n  operationId: postClientsByClientIdTrackingLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/outputs/{outputId}/conversions\n  method: get\n  operationId: getClientsByClientIdOutputsByOutputIdConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/attribution-summary\n  method: get\n\
  \  operationId: getClientsByClientIdAttributionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/canonical-conversions\n  method: get\n  operationId: getClientsByClientIdCanonicalConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/performance-brief\n  method: get\n  operationId: getClientsByClientIdPerformanceBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/performance-brief\n  method: post\n  operationId: postClientsByClientIdPerformanceBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n \
  \     exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/outputs\n  method: get\n  operationId: getClientsByClientIdOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/outputs/{outputId}\n  method: get\n  operationId: getClientsByClientIdOutputsByOutputId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/outputs/{outputId}\n  method: patch\n  operationId: patchClientsByClientIdOutputsByOutputId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/outputs/{outputId}/append\n  method: post\n  operationId: postClientsByClientIdOutputsByOutputIdAppend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/outputs/{outputId}/diagnose\n  method: post\n  operationId: postClientsByClientIdOutputsByOutputIdDiagnose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/rank-outputs\n\
  \  method: post\n  operationId: postClientsByClientIdRankOutputs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/drafts\n  method: get\n  operationId: getClientsByClientIdDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/drafts/{draftId}\n  method: get\n  operationId: getClientsByClientIdDraftsByDraftId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/drafts/{draftId}\n  method: patch\n  operationId: patchClientsByClientIdDraftsByDraftId\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/workflows\n  method: post\n  operationId: postClientsByClientIdWorkflows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/workflows/{workflowId}\n  method: get\n  operationId: getClientsByClientIdWorkflowsByWorkflowId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/bots/{botType}/run\n  method: post\n  operationId: postClientsByClientIdBotsByBotTypeRun\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{outputId}\n  method: get\n  operationId: getJobsByOutputId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: post\n  operationId: postExtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outcomes\n  method: post\n  operationId: postOutcomes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/outcomes\n  method: get\n  operationId: getClientsByClientIdOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/ad-outcomes\n  method: post\n  operationId: postClientsByClientIdAdOutcomes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/ad-outcomes\n  method: get\n  operationId: getClientsByClientIdAdOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /bots\n  method: get\n  operationId: getBots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/campaigns\n  method: get\n  operationId: getClientsByClientIdCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/campaigns\n  method: post\n  operationId: postClientsByClientIdCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}\n  method: get\n  operationId: getClientsByClientIdCampaignsByCampaignId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/campaigns/{campaignId}/graph\n  method: get\n  operationId: getClientsByClientIdCampaignsByCampaignIdGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/campaigns/{campaignId}/graph\n  method: post\n  operationId: postClientsByClientIdCampaignsByCampaignIdGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}/nodes/{nodeId}\n  method: patch\n  operationId: patchClientsByClientIdCampaignsByCampaignIdNodesByNodeId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}/nodes/{nodeId}\n  method: delete\n  operationId: deleteClientsByClientIdCampaignsByCampaignIdNodesByNodeId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}/edges\n  method: post\n  operationId:\
  \ postClientsByClientIdCampaignsByCampaignIdEdges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}/edges/{edgeId}\n  method: delete\n  operationId: deleteClientsByClientIdCampaignsByCampaignIdEdgesByEdgeId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/{campaignId}/layout\n  method: patch\n  operationId: patchClientsByClientIdCampaignsByCampaignIdLayout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/campaigns/from-graph\n  method: post\n  operationId: postClientsByClientIdCampaignsFromGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/ideas\n  method: get\n  operationId: getClientsByClientIdIdeas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/ideas\n  method: post\n  operationId: postClientsByClientIdIdeas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/ideas/{ideaId}\n  method: patch\n  operationId: patchClientsByClientIdIdeasByIdeaId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/tasks\n  method: get\n  operationId: getClientsByClientIdTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/tasks\n  method: post\n  operationId: postClientsByClientIdTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/avatars\n  method: get\n  operationId: getClientsByClientIdAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/offers\n  method: get\n  operationId: getClientsByClientIdOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/stories\n  method: get\n  operationId: getClientsByClientIdStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/stories\n  method: post\n  operationId: postClientsByClientIdStories\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/avatars/{avatarId}\n  method: get\n  operationId: getClientsByClientIdAvatarsByAvatarId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/avatars/{avatarId}\n  method: patch\n  operationId: patchClientsByClientIdAvatarsByAvatarId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/offers/{offerId}\n  method: get\n\
  \  operationId: getClientsByClientIdOffersByOfferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientId}/offers/{offerId}\n  method: patch\n  operationId: patchClientsByClientIdOffersByOfferId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientId}/stories/{storyId}\n  method: get\n  operationId: getClientsByClientIdStoriesByStoryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: patch\n  operationId: patchWebhooksByWebhookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhooksByWebhookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coppica-com/agentic-access/coppica-com-agentic-access.yml
summary_line: 60 operations · 31 acting
tags:
- Company
- Marketing
- Copywriting
- Generative AI
- Advertising
- Conversion Tracking
- Attribution
- MCP
- AI Agents
---
