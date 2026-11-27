---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: everpop-app-campaigns-api-openapi.yml
  format: yaml
  label: Everpop Campaigns API
  slug: everpop-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-campaigns-api-openapi.yml
- filename: everpop-app-clip-api-openapi.yml
  format: yaml
  label: Everpop Clip API
  slug: everpop-app-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-clip-api-openapi.yml
- filename: everpop-app-generate-api-openapi.yml
  format: yaml
  label: Everpop Generate API
  slug: everpop-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-generate-api-openapi.yml
- filename: everpop-app-jobs-api-openapi.yml
  format: yaml
  label: Everpop Jobs API
  slug: everpop-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-jobs-api-openapi.yml
- filename: everpop-app-posts-api-openapi.yml
  format: yaml
  label: Everpop Posts API
  slug: everpop-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-posts-api-openapi.yml
- filename: everpop-app-publish-api-openapi.yml
  format: yaml
  label: Everpop Publish API
  slug: everpop-app-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-publish-api-openapi.yml
- filename: everpop-app-receipts-api-openapi.yml
  format: yaml
  label: Everpop Receipts API
  slug: everpop-app-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-receipts-api-openapi.yml
- filename: everpop-app-usage-api-openapi.yml
  format: yaml
  label: Everpop Usage API
  slug: everpop-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-usage-api-openapi.yml
- filename: everpop-app-videos-api-openapi.yml
  format: yaml
  label: Everpop Videos API
  slug: everpop-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpop-app/openapi/everpop-app-videos-api-openapi.yml
consequence_counts:
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Everpop Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Everpop exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Everpop
provider_slug: everpop-app
slug: everpop-app-agentic-access
source_filename: everpop-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/everpop-app-campaigns-api-openapi.yml, openapi/everpop-app-clip-api-openapi.yml,\n  openapi/everpop-app-generate-api-openapi.yml, openapi/everpop-app-jobs-api-openapi.yml, openapi/everpop-app-posts-api-openapi.yml,\n  openapi/everpop-app-publish-api-openapi.yml, openapi/everpop-app-receipts-api-openapi.yml,\n  openapi/everpop-app-usage-api-openapi.yml, openapi/everpop-app-videos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}/attach\n  method: post\n  operationId: attachToCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}/proof\n  method: get\n  operationId: campaignProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clip\n  method: post\n  operationId: clipVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate\n  method: post\n  operationId: generateShort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method:\
  \ get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/publish\n  method: get\n  operationId: listPublishDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/publish\n  method: post\n  operationId: publishClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipts\n  method: get\n\
  \  operationId: listReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos/upload\n  method: post\n  operationId: requestUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/upload\n  method: delete\n\
  \  operationId: cancelUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/complete\n  method: post\n  operationId: finalizeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/import\n  method: post\n  operationId: importVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/everpop-app/agentic-access/everpop-app-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Video
- Artificial Intelligence
- Social Media
- Shorts
- Reels
---
