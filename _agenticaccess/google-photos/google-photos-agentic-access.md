---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 8
api_specs:
- filename: google-photos-albums-api-openapi.yml
  format: yaml
  label: Google Photos Library Albums API
  slug: google-photos-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-photos/openapi/google-photos-albums-api-openapi.yml
- filename: google-photos-sharedalbums-api-openapi.yml
  format: yaml
  label: Google Photos Library Shared Albums API
  slug: google-photos-sharedalbums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-photos/openapi/google-photos-sharedalbums-api-openapi.yml
- filename: google-photos-media-items-api-openapi.yml
  format: yaml
  label: Google Photos Library Media Items API
  slug: google-photos-media-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-photos/openapi/google-photos-media-items-api-openapi.yml
consequence_counts:
  read: 8
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Photos Library Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Google Photos Library exposes 19 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Photos Library
provider_slug: google-photos
slug: google-photos-agentic-access
source_filename: google-photos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-photos-albums-api-openapi.yml, openapi/google-photos-media-items-api-openapi.yml,\n  openapi/google-photos-sharedalbums-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 11\n    connected: 8\n  by_consequence:\n    write: 11\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/albums/{albumsId}:share\n  method: post\n  operationId: photoslibrary.albums.share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums/{albumsId}\n  method: patch\n  operationId: photoslibrary.albums.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums/{albumsId}\n  method: get\n  operationId: photoslibrary.albums.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/albums/{albumsId}:batchRemoveMediaItems\n\
  \  method: post\n  operationId: photoslibrary.albums.batchRemoveMediaItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums/{albumsId}:unshare\n  method: post\n  operationId: photoslibrary.albums.unshare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums/{albumsId}:addEnrichment\n  method: post\n\
  \  operationId: photoslibrary.albums.addEnrichment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.appendonly\n    - https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums\n  method: post\n  operationId: photoslibrary.albums.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.appendonly\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/albums\n  method: get\n  operationId: photoslibrary.albums.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/albums/{albumsId}:batchAddMediaItems\n  method: post\n  operationId: photoslibrary.albums.batchAddMediaItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.appendonly\n    - https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mediaItems/{mediaItemsId}\n  method: get\n  operationId: photoslibrary.mediaItems.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mediaItems/{mediaItemsId}\n  method: patch\n  operationId: photoslibrary.mediaItems.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.edit.appcreateddata\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mediaItems\n  method: get\n  operationId: photoslibrary.mediaItems.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mediaItems:batchGet\n  method: get\n  operationId: photoslibrary.mediaItems.batchGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mediaItems:batchCreate\n\
  \  method: post\n  operationId: photoslibrary.mediaItems.batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.appendonly\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mediaItems:search\n  method: post\n  operationId: photoslibrary.mediaItems.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sharedAlbums/{sharedAlbumsId}\n\
  \  method: get\n  operationId: photoslibrary.sharedAlbums.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sharedAlbums:join\n  method: post\n  operationId: photoslibrary.sharedAlbums.join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sharedAlbums:leave\n  method: post\n  operationId: photoslibrary.sharedAlbums.leave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary.sharing\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sharedAlbums\n  method: get\n  operationId: photoslibrary.sharedAlbums.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/photoslibrary\n    - https://www.googleapis.com/auth/photoslibrary.readonly\n    - https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-photos/agentic-access/google-photos-agentic-access.yml
summary_line: 19 operations · 11 acting
tags:
- Albums
- Google
- Image
- Media
- Photos
- Sharing
- Storage
---
