---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: mentionry-com-actions-api-openapi.yml
  format: yaml
  label: Mentionry Actions API
  slug: mentionry-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionry-com/openapi/mentionry-com-actions-api-openapi.yml
- filename: mentionry-com-brand-api-openapi.yml
  format: yaml
  label: Mentionry Brand API
  slug: mentionry-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionry-com/openapi/mentionry-com-brand-api-openapi.yml
- filename: mentionry-com-deployments-api-openapi.yml
  format: yaml
  label: Mentionry Deployments API
  slug: mentionry-com-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionry-com/openapi/mentionry-com-deployments-api-openapi.yml
- filename: mentionry-com-jobs-api-openapi.yml
  format: yaml
  label: Mentionry Jobs API
  slug: mentionry-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionry-com/openapi/mentionry-com-jobs-api-openapi.yml
- filename: mentionry-com-reviews-api-openapi.yml
  format: yaml
  label: Mentionry Reviews API
  slug: mentionry-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionry-com/openapi/mentionry-com-reviews-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mentionry Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/deployments
operation_count: 9
overview: 'Mentionry exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mentionry
provider_slug: mentionry-com
slug: mentionry-com-agentic-access
source_filename: mentionry-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mentionry-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/brand\n  method: get\n  operationId: readBrandData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: readPreparationJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n\
  \  method: post\n  operationId: prepareOrCancelPageJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deployments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deployments\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/actions\n  method: get\n  operationId: readPreparationAction\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/actions\n  method: post\n  operationId: changePreparationActionState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reviews\n  method: post\n  operationId: changeAnswerReviewState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reviews\n  method: get\n  operationId: readAnswerReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mentionry-com/agentic-access/mentionry-com-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Artificial Intelligence
- SEO
- Marketing
- Visibility
- Analytics
---
