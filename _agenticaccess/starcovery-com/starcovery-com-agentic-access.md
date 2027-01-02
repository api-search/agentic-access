---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 17
api_specs:
- filename: starcovery-com-billing-api-openapi.yml
  format: yaml
  label: Starcovery Billing API
  slug: starcovery-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-billing-api-openapi.yml
- filename: starcovery-com-campaigns-api-openapi.yml
  format: yaml
  label: Starcovery Campaigns API
  slug: starcovery-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-campaigns-api-openapi.yml
- filename: starcovery-com-contact-api-openapi.yml
  format: yaml
  label: Starcovery Contact API
  slug: starcovery-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-contact-api-openapi.yml
- filename: starcovery-com-feedback-api-openapi.yml
  format: yaml
  label: Starcovery Feedback API
  slug: starcovery-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-feedback-api-openapi.yml
- filename: starcovery-com-health-api-openapi.yml
  format: yaml
  label: Starcovery Health API
  slug: starcovery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-health-api-openapi.yml
- filename: starcovery-com-keys-api-openapi.yml
  format: yaml
  label: Starcovery Keys API
  slug: starcovery-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-keys-api-openapi.yml
- filename: starcovery-com-profileclaims-api-openapi.yml
  format: yaml
  label: Starcovery Profile Claims API
  slug: starcovery-com-profileclaims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-profileclaims-api-openapi.yml
- filename: starcovery-com-search-api-openapi.yml
  format: yaml
  label: Starcovery Search API
  slug: starcovery-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-search-api-openapi.yml
- filename: starcovery-com-threads-api-openapi.yml
  format: yaml
  label: Starcovery Threads API
  slug: starcovery-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-threads-api-openapi.yml
- filename: starcovery-com-tools-api-openapi.yml
  format: yaml
  label: Starcovery Tools API
  slug: starcovery-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-tools-api-openapi.yml
- filename: starcovery-com-videos-api-openapi.yml
  format: yaml
  label: Starcovery Videos API
  slug: starcovery-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-videos-api-openapi.yml
- filename: starcovery-com-whoami-api-openapi.yml
  format: yaml
  label: Starcovery Whoami API
  slug: starcovery-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-whoami-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
  safety-critical: 2
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Starcovery Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/keys/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/threads/{threadId}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/campaigns/{campaignId}/send-request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/campaigns/{campaignId}/send/cancel
operation_count: 38
overview: 'Starcovery exposes 38 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 17 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Starcovery
provider_slug: starcovery-com
slug: starcovery-com-agentic-access
source_filename: starcovery-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/starcovery-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 17\n    acting: 21\n  by_consequence:\n    read: 17\n    write: 17\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/health\n  method: get\n  operationId: health.health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/whoami\n  method: get\n  operationId: whoami.whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/keys\n  method: get\n  operationId: keys.listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId: keys.createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{keyId}\n  method: delete\n  operationId: keys.revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/billing/state\n  method: get\n  operationId:\
  \ billing.billingState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/creators/{profileId}/contact\n  method: post\n  operationId: contact.revealContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/profile-claims\n  method: post\n  operationId: profileClaims.startProfileClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/profile-claims/verify\n  method: post\n  operationId: profileClaims.verifyProfileClaim\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: search.searchCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/enrich\n  method: post\n  operationId: search.enrichShortlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/parse\n  method: post\n  operationId: search.parseSearchQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/videos/lookup\n  method: get\n\
  \  operationId: videos.lookupVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/campaigns\n  method: get\n  operationId: campaigns.listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/campaigns\n  method: post\n  operationId: campaigns.createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}\n  method: get\n  operationId: campaigns.openCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/campaigns/{campaignId}\n  method: patch\n  operationId: campaigns.updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}\n  method: delete\n  operationId: campaigns.deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/generate\n  method: post\n  operationId: campaigns.generateCampaignMatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/matches\n  method: post\n  operationId: campaigns.addCampaignMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/matches/{matchId}\n  method: delete\n  operationId: campaigns.removeCampaignMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/export\n  method: get\n  operationId: campaigns.exportCampaign\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/campaigns/{campaignId}/send-request\n  method: post\n  operationId: campaigns.requestCampaignSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/send/cancel\n  method: post\n  operationId: campaigns.cancelCampaignSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/funding-request\n  method: post\n  operationId: campaigns.requestCampaignFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/chat\n  method: get\n  operationId: campaigns.readCampaignChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/campaigns/{campaignId}/attachments\n  method: post\n  operationId: campaigns.uploadCampaignAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/campaigns/{campaignId}/attachments/{attachmentId}\n  method: get\n  operationId: campaigns.readCampaignAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/campaigns/{campaignId}/attachments/{attachmentId}\n  method: delete\n  operationId: campaigns.deleteCampaignAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/threads\n  method: post\n  operationId: threads.openThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/threads/{threadId}\n  method: get\n  operationId: threads.readThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads/{threadId}/turns\n  method: post\n  operationId: threads.runThreadTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/threads/{threadId}/stream\n  method: get\n  operationId: threads.resumeThreadStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads/{threadId}/results\n  method: get\n  operationId:\
  \ threads.readThreadResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/threads/{threadId}/stop\n  method: post\n  operationId: threads.stopThreadTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/tools\n  method: get\n  operationId: tools.listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/{name}\n  method: post\n  operationId: tools.callTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: feedback.submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/starcovery-com/agentic-access/starcovery-com-agentic-access.yml
summary_line: 38 operations · 21 acting · 2 human-in-the-loop
tags:
- Marketing
- Influencer
- Creator Economy
- Social Media
- Software-as-a-Service
---
