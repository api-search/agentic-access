---
acting_count: 18
action_class_counts:
  acting: 18
api_specs:
- filename: partlydaec-businesses-api-openapi.yml
  format: yaml
  label: Partlydaec Businesses API
  slug: partlydaec-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-businesses-api-openapi.yml
- filename: partlydaec-integrations-api-openapi.yml
  format: yaml
  label: Partlydaec Integrations API
  slug: partlydaec-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-integrations-api-openapi.yml
- filename: partlydaec-jobs-api-openapi.yml
  format: yaml
  label: Partlydaec Jobs API
  slug: partlydaec-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-jobs-api-openapi.yml
- filename: partlydaec-procurements-api-openapi.yml
  format: yaml
  label: Partlydaec Procurements API
  slug: partlydaec-procurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-procurements-api-openapi.yml
- filename: partlydaec-sellables-api-openapi.yml
  format: yaml
  label: Partlydaec Sellables API
  slug: partlydaec-sellables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-sellables-api-openapi.yml
- filename: partlydaec-tier-1-api-openapi.yml
  format: yaml
  label: Partlydaec Tier 1 API
  slug: partlydaec-tier-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-tier-1-api-openapi.yml
- filename: partlydaec-uploads-api-openapi.yml
  format: yaml
  label: Partlydaec Uploads API
  slug: partlydaec-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-uploads-api-openapi.yml
- filename: partlydaec-work-providers-api-openapi.yml
  format: yaml
  label: Partlydaec Work Providers API
  slug: partlydaec-work-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/partlydaec/openapi/partlydaec-work-providers-api-openapi.yml
consequence_counts:
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Partlydaec Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Partlydaec exposes 18 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Partlydaec
provider_slug: partlydaec
slug: partlydaec-agentic-access
source_filename: partlydaec-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/partlydaec-openapi-2026-09.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 18\n  by_consequence:\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/2026-09/businesses.list\n  method: post\n  operationId: businesses.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/integrations.insert\n  method: post\n  operationId: integrations.insert\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.jobs.baskets.latest.get\n  method: post\n  operationId: repairer.jobs.baskets.latest.get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.jobs.close\n  method: post\n  operationId: repairer.jobs.close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/2026-09/repairer.jobs.get\n  method: post\n  operationId: repairer.jobs.get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.jobs.insert\n  method: post\n  operationId: repairer.jobs.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.jobs.parts.insert\n  method: post\n  operationId: repairer.jobs.parts.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.jobs.parts.list\n  method: post\n  operationId: repairer.jobs.parts.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.procurements.events.list\n  method: post\n  operationId: repairer.procurements.events.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.procurements.get\n  method: post\n  operationId: repairer.procurements.get\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.procurements.search\n  method: post\n  operationId: repairer.procurements.search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/repairer.work-providers.list\n  method: post\n  operationId: repairer.work-providers.list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/supplier.procurements.confirm\n  method: post\n  operationId: supplier.procurements.confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/supplier.procurements.get\n  method: post\n  operationId: supplier.procurements.get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/supplier.procurements.offer\n  method: post\n  operationId: supplier.procurements.offer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/supplier.sellables.search\n  method: post\n  operationId: supplier.sellables.search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/tier1.prepare\n  method: post\n  operationId: tier1.prepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/2026-09/uploads.prepare\n  method:\
  \ post\n  operationId: uploads.prepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/partlydaec/agentic-access/partlydaec-agentic-access.yml
summary_line: 18 operations · 18 acting
tags:
- Artificial Intelligence
- Automotive
- Repair
- Data Infrastructure
- Frontier AI
---
