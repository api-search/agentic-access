---
acting_count: 0
action_class_counts:
  connected: 19
api_specs:
- filename: mediaframe-me-actors-api-openapi.yml
  format: yaml
  label: MediaFrame Actors API
  slug: mediaframe-me-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-actors-api-openapi.yml
- filename: mediaframe-me-coverage-api-openapi.yml
  format: yaml
  label: MediaFrame Coverage API
  slug: mediaframe-me-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-coverage-api-openapi.yml
- filename: mediaframe-me-datasets-api-openapi.yml
  format: yaml
  label: MediaFrame Datasets API
  slug: mediaframe-me-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-datasets-api-openapi.yml
- filename: mediaframe-me-editorial-api-openapi.yml
  format: yaml
  label: MediaFrame Editorial API
  slug: mediaframe-me-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-editorial-api-openapi.yml
- filename: mediaframe-me-flow-api-openapi.yml
  format: yaml
  label: MediaFrame Flow API
  slug: mediaframe-me-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-flow-api-openapi.yml
- filename: mediaframe-me-framers-api-openapi.yml
  format: yaml
  label: MediaFrame Framers API
  slug: mediaframe-me-framers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-framers-api-openapi.yml
- filename: mediaframe-me-framing-api-openapi.yml
  format: yaml
  label: MediaFrame Framing API
  slug: mediaframe-me-framing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-framing-api-openapi.yml
- filename: mediaframe-me-outlet-framing-api-openapi.yml
  format: yaml
  label: MediaFrame Outlet Framing API
  slug: mediaframe-me-outlet-framing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-outlet-framing-api-openapi.yml
- filename: mediaframe-me-people-api-openapi.yml
  format: yaml
  label: MediaFrame People API
  slug: mediaframe-me-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-people-api-openapi.yml
- filename: mediaframe-me-pieces-api-openapi.yml
  format: yaml
  label: MediaFrame Pieces API
  slug: mediaframe-me-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-pieces-api-openapi.yml
- filename: mediaframe-me-propagation-api-openapi.yml
  format: yaml
  label: MediaFrame Propagation API
  slug: mediaframe-me-propagation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-propagation-api-openapi.yml
- filename: mediaframe-me-pulse-api-openapi.yml
  format: yaml
  label: MediaFrame Pulse API
  slug: mediaframe-me-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-pulse-api-openapi.yml
- filename: mediaframe-me-rhetoric-api-openapi.yml
  format: yaml
  label: MediaFrame Rhetoric API
  slug: mediaframe-me-rhetoric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-rhetoric-api-openapi.yml
- filename: mediaframe-me-series-api-openapi.yml
  format: yaml
  label: MediaFrame Series API
  slug: mediaframe-me-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-series-api-openapi.yml
- filename: mediaframe-me-signals-api-openapi.yml
  format: yaml
  label: MediaFrame Signals API
  slug: mediaframe-me-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-signals-api-openapi.yml
- filename: mediaframe-me-snapshot-api-openapi.yml
  format: yaml
  label: MediaFrame Snapshot API
  slug: mediaframe-me-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-snapshot-api-openapi.yml
- filename: mediaframe-me-trajectories-api-openapi.yml
  format: yaml
  label: MediaFrame Trajectories API
  slug: mediaframe-me-trajectories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediaframe-me/openapi/mediaframe-me-trajectories-api-openapi.yml
consequence_counts:
  read: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MediaFrame Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'MediaFrame exposes 19 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MediaFrame
provider_slug: mediaframe-me
slug: mediaframe-me-agentic-access
source_filename: mediaframe-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mediaframe-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 19\n  by_consequence:\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshot\n  method: get\n  operationId: getSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/framing_share\n  method: get\n  operationId: seriesFramingShare\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/framing_drift\n  method: get\n  operationId: seriesFramingDrift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/theme_series\n  method: get\n  operationId: seriesThemeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trajectories\n  method: get\n  operationId: getTrajectories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/people\n  method: get\n  operationId: getPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actors\n  method: get\n  operationId: getActors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/framing\n  method: get\n  operationId: getFraming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pieces\n  method: get\n  operationId: getPieces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flow\n  method: get\n  operationId: getFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/propagation\n  method: get\n  operationId: getPropagation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/framers\n  method: get\n  operationId: getFramers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rhetoric\n  method: get\n  operationId: getRhetoric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/editorial\n  method: get\n  operationId: getEditorial\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pulse\n  method: get\n  operationId: getPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outlet_framing\n  method: get\n  operationId: getOutletFraming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mediaframe-me/agentic-access/mediaframe-me-agentic-access.yml
summary_line: 19 operations
tags:
- Media Intelligence
- Narrative Analysis
- Influence Mapping
- Early Signal Detection
- Public Discourse
- Risk Analysis
---
