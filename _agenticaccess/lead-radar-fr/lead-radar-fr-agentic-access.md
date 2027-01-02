---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: lead-radar-fr-auth-api-openapi.yml
  format: yaml
  label: Lead Radar Auth API
  slug: lead-radar-fr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-auth-api-openapi.yml
- filename: lead-radar-fr-credits-api-openapi.yml
  format: yaml
  label: Lead Radar Credits API
  slug: lead-radar-fr-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-credits-api-openapi.yml
- filename: lead-radar-fr-keys-api-openapi.yml
  format: yaml
  label: Lead Radar Keys API
  slug: lead-radar-fr-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-keys-api-openapi.yml
- filename: lead-radar-fr-leads-api-openapi.yml
  format: yaml
  label: Lead Radar Leads API
  slug: lead-radar-fr-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-leads-api-openapi.yml
- filename: lead-radar-fr-searches-api-openapi.yml
  format: yaml
  label: Lead Radar Searches API
  slug: lead-radar-fr-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-searches-api-openapi.yml
- filename: lead-radar-fr-stripe-api-openapi.yml
  format: yaml
  label: Lead Radar Stripe API
  slug: lead-radar-fr-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-stripe-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Lead Radar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/stripe/checkout
operation_count: 15
overview: 'Lead Radar exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lead Radar
provider_slug: lead-radar-fr
slug: lead-radar-fr-agentic-access
source_filename: lead-radar-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lead-radar-fr-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 7\n    connected: 8\n  by_consequence:\n    write: 5\n    read: 8\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/auth/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/credits/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits/history\n  method: get\n  operationId: getCreditHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/searches\n  method: post\n  operationId: createSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/searches\n  method: get\n  operationId: listSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/searches/{id}\n  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leads\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leads/{id}\n  method: get\n  operationId: getLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leads/{id}\n  method: patch\n  operationId: updateLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leads/enrich\n  method: post\n  operationId: enrichLeads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leads/export\n  method: get\n  operationId: exportLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lead-radar-fr/agentic-access/lead-radar-fr-agentic-access.yml
summary_line: 15 operations · 7 acting · 1 human-in-the-loop
tags:
- B2B
- Lead Generation
- French Market
- Software-as-a-Service
- Prospecting
---
