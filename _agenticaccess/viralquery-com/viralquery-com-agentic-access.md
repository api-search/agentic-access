---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 11
api_specs:
- filename: viralquery-com-api-keys-api-openapi.yml
  format: yaml
  label: ViralQuery Api Keys API
  slug: viralquery-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-api-keys-api-openapi.yml
- filename: viralquery-com-events-api-openapi.yml
  format: yaml
  label: ViralQuery Events API
  slug: viralquery-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-events-api-openapi.yml
- filename: viralquery-com-health-api-openapi.yml
  format: yaml
  label: ViralQuery Health API
  slug: viralquery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-health-api-openapi.yml
- filename: viralquery-com-hooks-api-openapi.yml
  format: yaml
  label: ViralQuery Hooks API
  slug: viralquery-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-hooks-api-openapi.yml
- filename: viralquery-com-library-api-openapi.yml
  format: yaml
  label: ViralQuery Library API
  slug: viralquery-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-library-api-openapi.yml
- filename: viralquery-com-outliers-api-openapi.yml
  format: yaml
  label: ViralQuery Outliers API
  slug: viralquery-com-outliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-outliers-api-openapi.yml
- filename: viralquery-com-pricing-api-openapi.yml
  format: yaml
  label: ViralQuery Pricing API
  slug: viralquery-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-pricing-api-openapi.yml
- filename: viralquery-com-rules-api-openapi.yml
  format: yaml
  label: ViralQuery Rules API
  slug: viralquery-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-rules-api-openapi.yml
- filename: viralquery-com-scrolls-api-openapi.yml
  format: yaml
  label: ViralQuery Scrolls API
  slug: viralquery-com-scrolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-scrolls-api-openapi.yml
- filename: viralquery-com-subscribe-api-openapi.yml
  format: yaml
  label: ViralQuery Subscribe API
  slug: viralquery-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-subscribe-api-openapi.yml
- filename: viralquery-com-trends-api-openapi.yml
  format: yaml
  label: ViralQuery Trends API
  slug: viralquery-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-trends-api-openapi.yml
- filename: viralquery-com-usage-api-openapi.yml
  format: yaml
  label: ViralQuery Usage API
  slug: viralquery-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-usage-api-openapi.yml
- filename: viralquery-com-workspace-api-openapi.yml
  format: yaml
  label: ViralQuery Workspace API
  slug: viralquery-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viralquery-com/openapi/viralquery-com-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ViralQuery Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/subscribe
operation_count: 24
overview: 'ViralQuery exposes 24 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ViralQuery
provider_slug: viralquery-com
slug: viralquery-com-agentic-access
source_filename: viralquery-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/viralquery-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 11\n    acting: 13\n  by_consequence:\n    read: 11\n    physical: 1\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n\
  \  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscribe\n  method: post\n  operationId: subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribe/claim\n  method: post\n  operationId: claimSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api_keys/recover\n  method: post\n  operationId: recover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api_keys/reissue\n  method: post\n  operationId: reissue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspace\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/workspace\n  method: post\n  operationId: setWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspace\n  method: put\n  operationId: updateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules\n  method: get\n  operationId: getRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules\n  method: put\n  operationId: putRules\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/items\n  method: post\n  operationId: addRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/items/archive\n  method: post\n  operationId: archiveRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrolls\n  method: post\n  operationId:\
  \ createScroll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrolls\n  method: get\n  operationId: getScroll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/library/video-metadata\n  method: post\n  operationId: updateVideoAgentMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/library/archive\n  method: post\n  operationId: archiveLibraryVideo\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/library/archive/batch\n  method: post\n  operationId: batchArchiveLibraryVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/library\n  method: get\n  operationId: getLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outliers\n  method: get\n  operationId: getOutliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hooks\n  method: get\n  operationId: getHooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/viralquery-com/agentic-access/viralquery-com-agentic-access.yml
summary_line: 24 operations · 13 acting
tags:
- Video-Research
- Agent Tools
- Content inspiration
---
