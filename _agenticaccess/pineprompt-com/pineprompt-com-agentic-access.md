---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 37
api_specs:
- filename: pineprompt-com-analytics-api-openapi.yml
  format: yaml
  label: Pineprompt Analytics API
  slug: pineprompt-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-analytics-api-openapi.yml
- filename: pineprompt-com-brand-mentions-api-openapi.yml
  format: yaml
  label: Pineprompt Brand Mentions API
  slug: pineprompt-com-brand-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-brand-mentions-api-openapi.yml
- filename: pineprompt-com-brands-api-openapi.yml
  format: yaml
  label: Pineprompt Brands API
  slug: pineprompt-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-brands-api-openapi.yml
- filename: pineprompt-com-citations-api-openapi.yml
  format: yaml
  label: Pineprompt Citations API
  slug: pineprompt-com-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-citations-api-openapi.yml
- filename: pineprompt-com-me-api-openapi.yml
  format: yaml
  label: Pineprompt Me API
  slug: pineprompt-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-me-api-openapi.yml
- filename: pineprompt-com-monitors-api-openapi.yml
  format: yaml
  label: Pineprompt Monitors API
  slug: pineprompt-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-monitors-api-openapi.yml
- filename: pineprompt-com-organizations-api-openapi.yml
  format: yaml
  label: Pineprompt Organizations API
  slug: pineprompt-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-organizations-api-openapi.yml
- filename: pineprompt-com-projects-api-openapi.yml
  format: yaml
  label: Pineprompt Projects API
  slug: pineprompt-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-projects-api-openapi.yml
- filename: pineprompt-com-prompts-api-openapi.yml
  format: yaml
  label: Pineprompt Prompts API
  slug: pineprompt-com-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-prompts-api-openapi.yml
- filename: pineprompt-com-responses-api-openapi.yml
  format: yaml
  label: Pineprompt Responses API
  slug: pineprompt-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-responses-api-openapi.yml
- filename: pineprompt-com-segments-api-openapi.yml
  format: yaml
  label: Pineprompt Segments API
  slug: pineprompt-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-segments-api-openapi.yml
- filename: pineprompt-com-sources-api-openapi.yml
  format: yaml
  label: Pineprompt Sources API
  slug: pineprompt-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-sources-api-openapi.yml
- filename: pineprompt-com-tags-api-openapi.yml
  format: yaml
  label: Pineprompt Tags API
  slug: pineprompt-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-tags-api-openapi.yml
consequence_counts:
  read: 37
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pineprompt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 59
overview: 'Pineprompt exposes 59 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pineprompt
provider_slug: pineprompt-com
slug: pineprompt-com-agentic-access
source_filename: pineprompt-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pineprompt-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 37\n    acting: 22\n  by_consequence:\n    read: 37\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/analytics/visibility-time-series\n  method: get\n  operationId: analytics-visibility-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/sentiment-time-series\n  method: get\n  operationId: analytics-sentiment-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/position-time-series\n  method: get\n  operationId: analytics-position-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/share-of-voice-time-series\n  method: get\n  operationId: analytics-share-of-voice-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/source-usage-time-series\n  method: get\n  operationId: analytics-source-usage-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/analytics/source-url-usage-time-series\n  method: get\n  operationId: analytics-source-url-usage-time-series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/brands\n  method: get\n  operationId: analytics-brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/monitors\n  method: get\n  operationId: analytics-monitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/prompts\n  method: get\n  operationId: analytics-prompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/platforms\n  method: get\n  operationId: analytics-platforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/sources\n  method: get\n  operationId: analytics-sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/source-urls\n  method: get\n  operationId: analytics-source-urls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/source-urls/{source_url}/prompts\n  method: get\n  operationId: analytics-source-url-prompts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/source-types\n  method: get\n  operationId: analytics-source-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/source-url-types\n  method: get\n  operationId: analytics-source-url-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brand-mentions\n  method: get\n  operationId: list-brand-mentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - brands:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/brand-mentions/{brandMention}\n  method: get\n  operationId: get-brand-mention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - brands:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands\n  method: get\n  operationId: list-brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - brands:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands\n  method: post\n  operationId: create-brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - brands:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/brands/{brand}\n  method: get\n  operationId: get-brand\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - brands:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands/{brand}\n  method: patch\n  operationId: update-brand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - brands:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/citations\n  method: get\n  operationId: list-citations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - citations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/citations/{citation}\n  method: get\n  operationId: get-citation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - citations:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: get-me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors\n  method: get\n  operationId: list-monitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - monitors:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors\n  method: post\n  operationId: create-monitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitors:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitors/{monitor}\n  method: get\n  operationId: get-monitor\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - monitors:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monitors/{monitor}\n  method: delete\n  operationId: delete-monitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitors:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monitors/{monitor}\n  method: patch\n  operationId: update-monitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - monitors:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/organization\n  method: get\n  operationId: get-organization\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - organization:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organization\n  method: patch\n  operationId: update-organization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - organization:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: list-projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: create-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project}\n  method: get\n  operationId: get-project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project}\n  method: delete\n  operationId: delete-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project}\n  method: patch\n  operationId: update-project\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts\n  method: get\n  operationId: list-prompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - prompts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts\n  method: post\n  operationId: create-prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - prompts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{prompt}\n  method: get\n  operationId: get-prompt\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - prompts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompts/{prompt}\n  method: delete\n  operationId: delete-prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - prompts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{prompt}\n  method: patch\n  operationId: update-prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - prompts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/responses\n  method: get\n  operationId: list-responses\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - responses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/responses/{response}\n  method: get\n  operationId: get-response\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - responses:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/segments\n  method: get\n  operationId: list-segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - segments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/segments\n  method: post\n  operationId: create-segment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - segments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/segments/{segment}\n  method: get\n  operationId: get-segment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - segments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/segments/{segment}\n  method: delete\n  operationId: delete-segment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - segments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/segments/{segment}\n  method: patch\n  operationId: update-segment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - segments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/brands/{brand}/segments/{segment}\n  method: post\n  operationId: attach-brand-to-segment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - brands:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/brands/{brand}/segments/{segment}\n  method: delete\n  operationId: detach-brand-from-segment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - brands:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources\n  method: get\n  operationId: list-sources\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sources:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sources/{source}\n  method: get\n  operationId: get-source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sources:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: get\n  operationId: list-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - tags:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: post\n  operationId: create-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - tags:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/tags/{tag}\n  method: get\n  operationId: get-tag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - tags:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags/{tag}\n  method: delete\n  operationId: delete-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - tags:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tags/{tag}\n  method: patch\n  operationId: update-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - tags:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/prompts/{prompt}/tags/{tag}\n  method: post\n  operationId: attach-tag-to-prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - prompts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/prompts/{prompt}/tags/{tag}\n  method: delete\n  operationId: detach-tag-from-prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - prompts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pineprompt-com/agentic-access/pineprompt-com-agentic-access.yml
summary_line: 59 operations · 22 acting
tags:
- Artificial Intelligence
- Marketing
- Brands
- Visibility
- Analytics
- Platform
---
