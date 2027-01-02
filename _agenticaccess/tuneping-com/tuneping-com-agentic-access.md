---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 31
api_specs:
- filename: tuneping-com-account-api-openapi.yml
  format: yaml
  label: Tuneping Account API
  slug: tuneping-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-account-api-openapi.yml
- filename: tuneping-com-artists-api-openapi.yml
  format: yaml
  label: Tuneping Artists API
  slug: tuneping-com-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-artists-api-openapi.yml
- filename: tuneping-com-charts-api-openapi.yml
  format: yaml
  label: Tuneping Charts API
  slug: tuneping-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-charts-api-openapi.yml
- filename: tuneping-com-health-api-openapi.yml
  format: yaml
  label: Tuneping Health API
  slug: tuneping-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-health-api-openapi.yml
- filename: tuneping-com-history-api-openapi.yml
  format: yaml
  label: Tuneping History API
  slug: tuneping-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-history-api-openapi.yml
- filename: tuneping-com-now-playing-api-openapi.yml
  format: yaml
  label: Tuneping Now Playing API
  slug: tuneping-com-now-playing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-now-playing-api-openapi.yml
- filename: tuneping-com-search-api-openapi.yml
  format: yaml
  label: Tuneping Search API
  slug: tuneping-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-search-api-openapi.yml
- filename: tuneping-com-stations-api-openapi.yml
  format: yaml
  label: Tuneping Stations API
  slug: tuneping-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stations-api-openapi.yml
- filename: tuneping-com-stream-api-openapi.yml
  format: yaml
  label: Tuneping Stream API
  slug: tuneping-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-stream-api-openapi.yml
- filename: tuneping-com-tracks-api-openapi.yml
  format: yaml
  label: Tuneping Tracks API
  slug: tuneping-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-tracks-api-openapi.yml
- filename: tuneping-com-webhooks-api-openapi.yml
  format: yaml
  label: Tuneping Webhooks API
  slug: tuneping-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-webhooks-api-openapi.yml
- filename: tuneping-com-wishlists-api-openapi.yml
  format: yaml
  label: Tuneping Wishlists API
  slug: tuneping-com-wishlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuneping-com/openapi/tuneping-com-wishlists-api-openapi.yml
consequence_counts:
  physical: 2
  read: 31
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tuneping Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{webhook_id}/deliveries/{delivery_id}/redeliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{webhook_id}/test
operation_count: 44
overview: 'Tuneping exposes 44 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 11 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tuneping
provider_slug: tuneping-com
slug: tuneping-com-agentic-access
source_filename: tuneping-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/tuneping-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 31\n    acting: 13\n  by_consequence:\n    read: 31\n    write: 11\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /now-playing/search\n  method: get\n  operationId: searchNowPlaying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /now-playing\n  method: get\n  operationId: batchNowPlaying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stations/{id}/now-playing\n\
  \  method: get\n  operationId: stationNowPlaying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stations\n  method: get\n  operationId: listStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stations/{id}\n  method: get\n  operationId: getStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stations/{id}/history\n  method: get\n  operationId: stationHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stations/{id}/title-changes\n  method: get\n  operationId: stationTitleChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{id}\n  method: get\n  operationId: getTrack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{id}/plays\n  method: get\n  operationId: getTrackPlays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artists/{id}\n  method: get\n  operationId: getArtist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artists/{id}/airplay\n  method: get\n  operationId: getArtistAirplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plays/search\n  method: get\n  operationId: searchPlays\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plays/search/summary\n  method: get\n  operationId: getPlaySearchSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/tracks\n  method: get\n  operationId: searchTracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/artists\n  method: get\n  operationId: searchArtists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/tracks\n  method: get\n  operationId: getTrackChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /charts/tracks/24h\n  method: get\n  operationId: getRecentTrackChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/artists\n  method: get\n  operationId: getArtistChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/keys/{key_id}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup\n  method: post\n  operationId: requestSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/verify\n  method: post\n  operationId: verifySignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/series\n  method: get\n  operationId: healthSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wishlists\n  method: get\n  operationId: listWishlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wishlists\n  method: post\n  operationId: createWishlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /wishlists\n  method: put\n  operationId: replaceWishlists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wishlists/{wishlist_id}\n  method: get\n  operationId: getWishlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wishlists/{wishlist_id}\n  method: patch\n  operationId: updateWishlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wishlists/{wishlist_id}\n\
  \  method: delete\n  operationId: deleteWishlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wishlists/matches\n  method: get\n  operationId: listAllWishlistMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wishlists/{wishlist_id}/matches\n  method: get\n  operationId: listWishlistMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook_id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/rotate-secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook_id}/deliveries/{delivery_id}/redeliver\n  method: post\n  operationId: redeliverWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream\n  method: get\n  operationId: streamEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tuneping-com/agentic-access/tuneping-com-agentic-access.yml
summary_line: 44 operations · 13 acting
tags:
- Internet Radio
- Airplay Search
- Play History
- Wishlist Alerts
- Music Metadata
---
