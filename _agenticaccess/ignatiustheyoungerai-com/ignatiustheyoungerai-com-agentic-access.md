---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: ignatiustheyoungerai-com-catalogue-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Catalogue API
  slug: ignatiustheyoungerai-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-catalogue-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-lessons-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Lessons API
  slug: ignatiustheyoungerai-com-fde-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-lessons-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-playbooks-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Playbooks API
  slug: ignatiustheyoungerai-com-fde-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-playbooks-api-openapi.yml
- filename: ignatiustheyoungerai-com-fde-preship-checklist-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Fde Preship Checklist API
  slug: ignatiustheyoungerai-com-fde-preship-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-fde-preship-checklist-api-openapi.yml
- filename: ignatiustheyoungerai-com-pricing-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Pricing API
  slug: ignatiustheyoungerai-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-pricing-api-openapi.yml
- filename: ignatiustheyoungerai-com-stats-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Stats API
  slug: ignatiustheyoungerai-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-stats-api-openapi.yml
- filename: ignatiustheyoungerai-com-warn-feed-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI Warn Feed API
  slug: ignatiustheyoungerai-com-warn-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-warn-feed-api-openapi.yml
- filename: ignatiustheyoungerai-com-well-known-api-openapi.yml
  format: yaml
  label: Ignatius The Younger AI .well Known API
  slug: ignatiustheyoungerai-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ignatiustheyoungerai-com/openapi/ignatiustheyoungerai-com-well-known-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ignatius The Younger AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Ignatius The Younger AI exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ignatius The Younger AI
provider_slug: ignatiustheyoungerai-com
slug: ignatiustheyoungerai-com-agentic-access
source_filename: ignatiustheyoungerai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ignatiustheyoungerai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fde-lessons\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fde-playbooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fde-preship-checklist\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalogue\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fde-lessons/preview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing/index\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/pricing/aggregates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agents.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warn-feed\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ignatiustheyoungerai-com/agentic-access/ignatiustheyoungerai-com-agentic-access.yml
summary_line: 13 operations
tags:
- Verification
- AI Risk
- AI Accountability
- Pricing Intelligence
- Agent API
---
