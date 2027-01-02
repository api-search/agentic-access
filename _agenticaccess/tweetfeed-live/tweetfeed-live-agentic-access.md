---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: tweetfeed-live-blocklist-api-openapi.yml
  format: yaml
  label: TweetFeed Blocklist API
  slug: tweetfeed-live-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-blocklist-api-openapi.yml
- filename: tweetfeed-live-campaigns-api-openapi.yml
  format: yaml
  label: TweetFeed Campaigns API
  slug: tweetfeed-live-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-campaigns-api-openapi.yml
- filename: tweetfeed-live-contributors-api-openapi.yml
  format: yaml
  label: TweetFeed Contributors API
  slug: tweetfeed-live-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-contributors-api-openapi.yml
- filename: tweetfeed-live-counts-api-openapi.yml
  format: yaml
  label: TweetFeed Counts API
  slug: tweetfeed-live-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-counts-api-openapi.yml
- filename: tweetfeed-live-ioc-api-openapi.yml
  format: yaml
  label: TweetFeed Ioc API
  slug: tweetfeed-live-ioc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-ioc-api-openapi.yml
- filename: tweetfeed-live-manifest-api-openapi.yml
  format: yaml
  label: TweetFeed Manifest API
  slug: tweetfeed-live-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-manifest-api-openapi.yml
- filename: tweetfeed-live-since-api-openapi.yml
  format: yaml
  label: TweetFeed Since API
  slug: tweetfeed-live-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-since-api-openapi.yml
- filename: tweetfeed-live-status-api-openapi.yml
  format: yaml
  label: TweetFeed Status API
  slug: tweetfeed-live-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-status-api-openapi.yml
- filename: tweetfeed-live-taxii2-api-openapi.yml
  format: yaml
  label: TweetFeed Taxii2 API
  slug: tweetfeed-live-taxii2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-taxii2-api-openapi.yml
- filename: tweetfeed-live-trends-api-openapi.yml
  format: yaml
  label: TweetFeed Trends API
  slug: tweetfeed-live-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-trends-api-openapi.yml
- filename: tweetfeed-live-tweetfeed-api-api-openapi.yml
  format: yaml
  label: TweetFeed TweetFeed API
  slug: tweetfeed-live-tweetfeed-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweetfeed-live/openapi/tweetfeed-live-tweetfeed-api-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TweetFeed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'TweetFeed exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TweetFeed
provider_slug: tweetfeed-live
slug: tweetfeed-live-agentic-access
source_filename: tweetfeed-live-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tweetfeed-live-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/{time}\n  method: get\n  operationId: getIocsByWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{time}/{filter1}\n  method: get\n  operationId: getIocsByWindowFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{time}/{filter1}/{filter2}\n  method: get\n\
  \  operationId: getIocsByWindowTwoFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/since/{datetime}\n  method: get\n  operationId: getIocsSince\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/since/{datetime}/{filter1}\n  method: get\n  operationId: getIocsSinceFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/since/{datetime}/{filter1}/{filter2}\n  method: get\n  operationId: getIocsSinceTwoFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ioc\n  method: get\n  operationId: getIocByValue\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ioc/{value}\n  method: get\n  operationId: getIocByValuePath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns\n  method: get\n  operationId: getCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/iocs\n  method: get\n  operationId: getCampaignIocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}.csv\n\
  \  method: get\n  operationId: getCampaignCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}.stix.json\n  method: get\n  operationId: getCampaignStix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contributors\n  method: get\n  operationId: getContributors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocklist/{file}\n  method: get\n  operationId: getBlocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii2/\n  method: get\n  operationId: getTaxiiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/counts\n  method: get\n  operationId: getCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/manifest\n  method: get\n  operationId: getManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tweetfeed-live/agentic-access/tweetfeed-live-agentic-access.yml
summary_line: 20 operations
tags:
- Threat Intelligence
- IOC Feeds
- Twitter / X
- Free Feed
- Threat Hunting
---
