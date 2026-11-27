---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 13
api_specs:
- filename: openmayhem-ai-artifacts-api-openapi.yml
  format: yaml
  label: OpenMayhem Artifacts API
  slug: openmayhem-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-artifacts-api-openapi.yml
- filename: openmayhem-ai-audio-api-openapi.yml
  format: yaml
  label: OpenMayhem Audio API
  slug: openmayhem-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-audio-api-openapi.yml
- filename: openmayhem-ai-balance-api-openapi.yml
  format: yaml
  label: OpenMayhem Balance API
  slug: openmayhem-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-balance-api-openapi.yml
- filename: openmayhem-ai-completions-api-openapi.yml
  format: yaml
  label: OpenMayhem Completions API
  slug: openmayhem-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-completions-api-openapi.yml
- filename: openmayhem-ai-count-tokens-api-openapi.yml
  format: yaml
  label: OpenMayhem Count Tokens API
  slug: openmayhem-ai-count-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-count-tokens-api-openapi.yml
- filename: openmayhem-ai-decisions-api-openapi.yml
  format: yaml
  label: OpenMayhem Decisions API
  slug: openmayhem-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-decisions-api-openapi.yml
- filename: openmayhem-ai-embeddings-api-openapi.yml
  format: yaml
  label: OpenMayhem Embeddings API
  slug: openmayhem-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-embeddings-api-openapi.yml
- filename: openmayhem-ai-estimates-api-openapi.yml
  format: yaml
  label: OpenMayhem Estimates API
  slug: openmayhem-ai-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-estimates-api-openapi.yml
- filename: openmayhem-ai-images-api-openapi.yml
  format: yaml
  label: OpenMayhem Images API
  slug: openmayhem-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-images-api-openapi.yml
- filename: openmayhem-ai-jobs-api-openapi.yml
  format: yaml
  label: OpenMayhem Jobs API
  slug: openmayhem-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-jobs-api-openapi.yml
- filename: openmayhem-ai-models-api-openapi.yml
  format: yaml
  label: OpenMayhem Models API
  slug: openmayhem-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-models-api-openapi.yml
- filename: openmayhem-ai-music-api-openapi.yml
  format: yaml
  label: OpenMayhem Music API
  slug: openmayhem-ai-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-music-api-openapi.yml
- filename: openmayhem-ai-profile-api-openapi.yml
  format: yaml
  label: OpenMayhem Profile API
  slug: openmayhem-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-profile-api-openapi.yml
- filename: openmayhem-ai-requests-api-openapi.yml
  format: yaml
  label: OpenMayhem Requests API
  slug: openmayhem-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-requests-api-openapi.yml
- filename: openmayhem-ai-responses-api-openapi.yml
  format: yaml
  label: OpenMayhem Responses API
  slug: openmayhem-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-responses-api-openapi.yml
- filename: openmayhem-ai-tokenize-api-openapi.yml
  format: yaml
  label: OpenMayhem Tokenize API
  slug: openmayhem-ai-tokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-tokenize-api-openapi.yml
- filename: openmayhem-ai-videos-api-openapi.yml
  format: yaml
  label: OpenMayhem Videos API
  slug: openmayhem-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-videos-api-openapi.yml
- filename: openmayhem-ai-workflows-api-openapi.yml
  format: yaml
  label: OpenMayhem Workflows API
  slug: openmayhem-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-workflows-api-openapi.yml
- filename: openmayhem-ai-chat-completions-api-openapi.yml
  format: yaml
  label: OpenMayhem Chat Completions API
  slug: openmayhem-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmayhem-ai/openapi/openmayhem-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 13
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenMayhem Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'OpenMayhem exposes 30 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenMayhem
provider_slug: openmayhem-ai
slug: openmayhem-ai-agentic-access
source_filename: openmayhem-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openmayhem-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 17\n    connected: 13\n  by_consequence:\n    write: 17\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /chat/completions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /completions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decisions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decisions/flash-jev\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokenize\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /count_tokens\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /estimates\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/speech\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcriptions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /audio/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /music/generations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /jobs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{id}/link\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/by-id\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/by-id/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/by-id/activity\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/by-id/availability\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/by-id/pricing-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openmayhem-ai/agentic-access/openmayhem-ai-agentic-access.yml
summary_line: 30 operations · 17 acting
tags:
- Inference
- Marketplace
- Models
- Peer-to-Peer
---
