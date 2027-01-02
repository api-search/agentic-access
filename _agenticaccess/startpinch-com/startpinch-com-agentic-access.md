---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: startpinch-com-audio-video-separation-api-openapi.yml
  format: yaml
  label: Pinch Audio & Video Separation API
  slug: startpinch-com-audio-video-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-audio-video-separation-api-openapi.yml
- filename: startpinch-com-karaoke-video-maker-api-openapi.yml
  format: yaml
  label: Pinch Karaoke Video Maker API
  slug: startpinch-com-karaoke-video-maker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-karaoke-video-maker-api-openapi.yml
- filename: startpinch-com-real-time-translation-api-openapi.yml
  format: yaml
  label: Pinch Real-time Translation API
  slug: startpinch-com-real-time-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-real-time-translation-api-openapi.yml
- filename: startpinch-com-silence-filler-remover-api-openapi.yml
  format: yaml
  label: Pinch Silence & Filler Remover API
  slug: startpinch-com-silence-filler-remover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-silence-filler-remover-api-openapi.yml
- filename: startpinch-com-video-dubbing-api-openapi.yml
  format: yaml
  label: Pinch Video Dubbing API
  slug: startpinch-com-video-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-dubbing-api-openapi.yml
- filename: startpinch-com-video-subtitles-api-openapi.yml
  format: yaml
  label: Pinch Video Subtitles API
  slug: startpinch-com-video-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-subtitles-api-openapi.yml
consequence_counts:
  read: 10
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pinch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Pinch exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pinch
provider_slug: startpinch-com
slug: startpinch-com-agentic-access
source_filename: startpinch-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/startpinch-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 13\n    connected: 10\n  by_consequence:\n    write: 13\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /subtitles/jobs\n  method: post\n  operationId: createSubtitleJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subtitles/jobs/{job_id}\n  method: get\n  operationId: getSubtitleJob\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subtitles/jobs/{job_id}/translate\n  method: post\n  operationId: translateSubtitleJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subtitles/jobs/{job_id}/download\n  method: get\n  operationId: downloadSubtitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subtitles/jobs/{job_id}/burn\n  method: post\n  operationId: burnSubtitlesIntoMp4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silence-clean\n  method: post\n  operationId: createSilenceCleanJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silence-clean/{job_id}\n  method: get\n  operationId: getSilenceCleanJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/silence-clean/{job_id}/export\n  method: post\n  operationId: exportSilenceCleanedMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/silence-clean/{job_id}/timeline\n  method: post\n  operationId: exportSilenceTimeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/karaoke\n  method: post\n  operationId: createKaraokeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/karaoke/{job_id}\n  method: get\n  operationId: getKaraokeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/karaoke/{job_id}/render\n  method: post\n  operationId: renderKaraokeVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/karaoke/{job_id}/lyrics.lrc\n  method: get\n  operationId: downloadKaraokeLrc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /free/jobs\n  method: post\n  operationId: createSeparationJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /free/jobs/{job_id}\n  method: get\n  operationId:\
  \ getSeparationJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /free/jobs/{job_id}/remux\n  method: post\n  operationId: remuxCleanMp4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /free/jobs/{job_id}/wav/{stem}\n  method: get\n  operationId: getSeparationWavStem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/beta1/session\n  method: post\n  operationId: createTranslationSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dubbing/upload-url\n  method: post\n  operationId: getUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dubbing/jobs\n  method: post\n  operationId: createDubbingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dubbing/jobs\n  method: get\n  operationId: listDubbingJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/dubbing/jobs/{id}\n  method: get\n  operationId: getDubbingJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dubbing/jobs/{id}/result\n  method: get\n  operationId: getDubbingJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/startpinch-com/agentic-access/startpinch-com-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- Company
- Speech Translation
- Video Dubbing
- Real-Time Translation
- Voice AI
- Audio Processing
- Subtitles
- MCP
---
