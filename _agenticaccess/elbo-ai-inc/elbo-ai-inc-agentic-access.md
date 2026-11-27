---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: elbo-ai-inc-audio-uploads-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Audio Uploads API
  slug: elbo-ai-inc-audio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-audio-uploads-api-openapi.yml
- filename: elbo-ai-inc-text-to-speech-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Text to Speech API
  slug: elbo-ai-inc-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-text-to-speech-api-openapi.yml
- filename: elbo-ai-inc-usage-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Usage API
  slug: elbo-ai-inc-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-usage-api-openapi.yml
- filename: elbo-ai-inc-videos-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Videos API
  slug: elbo-ai-inc-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-videos-api-openapi.yml
- filename: elbo-ai-inc-voices-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Voices API
  slug: elbo-ai-inc-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-voices-api-openapi.yml
- filename: elbo-ai-inc-puppets-api-openapi.yml
  format: yaml
  label: Puppetry Puppets API
  slug: elbo-ai-inc-puppets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-puppets-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Puppetry Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Puppetry exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Puppetry
provider_slug: elbo-ai-inc
slug: elbo-ai-inc-agentic-access
source_filename: elbo-ai-inc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/elbo-ai-inc-audio-uploads-api-openapi.yml, openapi/elbo-ai-inc-puppets-api-openapi.yml,\n  openapi/elbo-ai-inc-text-to-speech-api-openapi.yml, openapi/elbo-ai-inc-usage-api-openapi.yml,\n  openapi/elbo-ai-inc-videos-api-openapi.yml, openapi/elbo-ai-inc-voices-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/uploads/audio-url\n  method: post\n  operationId: createHostedAudioUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/puppets\n  method: get\n  operationId: listPuppets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/puppets\n  method: post\n  operationId: createPuppet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/puppets/{puppetId}\n  method: get\n  operationId: getPuppet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/puppets/{puppetId}\n  method: delete\n  operationId:\
  \ deletePuppet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tts/puppetry\n  method: post\n  operationId: createPuppetrySpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: getDeveloperApiUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos/text\n  method: post\n  operationId: createVideoFromText\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/audio\n  method: post\n  operationId: createVideoFromAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/{jobId}\n  method: get\n  operationId: getVideoJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voices/puppetry\n  method: get\n  operationId: listPuppetryVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/elbo-ai-inc/agentic-access/elbo-ai-inc-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Video
- Text-to-Speech
- Voice
- Generative AI
- Avatars
- Content Creation
- Developer API
- MCP
---
