---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 11
api_specs:
- filename: katto-tech-brand-kit-api-openapi.yml
  format: yaml
  label: Katto Brand Kit API
  slug: katto-tech-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-brand-kit-api-openapi.yml
- filename: katto-tech-connections-api-openapi.yml
  format: yaml
  label: Katto Connections API
  slug: katto-tech-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-connections-api-openapi.yml
- filename: katto-tech-jobs-api-openapi.yml
  format: yaml
  label: Katto Jobs API
  slug: katto-tech-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-jobs-api-openapi.yml
- filename: katto-tech-me-api-openapi.yml
  format: yaml
  label: Katto Me API
  slug: katto-tech-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-me-api-openapi.yml
- filename: katto-tech-scheduled-posts-api-openapi.yml
  format: yaml
  label: Katto Scheduled Posts API
  slug: katto-tech-scheduled-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-scheduled-posts-api-openapi.yml
- filename: katto-tech-uploads-api-openapi.yml
  format: yaml
  label: Katto Uploads API
  slug: katto-tech-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-uploads-api-openapi.yml
- filename: katto-tech-usage-api-openapi.yml
  format: yaml
  label: Katto Usage API
  slug: katto-tech-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-usage-api-openapi.yml
- filename: katto-tech-webhook-api-openapi.yml
  format: yaml
  label: Katto Webhook API
  slug: katto-tech-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/katto-tech/openapi/katto-tech-webhook-api-openapi.yml
consequence_counts:
  read: 11
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Katto Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Katto exposes 26 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Katto
provider_slug: katto-tech
slug: katto-tech-agentic-access
source_filename: katto-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/katto-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 15\n    connected: 11\n  by_consequence:\n    write: 15\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: delete\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/clips\n  method: get\n  operationId: getJobClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/clips\n  method: post\n  operationId: createClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/rerender\n  method: post\n  operationId: rerenderClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/rerenders/{rerender_id}\n  method: get\n  operationId: getRerender\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-kit\n  method: get\n  operationId: getBrandKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/more\n  method: post\n  operationId: requestMoreClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/translate-captions\n  method: post\n  operationId: translateClipCaptions\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/retitle\n  method: post\n  operationId: retitleClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/publish\n  method: post\n  operationId: publishClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n\
  \  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled-posts\n  method: get\n  operationId: listScheduledPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled-posts/{id}\n  method: delete\n  operationId: cancelScheduledPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/post-text\n  method: post\n  operationId: generatePostText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/adjust\n  method: post\n  operationId: adjustClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/hook\n  method: post\n  operationId: addHook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/clips/{index}/feedback\n  method: post\n  operationId: rateClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/katto-tech/agentic-access/katto-tech-agentic-access.yml
summary_line: 26 operations · 15 acting
tags:
- Artificial Intelligence
- Video
- Clip
- Social Media
- Software-as-a-Service
---
