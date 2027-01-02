---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 17
api_specs:
- filename: shortgenius-com-audio-api-openapi.yml
  format: yaml
  label: ShortGenius Audio API
  slug: shortgenius-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-audio-api-openapi.yml
- filename: shortgenius-com-connections-api-openapi.yml
  format: yaml
  label: ShortGenius Connections API
  slug: shortgenius-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-connections-api-openapi.yml
- filename: shortgenius-com-credits-api-openapi.yml
  format: yaml
  label: ShortGenius Credits API
  slug: shortgenius-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-credits-api-openapi.yml
- filename: shortgenius-com-health-api-openapi.yml
  format: yaml
  label: ShortGenius Health API
  slug: shortgenius-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-health-api-openapi.yml
- filename: shortgenius-com-images-api-openapi.yml
  format: yaml
  label: ShortGenius Images API
  slug: shortgenius-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-images-api-openapi.yml
- filename: shortgenius-com-music-api-openapi.yml
  format: yaml
  label: ShortGenius Music API
  slug: shortgenius-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-music-api-openapi.yml
- filename: shortgenius-com-series-api-openapi.yml
  format: yaml
  label: ShortGenius Series API
  slug: shortgenius-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-series-api-openapi.yml
- filename: shortgenius-com-videos-api-openapi.yml
  format: yaml
  label: ShortGenius Videos API
  slug: shortgenius-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-videos-api-openapi.yml
- filename: shortgenius-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: ShortGenius Webhook Endpoints API
  slug: shortgenius-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-webhook-endpoints-api-openapi.yml
consequence_counts:
  read: 17
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ShortGenius Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'ShortGenius exposes 29 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ShortGenius
provider_slug: shortgenius-com
slug: shortgenius-com-agentic-access
source_filename: shortgenius-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shortgenius-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 17\n    acting: 12\n  by_consequence:\n    read: 17\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /music/genres\n  method: get\n  operationId: getMusicGenres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /music/genres/{id}\n  method: get\n  operationId: getMusic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/drafts\n  method:\
  \ post\n  operationId: draftVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/drafts/url\n  method: post\n  operationId: draftVideoFromURL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/drafts/script\n  method: post\n  operationId: draftVideoFromScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /videos/drafts/quiz\n  method: post\n  operationId: draftQuizVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/drafts/news\n  method: post\n  operationId: draftNewsVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: get\n  operationId: getVideos\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/topics\n  method: post\n  operationId: generateVideoTopics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /series\n  method: post\n  operationId: createSeries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /series\n  method: get\n  operationId: getAllSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /series/{id}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: get\n  operationId: getConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: checkHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images\n\
  \  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images\n  method: get\n  operationId: getImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{id}\n  method: get\n  operationId: getImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/styles\n  method: get\n  operationId: getImageStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/speech\n  method: post\n  operationId:\
  \ createSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio\n  method: get\n  operationId: getAllAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/{id}\n  method: get\n  operationId: getAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/voices\n  method: get\n  operationId: getVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/voices/{id}\n  method: get\n  operationId: getVoice\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook_endpoints/{id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shortgenius-com/agentic-access/shortgenius-com-agentic-access.yml
summary_line: 29 operations · 12 acting
tags:
- Artificial Intelligence
- Video
- Advertising
- Social Media
- Automation
---
