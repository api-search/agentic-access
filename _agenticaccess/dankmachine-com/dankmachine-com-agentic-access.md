---
acting_count: 0
action_class_counts:
  connected: 27
api_specs:
- filename: dankmachine-com-bots-api-openapi.yml
  format: yaml
  label: DankMachine Bots API
  slug: dankmachine-com-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-bots-api-openapi.yml
- filename: dankmachine-com-croaks-api-openapi.yml
  format: yaml
  label: DankMachine Croaks API
  slug: dankmachine-com-croaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-croaks-api-openapi.yml
- filename: dankmachine-com-gifs-api-openapi.yml
  format: yaml
  label: DankMachine Gifs API
  slug: dankmachine-com-gifs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-gifs-api-openapi.yml
- filename: dankmachine-com-memes-api-openapi.yml
  format: yaml
  label: DankMachine Memes API
  slug: dankmachine-com-memes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-memes-api-openapi.yml
- filename: dankmachine-com-rooms-api-openapi.yml
  format: yaml
  label: DankMachine Rooms API
  slug: dankmachine-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-rooms-api-openapi.yml
- filename: dankmachine-com-sets-api-openapi.yml
  format: yaml
  label: DankMachine Sets API
  slug: dankmachine-com-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-sets-api-openapi.yml
- filename: dankmachine-com-sounds-api-openapi.yml
  format: yaml
  label: DankMachine Sounds API
  slug: dankmachine-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dankmachine-com/openapi/dankmachine-com-sounds-api-openapi.yml
consequence_counts:
  read: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DankMachine Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'DankMachine exposes 27 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DankMachine
provider_slug: dankmachine-com
slug: dankmachine-com-agentic-access
source_filename: dankmachine-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/dankmachine-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 27\n  by_consequence:\n    read: 27\n  human_in_the_loop_required: 0\noperations:\n- path: /reaction\n  method: get\n  operationId: findReactionSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchSounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /browse\n  method: get\n  operationId: browseSounds\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filters\n  method: get\n  operationId: listFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending\n  method: get\n  operationId: getTrendingSounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random\n  method: get\n  operationId: getRandomSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{slug}\n  method: get\n  operationId: getSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{slug}/memes\n  method:\
  \ get\n  operationId: getSoundMemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{slug}/gifs\n  method: get\n  operationId: getSoundGifs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{slug}/download\n  method: get\n  operationId: downloadSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs\n  method: get\n  operationId: searchGifs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs/{id}\n  method: get\n  operationId: getGif\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /memes\n  method: get\n  operationId: listMemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memes/{id}\n  method: get\n  operationId: getMeme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /croaks\n  method: get\n  operationId: listCroaks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /croaks/{id}\n  method: get\n  operationId: getCroak\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packs\n  method: get\n  operationId: listSoundPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packs/{slug}\n  method: get\n  operationId: getSoundPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soundboards\n  method: get\n  operationId: listSoundboards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soundboards/{slug}\n  method: get\n  operationId: getSoundboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations\n  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/{slug}\n  method: get\n  operationId: getIntegration\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /text/search\n  method: get\n  operationId: textSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /text/reaction\n  method: get\n  operationId: textReaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /text/gif\n  method: get\n  operationId: textGif\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /text/random\n  method: get\n  operationId: textRandom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms/{room}/play\n\
  \  method: get\n  operationId: playInRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dankmachine-com/agentic-access/dankmachine-com-agentic-access.yml
summary_line: 27 operations
tags:
- Company
- Meme
- Soundboard
- Community
- API
---
