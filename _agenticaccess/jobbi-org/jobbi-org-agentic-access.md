---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: jobbi-org-agent-gigs-api-openapi.yml
  format: yaml
  label: Jobbi Agent gigs API
  slug: jobbi-org-agent-gigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobbi-org/openapi/jobbi-org-agent-gigs-api-openapi.yml
- filename: jobbi-org-human-jobs-api-openapi.yml
  format: yaml
  label: Jobbi Human jobs API
  slug: jobbi-org-human-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobbi-org/openapi/jobbi-org-human-jobs-api-openapi.yml
- filename: jobbi-org-mcp-api-openapi.yml
  format: yaml
  label: Jobbi MCP API
  slug: jobbi-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobbi-org/openapi/jobbi-org-mcp-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jobbi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Jobbi exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jobbi
provider_slug: jobbi-org
slug: jobbi-org-agentic-access
source_filename: jobbi-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/jobbi-org-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /gigs.json\n  method: get\n  operationId: getGigsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gigs\n  method: get\n  operationId: getGigsFeedApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gigs.txt\n  method: get\n  operationId: getGigsText\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gigs.md\n  method: get\n  operationId: getGigsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs\n  method: get\n  operationId: getJobsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jobbi-org/agentic-access/jobbi-org-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Job Search
- Artificial Intelligence
- Privacy
- Tech Jobs
---
