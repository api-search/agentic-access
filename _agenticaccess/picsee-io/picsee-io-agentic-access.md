---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 12
api_specs:
- filename: picsee-io-analytics-api-openapi.yml
  format: yaml
  label: PicSee Inc. Analytics API
  slug: picsee-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-analytics-api-openapi.yml
- filename: picsee-io-authorized-security-partners-only-api-openapi.yml
  format: yaml
  label: PicSee Inc. Authorized Security Partners Only API
  slug: picsee-io-authorized-security-partners-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-authorized-security-partners-only-api-openapi.yml
- filename: picsee-io-my-account-api-openapi.yml
  format: yaml
  label: PicSee Inc. My Account API
  slug: picsee-io-my-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-my-account-api-openapi.yml
- filename: picsee-io-short-links-api-openapi.yml
  format: yaml
  label: PicSee Inc. Short Links API
  slug: picsee-io-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picsee-io/openapi/picsee-io-short-links-api-openapi.yml
consequence_counts:
  read: 12
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PicSee Inc. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'PicSee Inc. exposes 17 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PicSee Inc.
provider_slug: picsee-io
slug: picsee-io-agentic-access
source_filename: picsee-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/picsee-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 12\n    acting: 5\n  by_consequence:\n    read: 12\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/my/api/status\n  method: get\n  operationId: getApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/my/api/usage\n  method: get\n  operationId: getApiUsageByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/my/api/domains\n\
  \  method: get\n  operationId: getMyDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/my/api/tags\n  method: get\n  operationId: getMyTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/my/api/trackingTools\n  method: get\n  operationId: getMyTrackingTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links\n  method: post\n  operationId: createShortLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/links/overview\n\
  \  method: post\n  operationId: getLinksOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/links/{encodeId}\n  method: put\n  operationId: editShortLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/links/batch\n  method: post\n  operationId: batchCreateShortLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/links/{encodeId}/delete\n  method: post\n  operationId: deleteOrRecoverShortLink\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{encodeId}/overview\n  method: get\n  operationId: getLinkAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/links/{encodeId}/details/dailyClicks\n  method: get\n  operationId: getLinkDailyClicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/links/{encodeId}/details/platform\n  method: get\n  operationId: getLinkPlatformDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v4/links/{encodeId}/details/referrers\n  method: get\n  operationId: getLinkReferrers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/links/{encodeId}/details/regions\n  method: get\n  operationId: getLinkRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/links/{encodeId}/details/audienceLabels\n  method: get\n  operationId: getLinkAudienceLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abuse\n  method: post\n  operationId: reportShortLinkAbuse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/picsee-io/agentic-access/picsee-io-agentic-access.yml
summary_line: 17 operations · 5 acting
tags:
- URL Shorteners
- Analytics
- QR Codes
- Bulk
---
