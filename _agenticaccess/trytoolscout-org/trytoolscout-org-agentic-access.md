---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: trytoolscout-org-distribution-api-openapi.yml
  format: yaml
  label: ToolScout Distribution API
  slug: trytoolscout-org-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-distribution-api-openapi.yml
- filename: trytoolscout-org-embed-api-openapi.yml
  format: yaml
  label: ToolScout Embed API
  slug: trytoolscout-org-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-embed-api-openapi.yml
- filename: trytoolscout-org-recommend-api-openapi.yml
  format: yaml
  label: ToolScout Recommend API
  slug: trytoolscout-org-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-recommend-api-openapi.yml
- filename: trytoolscout-org-well-known-api-openapi.yml
  format: yaml
  label: ToolScout .well Known API
  slug: trytoolscout-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytoolscout-org/openapi/trytoolscout-org-well-known-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ToolScout Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'ToolScout exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ToolScout
provider_slug: trytoolscout-org
slug: trytoolscout-org-agentic-access
source_filename: trytoolscout-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trytoolscout-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/recommend\n  method: get\n  operationId: recommendTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/distribution/feed.json\n  method: get\n  operationId: getDistributionFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/toolscout-distribution.json\n\
  \  method: get\n  operationId: getDistributionManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distribution/feed.xml\n  method: get\n  operationId: getDistributionRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/toolscout.js\n  method: get\n  operationId: getToolScoutEmbed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/badge.svg\n  method: get\n  operationId: getToolScoutBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/distribution/embed-event\n  method: post\n  operationId: recordToolScoutEmbedEvent\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/distribution/embed-event\n  method: options\n  operationId: preflightToolScoutEmbedEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/toolscout-finder.js\n  method: get\n  operationId: getToolScoutFinderEmbed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/toolscout-compare.js\n  method: get\n  operationId: getToolScoutCompareEmbed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/toolscout-pick.js\n\
  \  method: get\n  operationId: getToolScoutPickEmbed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trytoolscout-org/agentic-access/trytoolscout-org-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Software
- Recommendations
- Comparison
- Software-as-a-Service
- Open Source
---
