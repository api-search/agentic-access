---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: genvax-technologies-secure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Secure API
  slug: genvax-technologies-secure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-secure-api-openapi.yml
- filename: genvax-technologies-sequences-api-openapi.yml
  format: yaml
  label: Genvax Technologies Sequences API
  slug: genvax-technologies-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-sequences-api-openapi.yml
- filename: genvax-technologies-status-api-openapi.yml
  format: yaml
  label: Genvax Technologies Status API
  slug: genvax-technologies-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-status-api-openapi.yml
- filename: genvax-technologies-unsecure-api-openapi.yml
  format: yaml
  label: Genvax Technologies Unsecure API
  slug: genvax-technologies-unsecure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genvax-technologies/openapi/genvax-technologies-unsecure-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Genvax Technologies Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Genvax Technologies exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Genvax Technologies
provider_slug: genvax-technologies
slug: genvax-technologies-agentic-access
source_filename: genvax-technologies-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/genvax-technologies-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 4\n    connected: 4\n  by_consequence:\n    write: 4\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/secure\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/unsecure\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sequence/query_sequences\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sequence/list_sequences\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sequence/delete_sequence\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sequences/upload_sequence\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sequences/upload_bulk_sequences\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/genvax-technologies/agentic-access/genvax-technologies-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- mRNA Vaccines
- Animal Health
- Livestock
- Biotechnology
---
