---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: appsigma-io-applications-api-openapi.yml
  format: yaml
  label: AppSigma Applications API
  slug: appsigma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-applications-api-openapi.yml
- filename: appsigma-io-charts-api-openapi.yml
  format: yaml
  label: AppSigma Charts API
  slug: appsigma-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-charts-api-openapi.yml
- filename: appsigma-io-developers-api-openapi.yml
  format: yaml
  label: AppSigma Developers API
  slug: appsigma-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-developers-api-openapi.yml
- filename: appsigma-io-editorialitems-api-openapi.yml
  format: yaml
  label: AppSigma Editorial Items API
  slug: appsigma-io-editorialitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-editorialitems-api-openapi.yml
- filename: appsigma-io-events-api-openapi.yml
  format: yaml
  label: AppSigma Events API
  slug: appsigma-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-events-api-openapi.yml
- filename: appsigma-io-search-api-openapi.yml
  format: yaml
  label: AppSigma Search API
  slug: appsigma-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-search-api-openapi.yml
- filename: appsigma-io-usage-api-openapi.yml
  format: yaml
  label: AppSigma Usage API
  slug: appsigma-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-usage-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AppSigma Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'AppSigma exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AppSigma
provider_slug: appsigma-io
slug: appsigma-io-agentic-access
source_filename: appsigma-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/appsigma-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /applications\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{id}\n  method: get\n  operationId: getApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/reviews\n  method: get\n\
  \  operationId: listApplicationReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/versions\n  method: get\n  operationId: listApplicationVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/similars\n  method: get\n  operationId: listSimilarApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/price-changes\n  method: get\n  operationId: listApplicationPriceChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/editorial-items\n  method:\
  \ get\n  operationId: listApplicationEditorialItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/events\n  method: get\n  operationId: listApplicationEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/in-app-purchases\n  method: get\n  operationId: listApplicationInAppPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/rating-histogram\n  method: get\n  operationId: getApplicationRatingHistogram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/ratings-by-version\n\
  \  method: get\n  operationId: listApplicationRatingsByVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/review-histogram\n  method: get\n  operationId: getApplicationReviewHistogram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationId}/chart-history\n  method: get\n  operationId: listApplicationChartHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/positions\n  method: get\n  operationId: listChartPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/history\n  method: get\n  operationId:\
  \ getChartHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers/{id}\n  method: get\n  operationId: getDeveloper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers/{developerId}/applications\n  method: get\n  operationId: listDeveloperApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers/{developerId}/events\n  method: get\n  operationId: listDeveloperEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /editorial-items/{id}\n  method: get\n  operationId: getEditorialItem\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/applications\n  method: get\n  operationId: searchApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/appsigma-io/agentic-access/appsigma-io-agentic-access.yml
summary_line: 22 operations
tags:
- ASO
- App Store Analytics
- Keyword Tracking
- Review Insights
- Chart Tracking
- AI Agents
---
