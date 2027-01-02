---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: praxos-environment-api-openapi.yml
  format: yaml
  label: Praxos Environment API
  slug: praxos-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-environment-api-openapi.yml
- filename: praxos-extract-api-openapi.yml
  format: yaml
  label: Praxos Extract API
  slug: praxos-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-extract-api-openapi.yml
- filename: praxos-ontology-api-openapi.yml
  format: yaml
  label: Praxos Ontology API
  slug: praxos-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-ontology-api-openapi.yml
- filename: praxos-search-api-openapi.yml
  format: yaml
  label: Praxos Search API
  slug: praxos-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-search-api-openapi.yml
- filename: praxos-sources-api-openapi.yml
  format: yaml
  label: Praxos Sources API
  slug: praxos-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-sources-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Praxos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Praxos exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Praxos
provider_slug: praxos
slug: praxos-agentic-access
source_filename: praxos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/praxos-knowledge-graph-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 4\n    connected: 4\n  by_consequence:\n    write: 4\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /environment\n  method: post\n  operationId: createEnvironment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /environment\n  method: get\n  operationId: listEnvironments\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: post\n  operationId: createSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ontology\n  method: post\n  operationId: createOntology\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ontology\n\
  \  method: get\n  operationId: listOntologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: post\n  operationId: extractItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/praxos/agentic-access/praxos-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Team Messaging
- Collaboration
- AI Agents
- AI Memory
- Knowledge Graph
- MCP
- Coding Agents
- Productivity
---
