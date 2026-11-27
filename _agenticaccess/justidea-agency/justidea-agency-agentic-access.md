---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 18
api_specs:
- filename: justidea-agency-agents-api-openapi.yml
  format: yaml
  label: JustIdea Agents API
  slug: justidea-agency-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-agents-api-openapi.yml
- filename: justidea-agency-contact-api-openapi.yml
  format: yaml
  label: JustIdea Contact API
  slug: justidea-agency-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-contact-api-openapi.yml
- filename: justidea-agency-content-api-openapi.yml
  format: yaml
  label: JustIdea Content API
  slug: justidea-agency-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-content-api-openapi.yml
- filename: justidea-agency-meta-api-openapi.yml
  format: yaml
  label: JustIdea Meta API
  slug: justidea-agency-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-meta-api-openapi.yml
- filename: justidea-agency-offer-api-openapi.yml
  format: yaml
  label: JustIdea Offer API
  slug: justidea-agency-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-offer-api-openapi.yml
consequence_counts:
  read: 18
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JustIdea Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'JustIdea exposes 20 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JustIdea
provider_slug: justidea-agency
slug: justidea-agency-agentic-access
source_filename: justidea-agency-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/justidea-agency-openapi.json, openapi/justidea-agency-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 18\n    acting: 2\n  by_consequence:\n    read: 18\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n    scope:\n    - site:read\n- path: /api/v1/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/page\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n\
  - path: /api/v1/contact\n  method: get\n  operationId: getContactOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/identity\n  method: get\n  operationId: getAgentIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/identity\n  method: get\n  operationId: getAgentIdentityWellKnown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  operationId: batchRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - site:read\n- path: /api/v1\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/page\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/contact\n  method: get\n  operationId: getContactOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - site:read\n- path: /api/v1/identity\n  method: get\n  operationId: getAgentIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/identity\n  method: get\n  operationId: getAgentIdentityWellKnown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - site:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batch\n  method: post\n  operationId: batchRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - site:read\n"
source_yaml_url: https://artifacts.apis.io/justidea-agency/agentic-access/justidea-agency-agentic-access.yml
summary_line: 20 operations · 2 acting
tags:
- E-Commerce
- Agency
- Poland
- PrestaShop
- WooCommerce
---
