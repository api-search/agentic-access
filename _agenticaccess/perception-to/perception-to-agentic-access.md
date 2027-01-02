---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 21
api_specs:
- filename: perception-to-brains-api-openapi.yml
  format: yaml
  label: Perception Brains API
  slug: perception-to-brains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-brains-api-openapi.yml
- filename: perception-to-channel-volume-api-openapi.yml
  format: yaml
  label: Perception Channel Volume API
  slug: perception-to-channel-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-channel-volume-api-openapi.yml
- filename: perception-to-cohorts-api-openapi.yml
  format: yaml
  label: Perception Cohorts API
  slug: perception-to-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-cohorts-api-openapi.yml
- filename: perception-to-evadometer-api-openapi.yml
  format: yaml
  label: Perception Evadometer API
  slug: perception-to-evadometer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-evadometer-api-openapi.yml
- filename: perception-to-fear-greed-index-api-openapi.yml
  format: yaml
  label: Perception Fear Greed Index API
  slug: perception-to-fear-greed-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-fear-greed-index-api-openapi.yml
- filename: perception-to-feed-api-openapi.yml
  format: yaml
  label: Perception Feed API
  slug: perception-to-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-feed-api-openapi.yml
- filename: perception-to-grouped-data-api-openapi.yml
  format: yaml
  label: Perception Grouped Data API
  slug: perception-to-grouped-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-grouped-data-api-openapi.yml
- filename: perception-to-health-api-openapi.yml
  format: yaml
  label: Perception Health API
  slug: perception-to-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-health-api-openapi.yml
- filename: perception-to-index-api-openapi.yml
  format: yaml
  label: Perception Index API
  slug: perception-to-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-index-api-openapi.yml
- filename: perception-to-indices-api-openapi.yml
  format: yaml
  label: Perception Indices API
  slug: perception-to-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-indices-api-openapi.yml
- filename: perception-to-intelligence-api-openapi.yml
  format: yaml
  label: Perception Intelligence API
  slug: perception-to-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-intelligence-api-openapi.yml
- filename: perception-to-sentiment-metrics-api-openapi.yml
  format: yaml
  label: Perception Sentiment Metrics API
  slug: perception-to-sentiment-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-sentiment-metrics-api-openapi.yml
- filename: perception-to-spaces-api-openapi.yml
  format: yaml
  label: Perception Spaces API
  slug: perception-to-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-spaces-api-openapi.yml
- filename: perception-to-transparency-index-api-openapi.yml
  format: yaml
  label: Perception Transparency Index API
  slug: perception-to-transparency-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-transparency-index-api-openapi.yml
- filename: perception-to-trends-api-openapi.yml
  format: yaml
  label: Perception Trends API
  slug: perception-to-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-trends-api-openapi.yml
- filename: perception-to-workflow-runs-api-openapi.yml
  format: yaml
  label: Perception Workflow Runs API
  slug: perception-to-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-workflow-runs-api-openapi.yml
consequence_counts:
  read: 21
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Perception Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Perception exposes 22 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Perception
provider_slug: perception-to
slug: perception-to-agentic-access
source_filename: perception-to-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/perception-to-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 21\n    acting: 1\n  by_consequence:\n    read: 21\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /feed\n  method: get\n  operationId: searchArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence\n  method: get\n  operationId: getIntelligence\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intelligence/categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sentiment-metrics\n  method: get\n  operationId: getSentimentMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fear-greed-index\n  method: get\n  operationId: getFearGreedIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel-volume\n  method: get\n  operationId: getChannelVolume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /grouped-data\n  method: post\n  operationId: getEntityMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cohorts\n  method: get\n  operationId: getCohortSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evadometer\n  method: get\n  operationId: getEvadometer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evadometer/leaderboard\n  method: get\n  operationId: getEvadometerLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evadometer/{ticker}\n  method: get\n  operationId: getEvadometerByTicker\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index\n  method: get\n  operationId: getPerceptionIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices\n  method: get\n  operationId: getIndexPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/dominance\n  method: get\n  operationId: getNarrativeDominance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transparency-index\n  method: get\n  operationId: getTransparencyIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /transparency-index/leaderboard\n  method: get\n  operationId: getTransparencyLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transparency-index/{ticker}\n  method: get\n  operationId: getTransparencyByTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spaces/{id}/rows\n  method: get\n  operationId: getSpaceRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brains/{id}\n  method: get\n  operationId: getBrain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow-runs\n  method: post\n  operationId: recordWorkflowRun\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/perception-to/agentic-access/perception-to-agentic-access.yml
summary_line: 22 operations · 1 acting
tags:
- Company
- Digital Assets
- Research
- Finance
- Strategy
- Advisory
---
