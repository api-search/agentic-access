---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 31
api_specs:
- filename: sceneflux-ai-assets-api-openapi.yml
  format: yaml
  label: SceneFlux AI Assets API
  slug: sceneflux-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-assets-api-openapi.yml
- filename: sceneflux-ai-billing-api-openapi.yml
  format: yaml
  label: SceneFlux AI Billing API
  slug: sceneflux-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-billing-api-openapi.yml
- filename: sceneflux-ai-catalog-api-openapi.yml
  format: yaml
  label: SceneFlux AI Catalog API
  slug: sceneflux-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-catalog-api-openapi.yml
- filename: sceneflux-ai-coupons-api-openapi.yml
  format: yaml
  label: SceneFlux AI Coupons API
  slug: sceneflux-ai-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-coupons-api-openapi.yml
- filename: sceneflux-ai-credits-api-openapi.yml
  format: yaml
  label: SceneFlux AI Credits API
  slug: sceneflux-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-credits-api-openapi.yml
- filename: sceneflux-ai-jobs-api-openapi.yml
  format: yaml
  label: SceneFlux AI Jobs API
  slug: sceneflux-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-jobs-api-openapi.yml
- filename: sceneflux-ai-media-api-openapi.yml
  format: yaml
  label: SceneFlux AI Media API
  slug: sceneflux-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-media-api-openapi.yml
- filename: sceneflux-ai-project-history-api-openapi.yml
  format: yaml
  label: SceneFlux AI Project History API
  slug: sceneflux-ai-project-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-project-history-api-openapi.yml
- filename: sceneflux-ai-projects-api-openapi.yml
  format: yaml
  label: SceneFlux AI Projects API
  slug: sceneflux-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-projects-api-openapi.yml
- filename: sceneflux-ai-queue-api-openapi.yml
  format: yaml
  label: SceneFlux AI Queue API
  slug: sceneflux-ai-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-queue-api-openapi.yml
- filename: sceneflux-ai-quotes-api-openapi.yml
  format: yaml
  label: SceneFlux AI Quotes API
  slug: sceneflux-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-quotes-api-openapi.yml
- filename: sceneflux-ai-references-api-openapi.yml
  format: yaml
  label: SceneFlux AI References API
  slug: sceneflux-ai-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-references-api-openapi.yml
- filename: sceneflux-ai-scripts-api-openapi.yml
  format: yaml
  label: SceneFlux AI Scripts API
  slug: sceneflux-ai-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-scripts-api-openapi.yml
- filename: sceneflux-ai-session-api-openapi.yml
  format: yaml
  label: SceneFlux AI Session API
  slug: sceneflux-ai-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-session-api-openapi.yml
- filename: sceneflux-ai-usage-api-openapi.yml
  format: yaml
  label: SceneFlux AI Usage API
  slug: sceneflux-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sceneflux-ai/openapi/sceneflux-ai-usage-api-openapi.yml
consequence_counts:
  physical: 2
  read: 31
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SceneFlux AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/projects/{id}/composition
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{id}/renders
operation_count: 48
overview: 'SceneFlux AI exposes 48 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 15 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SceneFlux AI
provider_slug: sceneflux-ai
slug: sceneflux-ai-agentic-access
source_filename: sceneflux-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/sceneflux-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 31\n    acting: 17\n  by_consequence:\n    read: 31\n    write: 15\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/lots\n  method: get\n  operationId: listCreditLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/billing/subscription\n  method: get\n  operationId: getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/history\n  method: get\n  operationId: listBillingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coupons/redeem\n  method: post\n  operationId: redeemCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - videos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog\n  method: get\n  operationId: getCatalog\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/languages\n  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/music\n  method: get\n  operationId: listMusic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session\n  method: get\n  operationId: getSession\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - videos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - videos:write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queue/estimate\n  method: get\n  operationId: getQueueEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/events\n  method: get\n  operationId: listJobEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/voices/{id}/preview\n  method: get\n  operationId: getVoicePreview\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/video\n  method: get\n  operationId: getJobVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - videos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/project-history\n  method: get\n  operationId: listProjectHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/project-history/{id}/remove\n  method: post\n  operationId: removeProjectHistoryEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/composition\n  method: get\n  operationId: getComposition\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/composition\n  method: put\n  operationId: saveComposition\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/commands\n  method: post\n  operationId: runProjectCommand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{id}/scenes/{sceneId}/alternatives\n  method: get\n  operationId: listSceneAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}/poster\n  method: get\n  operationId: getMediaPoster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/audio/search\n  method: get\n  operationId: searchProjectAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/audio/license\n  method: post\n  operationId: licenseProjectAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/renders\n  method: post\n  operationId: createProjectRender\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/narration/restart\n  method: post\n  operationId:\
  \ restartNarration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/renders/{renderId}\n  method: get\n  operationId: getProjectRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/renders/{renderId}/cancel\n  method: post\n  operationId: cancelProjectRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/projects/{id}/renders/{renderId}/download-link\n  method: post\n  operationId: renewProjectDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/renders/{renderId}/video\n  method: get\n  operationId: getProjectRenderVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/scenes/{sceneId}/preview\n  method: get\n  operationId: getShotPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/projects/{id}/scenes/{sceneId}/preview\n  method: post\n  operationId: createShotPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/scenes/{sceneId}/preview/video\n  method: get\n  operationId: getShotPreviewVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/references\n  method: get\n  operationId: listReferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts\n  method: get\n  operationId: listScripts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scripts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts\n  method: post\n  operationId: createScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scripts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts/{id}\n  method: get\n  operationId: getScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scripts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts/{id}\n  method: put\n  operationId: updateScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - scripts:write\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - assets:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - assets:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{id}\n  method: get\n  operationId:\
  \ getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - videos:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sceneflux-ai/agentic-access/sceneflux-ai-agentic-access.yml
summary_line: 48 operations · 17 acting
tags:
- Company
- Video Generation
- Artificial Intelligence
- Automation
- Education
---
