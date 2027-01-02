---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: temoinpublic-fr-dater-api-openapi.yml
  format: yaml
  label: Témoin public Dater API
  slug: temoinpublic-fr-dater-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-dater-api-openapi.yml
- filename: temoinpublic-fr-lire-api-openapi.yml
  format: yaml
  label: Témoin public Lire API
  slug: temoinpublic-fr-lire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-lire-api-openapi.yml
- filename: temoinpublic-fr-registre-api-openapi.yml
  format: yaml
  label: Témoin public Registre API
  slug: temoinpublic-fr-registre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temoinpublic-fr/openapi/temoinpublic-fr-registre-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Témoin public Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Témoin public exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Témoin public
provider_slug: temoinpublic-fr
slug: temoinpublic-fr-agentic-access
source_filename: temoinpublic-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/temoinpublic-fr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 4\n    connected: 9\n  by_consequence:\n    write: 4\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/depots\n  method: post\n  operationId: dater\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/depots/{sha256}\n  method: get\n  operationId: chercherEmpreinte\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recus/{id}\n  method: get\n  operationId: lireRecu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /depots/{jour}.jsonl\n  method: get\n  operationId: depotsDuJour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/flux\n  method: post\n  operationId: suivreFlux\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flux/{id}\n  method: get\n  operationId: registreDuFlux\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/flux/{id}\n  method: delete\n  operationId: retirerFlux\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/communes\n  method: get\n  operationId: communes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bilan\n  method: get\n\
  \  operationId: bilan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tours.json\n  method: get\n  operationId: tours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /empreintes/{tour}.json\n  method: get\n  operationId: releveDuTour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: sante\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/temoinpublic-fr/agentic-access/temoinpublic-fr-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Public Records
- Timestamping
- Document Verification
- French Service
- Government
---
