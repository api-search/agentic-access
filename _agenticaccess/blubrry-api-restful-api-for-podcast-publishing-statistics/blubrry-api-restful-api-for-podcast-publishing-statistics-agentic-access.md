---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 21
api_specs:
- filename: blubrry-api-restful-api-for-podcast-publishing-statistics-episode-api-openapi.yml
  format: yaml
  label: Blubrry API Episode API
  slug: blubrry-api-restful-api-for-podcast-publishing-statistics-episode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blubrry-api-restful-api-for-podcast-publishing-statistics/openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-episode-api-openapi.yml
- filename: blubrry-api-restful-api-for-podcast-publishing-statistics-media-api-openapi.yml
  format: yaml
  label: Blubrry API Media API
  slug: blubrry-api-restful-api-for-podcast-publishing-statistics-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blubrry-api-restful-api-for-podcast-publishing-statistics/openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-media-api-openapi.yml
- filename: blubrry-api-restful-api-for-podcast-publishing-statistics-statistics-api-openapi.yml
  format: yaml
  label: Blubrry API Statistics API
  slug: blubrry-api-restful-api-for-podcast-publishing-statistics-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blubrry-api-restful-api-for-podcast-publishing-statistics/openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-statistics-api-openapi.yml
consequence_counts:
  read: 21
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blubrry API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Blubrry API exposes 31 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blubrry API
provider_slug: blubrry-api-restful-api-for-podcast-publishing-statistics
slug: blubrry-api-restful-api-for-podcast-publishing-statistics-agentic-access
source_filename: blubrry-api-restful-api-for-podcast-publishing-statistics-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-episode-api-openapi.yml,\n  openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-media-api-openapi.yml, openapi/blubrry-api-restful-api-for-podcast-publishing-statistics-statistics-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 21\n    acting: 10\n  by_consequence:\n    read: 21\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /episode/{keyword}/\n  method: get\n  operationId: listEpisodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /episode/{keyword}/{episode_id}/\n  method: get\n  operationId: getEpisode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /episode/{keyword}/add\n  method: post\n  operationId: createEpisode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /episode/{keyword}/update/{episode_id}/\n  method: post\n  operationId: updateEpisode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /episode/{keyword}/update-image/{episode_id}/\n\
  \  method: put\n  operationId: updateEpisodeImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /episode/{keyword}/delete-image/{episode_id}/\n  method: delete\n  operationId: deleteEpisodeImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /episode/{keyword}/?limit={limit}&offset={offset}\n  method: get\n  operationId: getEpisodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/index.{format}\n  method:\
  \ get\n  operationId: listShows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{keyword}/index.{format}\n  method: get\n  operationId: listShowMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{keyword}/{filename}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{keyword}/{filename}\n  method: put\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{keyword}/{filename}\n\
  \  method: delete\n  operationId: deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{keyword}/migrate_add.json\n  method: post\n  operationId: migrateAddMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{keyword}/migrate_remove.json\n  method: post\n  operationId: migrateRemoveMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /media/{keyword}/migrate_status.json\n  method: get\n  operationId: getMigrationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{keyword}/{mediafile.ext}\n  method: delete\n  operationId: deleteMediaByKeywordByMediafileExt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{keyword}/{mediafile.ext}\n  method: get\n  operationId: publishMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{keyword}/{mediafile.ext}\n  method: put\n  operationId: putMediaByKeywordByMediafileExt\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats/index.{format}\n  method: get\n  operationId: listStatsShows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/summary.{format}\n  method: get\n  operationId: getShowStatsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/show-episodes/\n  method: get\n  operationId: getShowEpisodeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/\n\
  \  method: get\n  operationId: getShowMonthlyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/countries/\n  method: get\n  operationId: getShowCountryStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/app-types/\n  method: get\n  operationId: getShowAppTypeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/apps/\n  method: get\n  operationId: getShowAppStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/episodes/\n  method: get\n  operationId: listStatsEpisodes\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/{episode_id}/countries/\n  method: get\n  operationId: getEpisodeCountryStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/{episode_id}/app-types/\n  method: get\n  operationId: getEpisodeAppTypeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/{episode_id}/apps/\n  method: get\n  operationId: getEpisodeAppStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/widget/preview.json\n  method: get\n  operationId: getStatsWidgetPreview\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{keyword}/totals.json\n  method: get\n  operationId: getShowStatsTotals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blubrry-api-restful-api-for-podcast-publishing-statistics/agentic-access/blubrry-api-restful-api-for-podcast-publishing-statistics-agentic-access.yml
summary_line: 31 operations · 10 acting
tags:
- Podcasts
- Audio
- Media
- Publishing
- Statistics
---
