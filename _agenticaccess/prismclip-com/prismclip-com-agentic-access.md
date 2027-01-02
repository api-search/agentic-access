---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 15
api_specs:
- filename: prismclip-com-evidence-api-openapi.yml
  format: yaml
  label: PrismClip Evidence API
  slug: prismclip-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-evidence-api-openapi.yml
- filename: prismclip-com-jobs-api-openapi.yml
  format: yaml
  label: PrismClip Jobs API
  slug: prismclip-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-jobs-api-openapi.yml
- filename: prismclip-com-moments-api-openapi.yml
  format: yaml
  label: PrismClip Moments API
  slug: prismclip-com-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-moments-api-openapi.yml
- filename: prismclip-com-projects-api-openapi.yml
  format: yaml
  label: PrismClip Projects API
  slug: prismclip-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-projects-api-openapi.yml
- filename: prismclip-com-rendering-api-openapi.yml
  format: yaml
  label: PrismClip Rendering API
  slug: prismclip-com-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-rendering-api-openapi.yml
- filename: prismclip-com-sources-api-openapi.yml
  format: yaml
  label: PrismClip Sources API
  slug: prismclip-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-sources-api-openapi.yml
- filename: prismclip-com-submissions-api-openapi.yml
  format: yaml
  label: PrismClip Submissions API
  slug: prismclip-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prismclip-com/openapi/prismclip-com-submissions-api-openapi.yml
consequence_counts:
  read: 15
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PrismClip Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'PrismClip exposes 33 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PrismClip
provider_slug: prismclip-com
slug: prismclip-com-agentic-access
source_filename: prismclip-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/prismclip-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 15\n    acting: 18\n  by_consequence:\n    read: 15\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: createDirectUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/upload/parts/{partNumber}\n  method: put\n  operationId: uploadDirectPart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/upload/complete\n  method: post\n  operationId: completeDirectUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/upload\n  method: delete\n  operationId: cancelDirectUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/imports/youtube\n  method: post\n  operationId: startYouTubeImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/imports/google-drive\n  method: post\n  operationId: startGoogleDriveImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/imports/{jobId}\n  method: get\n  operationId: getRemoteImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/imports/{jobId}\n  method: delete\n  operationId: cancelRemoteImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/library\n  method: get\n  operationId: searchLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/projects/{projectId}/transcript\n  method: get\n  operationId: getTranscriptPassage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/visual-scenes\n  method: get\n  operationId: getVisualScenes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/moment-sets\n  method: post\n  operationId: createMomentSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/moment-sets/{momentSetId}\n  method: get\n  operationId: getMomentSet\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/moment-sets/{momentSetId}/passages\n  method: put\n  operationId: reviseMomentPassages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/renders\n  method: post\n  operationId: queueRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/renders/{renderId}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/renders/{renderId}\n  method: delete\n  operationId: removeRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/renders/{renderId}/media\n  method: get\n  operationId: getRenderMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/feed-submissions\n  method: post\n  operationId: createFeedSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/feed-submissions/{submissionId}\n  method: get\n  operationId: getFeedSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/feed-submissions/{submissionId}\n  method: patch\n  operationId: reviseFeedSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/auto-pick\n  method: post\n  operationId: autoPickClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{jobId}\n  method: get\n  operationId: getAutoPickJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/prepare\n  method: post\n  operationId: prepareProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/framing\n  method: post\n  operationId: analyzeFraming\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/clips\n  method: post\n  operationId: generateClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}/reframe\n  method: post\n  operationId: reframeVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workflows/{jobId}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/readiness\n  method: get\n  operationId: getProjectReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/style-presets\n  method: get\n  operationId: listStylePresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}/framing/{analysisId}\n  method: get\n  operationId: getFramingAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prismclip-com/agentic-access/prismclip-com-agentic-access.yml
summary_line: 33 operations · 18 acting
tags:
- Video Editing
- AI Search
- Content Creation
- Software-as-a-Service
- Media
---
