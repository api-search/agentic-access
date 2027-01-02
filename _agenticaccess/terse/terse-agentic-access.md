---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 22
api_specs:
- filename: terse-access-api-openapi.yml
  format: yaml
  label: Terse Access API
  slug: terse-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-access-api-openapi.yml
- filename: terse-actors-api-openapi.yml
  format: yaml
  label: Terse Actors API
  slug: terse-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-actors-api-openapi.yml
- filename: terse-deployments-api-openapi.yml
  format: yaml
  label: Terse Deployments API
  slug: terse-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-deployments-api-openapi.yml
- filename: terse-discovery-api-openapi.yml
  format: yaml
  label: Terse Discovery API
  slug: terse-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-discovery-api-openapi.yml
- filename: terse-observability-api-openapi.yml
  format: yaml
  label: Terse Observability API
  slug: terse-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-observability-api-openapi.yml
- filename: terse-sessions-api-openapi.yml
  format: yaml
  label: Terse Sessions API
  slug: terse-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-sessions-api-openapi.yml
- filename: terse-websockets-api-openapi.yml
  format: yaml
  label: Terse WebSockets API
  slug: terse-websockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-websockets-api-openapi.yml
consequence_counts:
  physical: 4
  read: 22
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Terse Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/revoke-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/projects/{project_id}/deployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{project_id}/deployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/projects/{project_id}/secrets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/projects/{project_id}/secrets
operation_count: 32
overview: 'Terse exposes 32 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 5 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Terse
provider_slug: terse
slug: terse-agentic-access
source_filename: terse-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/terse-durable-actors-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 22\n    acting: 10\n  by_consequence:\n    read: 22\n    write: 5\n    physical: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /openapi.yaml\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/organizations/{organization_id}/access\n  method: put\n  operationId: setOrganizationAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/deployment\n  method: put\n  operationId: registerDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/deployment\n  method: get\n  operationId: getDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/deployment\n  method: delete\n  operationId: deleteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/deployment/contract\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/secrets\n  method: put\n  operationId: putSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/secrets\n  method: delete\n  operationId: deleteSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/sessions\n  method: post\n  operationId: issueActorSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/revoke-sessions\n\
  \  method: post\n  operationId: revokeActorSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/find-actor\n  method: post\n  operationId: findActor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/invoke\n  method: post\n  operationId: invokeActor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/socket-effects\n  method: post\n  operationId: publishActorSocketEffects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/actors/{actor_name}/{actor_id}/find-websocket\n  method: post\n  operationId: findWebSocket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/actors\n  method: get\n  operationId: getActorInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/actor-types\n\
  \  method: get\n  operationId: listObservedActorTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/instances\n  method: get\n  operationId: listObservedInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/residency\n  method: get\n  operationId: listActorResidency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/events\n  method: get\n  operationId: streamProjectEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/events/history\n\
  \  method: get\n  operationId: listEventHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/data/query\n  method: get\n  operationId: queryActorData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/data/export\n  method: post\n  operationId: exportActorData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/observe/requests\n  method: get\n  operationId: listRequestHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/metrics\n  method: get\n  operationId: getObserverMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/queue-waits\n  method: get\n  operationId: listQueueWaits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/resources\n  method: get\n  operationId: getActorResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/websockets\n  method: get\n  operationId: listWebSocketSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/logs\n  method: get\n  operationId: listActorLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/logs/histogram\n  method: get\n  operationId: getActorLogHistogram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/observe/requests/histogram\n  method: get\n  operationId: getRequestHistogram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/socket\n  method: get\n  operationId: openWebSocket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/terse/agentic-access/terse-agentic-access.yml
summary_line: 32 operations · 10 acting · 1 human-in-the-loop
tags:
- Company
- Durable Actors
- Serverless
- Stateful Computing
- AI Agents
- WebSocket
- Multiplayer
- Developer Tools
- MCP
- Open Source
---
