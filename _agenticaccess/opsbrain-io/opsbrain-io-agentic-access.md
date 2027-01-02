---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 15
api_specs:
- filename: opsbrain-io-account-api-openapi.yml
  format: yaml
  label: OpsBrain Account API
  slug: opsbrain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-account-api-openapi.yml
- filename: opsbrain-io-flags-api-openapi.yml
  format: yaml
  label: OpsBrain Flags API
  slug: opsbrain-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-flags-api-openapi.yml
- filename: opsbrain-io-insights-api-openapi.yml
  format: yaml
  label: OpsBrain Insights API
  slug: opsbrain-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-insights-api-openapi.yml
- filename: opsbrain-io-members-api-openapi.yml
  format: yaml
  label: OpsBrain Members API
  slug: opsbrain-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-members-api-openapi.yml
- filename: opsbrain-io-runs-api-openapi.yml
  format: yaml
  label: OpsBrain Runs API
  slug: opsbrain-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-runs-api-openapi.yml
- filename: opsbrain-io-suggestions-api-openapi.yml
  format: yaml
  label: OpsBrain Suggestions API
  slug: opsbrain-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-suggestions-api-openapi.yml
- filename: opsbrain-io-teams-api-openapi.yml
  format: yaml
  label: OpsBrain Teams API
  slug: opsbrain-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-teams-api-openapi.yml
- filename: opsbrain-io-workflows-api-openapi.yml
  format: yaml
  label: OpsBrain Workflows API
  slug: opsbrain-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-workflows-api-openapi.yml
consequence_counts:
  read: 15
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpsBrain Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'OpsBrain exposes 19 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpsBrain
provider_slug: opsbrain-io
slug: opsbrain-io-agentic-access
source_filename: opsbrain-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/opsbrain-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 15\n    acting: 4\n  by_consequence:\n    read: 15\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: post\n  operationId: createDraftWorkflow\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}\n  method: get\n  operationId: getWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/versions\n  method: get\n  operationId: listWorkflowVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/insights\n  method: get\n  operationId: getWorkflowInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs\n  method: get\n  operationId:\
  \ listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs\n  method: post\n  operationId: queueRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runs/{id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags\n  method: get\n  operationId: listFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags/{id}\n  method: get\n  operationId: getFlag\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags/{id}/resolve\n  method: post\n  operationId: resolveFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flags/{id}/reopen\n  method: post\n  operationId: reopenFlag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: listTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /teams/{id}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/queue\n  method: get\n  operationId: listTeamQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/insights\n  method: get\n  operationId: getTeamInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggestions\n  method: get\n  operationId: listSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opsbrain-io/agentic-access/opsbrain-io-agentic-access.yml
summary_line: 19 operations · 4 acting
tags:
- Company
- SOP
- Workflows
- Frontline Work
- MCP
- Webhook
- Logistics
- Manufacturing
---
