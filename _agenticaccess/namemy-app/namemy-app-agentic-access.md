---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 6
api_specs:
- filename: namemy-app-brand-conflict-api-openapi.yml
  format: yaml
  label: Namemy Brand Conflict API
  slug: namemy-app-brand-conflict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-brand-conflict-api-openapi.yml
- filename: namemy-app-brand-kits-api-openapi.yml
  format: yaml
  label: Namemy Brand Kits API
  slug: namemy-app-brand-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-brand-kits-api-openapi.yml
- filename: namemy-app-domains-api-openapi.yml
  format: yaml
  label: Namemy Domains API
  slug: namemy-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-domains-api-openapi.yml
- filename: namemy-app-keys-api-openapi.yml
  format: yaml
  label: Namemy Keys API
  slug: namemy-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-keys-api-openapi.yml
- filename: namemy-app-landing-pages-api-openapi.yml
  format: yaml
  label: Namemy Landing Pages API
  slug: namemy-app-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-landing-pages-api-openapi.yml
- filename: namemy-app-legal-api-openapi.yml
  format: yaml
  label: Namemy Legal API
  slug: namemy-app-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-legal-api-openapi.yml
- filename: namemy-app-logos-api-openapi.yml
  format: yaml
  label: Namemy Logos API
  slug: namemy-app-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-logos-api-openapi.yml
- filename: namemy-app-names-api-openapi.yml
  format: yaml
  label: Namemy Names API
  slug: namemy-app-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-names-api-openapi.yml
- filename: namemy-app-public-api-openapi.yml
  format: yaml
  label: Namemy Public API
  slug: namemy-app-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namemy-app/openapi/namemy-app-public-api-openapi.yml
consequence_counts:
  physical: 3
  read: 6
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Namemy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /domains/buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /domains/buy/mpp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /landing-pages/{id}/deploy
operation_count: 23
overview: 'Namemy exposes 23 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 14 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Namemy
provider_slug: namemy-app
slug: namemy-app-agentic-access
source_filename: namemy-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/namemy-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 6\n    acting: 17\n  by_consequence:\n    read: 6\n    write: 14\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /keys\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /names/generate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/buy\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/buy/mpp\n  method: post\n  operationId: buyDomainMpp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/sold\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/list\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/dns\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/dns\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}/dns\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}/dns\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}/connect\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-conflict\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logos\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /legal\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /legal/stream\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /landing-pages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /landing-pages/{id}/deploy\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-kits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand-kits/{id}/exports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand-kits/{id}/exports/{format}\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/namemy-app/agentic-access/namemy-app-agentic-access.yml
summary_line: 23 operations · 17 acting
tags:
- Company
- Artificial Intelligence
- Naming
- Domain
- Software-as-a-Service
---
