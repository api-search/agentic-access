---
acting_count: 0
action_class_counts:
  connected: 31
api_specs:
- filename: bringnoise-com-blog-api-openapi.yml
  format: yaml
  label: Noise Blog API
  slug: bringnoise-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-blog-api-openapi.yml
- filename: bringnoise-com-discover-api-openapi.yml
  format: yaml
  label: Noise Discover API
  slug: bringnoise-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-discover-api-openapi.yml
- filename: bringnoise-com-episodes-api-openapi.yml
  format: yaml
  label: Noise Episodes API
  slug: bringnoise-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-episodes-api-openapi.yml
- filename: bringnoise-com-people-api-openapi.yml
  format: yaml
  label: Noise People API
  slug: bringnoise-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-people-api-openapi.yml
- filename: bringnoise-com-shows-api-openapi.yml
  format: yaml
  label: Noise Shows API
  slug: bringnoise-com-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-shows-api-openapi.yml
- filename: bringnoise-com-topics-api-openapi.yml
  format: yaml
  label: Noise Topics API
  slug: bringnoise-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-topics-api-openapi.yml
- filename: bringnoise-com-transcripts-api-openapi.yml
  format: yaml
  label: Noise Transcripts API
  slug: bringnoise-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-transcripts-api-openapi.yml
- filename: bringnoise-com-votes-api-openapi.yml
  format: yaml
  label: Noise Votes API
  slug: bringnoise-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-votes-api-openapi.yml
consequence_counts:
  read: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Noise Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Noise exposes 31 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Noise
provider_slug: bringnoise-com
slug: bringnoise-com-agentic-access
source_filename: bringnoise-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/bringnoise-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 31\n  by_consequence:\n    read: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/transcripts/search\n  method: get\n  operationId: searchTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/episodes/{id}\n  method: get\n  operationId: getEpisodeTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/speakers\n\
  \  method: get\n  operationId: searchSpeakers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/summary\n  method: get\n  operationId: getTranscriptCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/index\n  method: get\n  operationId: listTranscribedEpisodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explore\n  method: get\n  operationId: listShows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shows/lookup\n  method: get\n  operationId: lookupShows\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shows/{slug}\n  method: get\n  operationId: getShow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/episodes/{id}\n  method: get\n  operationId: getEpisode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/showpage/{show}\n  method: get\n  operationId: getShowPageBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/search\n  method: get\n  operationId: searchShowsByTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/shows/{id}\n  method: get\n\
  \  operationId: getShowTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/shows/{id}/similar\n  method: get\n  operationId: findSimilarShows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/feed\n  method: get\n  operationId: getDiscoverFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/p/{slug}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{handle}\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guests\n  method: get\n  operationId: listGuests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}/standings\n  method: get\n  operationId: getVoteStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/short/{show}/{word}\n  method: get\n  operationId: resolveShortLink\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topics\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topics/for\n  method: get\n  operationId: listTopicsForEpisodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topics/{slug}\n  method: get\n  operationId: getTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends\n  method: get\n  operationId: listTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/trends/{slug}\n  method: get\n  operationId: getTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/posts\n  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/posts/{slug}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/authors/{slug}\n  method: get\n  operationId: getBlogAuthor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/compare\n  method: get\n  operationId: listComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blog/compare/{slug}\n  method: get\n  operationId: getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bringnoise-com/agentic-access/bringnoise-com-agentic-access.yml
summary_line: 31 operations
tags:
- Company
- Podcasts
- Audience Engagement
- Community
- Free Platform
---
