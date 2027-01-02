---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: musixmatch-album-api-openapi.yml
  format: yaml
  label: Musixmatch Album API
  slug: musixmatch-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-album-api-openapi.yml
- filename: musixmatch-artist-api-openapi.yml
  format: yaml
  label: Musixmatch Artist API
  slug: musixmatch-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-artist-api-openapi.yml
- filename: musixmatch-lyrics-api-openapi.yml
  format: yaml
  label: Musixmatch Lyrics API
  slug: musixmatch-lyrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-lyrics-api-openapi.yml
- filename: musixmatch-snippets-api-openapi.yml
  format: yaml
  label: Musixmatch Snippets API
  slug: musixmatch-snippets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-snippets-api-openapi.yml
- filename: musixmatch-subtitle-api-openapi.yml
  format: yaml
  label: Musixmatch Subtitle API
  slug: musixmatch-subtitle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-subtitle-api-openapi.yml
- filename: musixmatch-track-api-openapi.yml
  format: yaml
  label: Musixmatch Track API
  slug: musixmatch-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-track-api-openapi.yml
- filename: musixmatch-charts-api-openapi.yml
  format: yaml
  label: Musixmatch Charts API
  slug: musixmatch-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-charts-api-openapi.yml
- filename: musixmatch-enterprise-api-openapi.yml
  format: yaml
  label: Musixmatch Enterprise API
  slug: musixmatch-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-enterprise-api-openapi.yml
- filename: musixmatch-matcher-api-openapi.yml
  format: yaml
  label: Musixmatch Matcher API
  slug: musixmatch-matcher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musixmatch/openapi/musixmatch-matcher-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Musixmatch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Musixmatch exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Musixmatch
provider_slug: musixmatch
slug: musixmatch-agentic-access
source_filename: musixmatch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/musixmatch-openapi-original.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /album.tracks.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /album.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artist.related.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artist.albums.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artist.search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artist.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /matcher.subtitle.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /matcher.track.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /matcher.lyrics.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track.snippet.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track.lyrics.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track.subtitle.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track.search\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chart.tracks.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chart.artists.get\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/musixmatch/agentic-access/musixmatch-agentic-access.yml
summary_line: 16 operations
tags:
- Lyrics
- Music
- Translation
- Data
- Royalties
- Catalog
- Music Tech
---
