---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 9
api_specs:
- filename: opusclip-brand-templates-api-openapi.yml
  format: yaml
  label: OpusClip Brand Templates API
  slug: opusclip-brand-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-brand-templates-api-openapi.yml
- filename: opusclip-censor-jobs-api-openapi.yml
  format: yaml
  label: OpusClip Censor Jobs API
  slug: opusclip-censor-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-censor-jobs-api-openapi.yml
- filename: opusclip-clip-project-api-openapi.yml
  format: yaml
  label: OpusClip Clip Project API
  slug: opusclip-clip-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-clip-project-api-openapi.yml
- filename: opusclip-collection-api-openapi.yml
  format: yaml
  label: OpusClip Collection API
  slug: opusclip-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-collection-api-openapi.yml
- filename: opusclip-collection-content-api-openapi.yml
  format: yaml
  label: OpusClip Collection Content API
  slug: opusclip-collection-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-collection-content-api-openapi.yml
- filename: opusclip-exportableclip-api-openapi.yml
  format: yaml
  label: OpusClip ExportableClip API
  slug: opusclip-exportableclip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-exportableclip-api-openapi.yml
- filename: opusclip-generative-jobs-api-openapi.yml
  format: yaml
  label: OpusClip Generative Jobs API
  slug: opusclip-generative-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-generative-jobs-api-openapi.yml
- filename: opusclip-social-posting-api-openapi.yml
  format: yaml
  label: OpusClip Social Posting API
  slug: opusclip-social-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-social-posting-api-openapi.yml
- filename: opusclip-transcripts-api-openapi.yml
  format: yaml
  label: OpusClip Transcripts API
  slug: opusclip-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opusclip/openapi/opusclip-transcripts-api-openapi.yml
consequence_counts:
  read: 9
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpusClip Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'OpusClip exposes 22 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpusClip
provider_slug: opusclip
slug: opusclip-agentic-access
source_filename: opusclip-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/opusclip-brand-templates-api-openapi.yml, openapi/opusclip-censor-jobs-api-openapi.yml,\n  openapi/opusclip-clip-project-api-openapi.yml, openapi/opusclip-collection-api-openapi.yml,\n  openapi/opusclip-collection-content-api-openapi.yml, openapi/opusclip-exportableclip-api-openapi.yml,\n  openapi/opusclip-generative-jobs-api-openapi.yml, openapi/opusclip-social-posting-api-openapi.yml,\n  openapi/opusclip-transcripts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 9\n    acting: 13\n  by_consequence:\n    read: 9\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/brand-templates\n  method: get\n  operationId:\
  \ BrandTemplateController_getTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/censor-jobs\n  method: post\n  operationId: CensorJobController_createCensorJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/censor-jobs/{jobId}\n  method: get\n  operationId: CensorJobController_getCensorJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clip-projects\n  method: post\n  operationId: ClipProjectController_createClipProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clip-projects/{projectId}\n  method: get\n  operationId: ClipProjectController_getClipProjectDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clip-projects/{projectId}/update-visibility\n  method: post\n  operationId: ClipProjectController_updateClipProjectVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/collections/{collectionId}\n  method: delete\n  operationId: CollectionController_delete\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/collections\n  method: post\n  operationId: CollectionController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/collections\n  method: get\n  operationId: CollectionController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/collections/{collectionId}/export\n  method: post\n  operationId: CollectionController_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/collection-contents/delete-collection-contents\n  method: post\n  operationId: CollectionContentController_deleteCollectionContents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/collection-contents\n  method: post\n  operationId: CollectionContentController_createCollectionContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/exportable-clips\n  method: get\n  operationId: ExportableClipController_queryExportableClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generative-jobs\n  method: post\n  operationId: GenerativeJobController_createGenerativeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generative-jobs/{jobId}\n  method: get\n  operationId: GenerativeJobController_getGenerativeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/social-accounts\n  method: get\n  operationId: SocialAccountController_getSocialAccounts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/social-copy-jobs\n  method: post\n  operationId: SocialCopyJobController_createSocialCopyJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/social-copy-jobs/{jobId}\n  method: get\n  operationId: SocialCopyJobController_getSocialCopyJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/post-tasks\n  method: post\n  operationId: PostTaskController_createPostTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/publish-schedules\n  method: post\n  operationId: PublishScheduleController_createPublishSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/publish-schedules/{scheduleId}\n  method: delete\n  operationId: PublishScheduleController_cancelPublishSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transcripts\n  method: get\n  operationId:\
  \ TranscriptController_getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opusclip/agentic-access/opusclip-agentic-access.yml
summary_line: 22 operations · 13 acting
tags:
- Company
- Consumer
- Video
- Artificial Intelligence
- Video Editing
- Short-Form Video
- Social Media
- Content Creation
- MCP
- Developer API
---
