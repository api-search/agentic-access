---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 42
api_specs:
- filename: traceforce-agent-accounts-api-openapi.yml
  format: yaml
  label: Traceforce Agent Accounts API
  slug: traceforce-agent-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-accounts-api-openapi.yml
- filename: traceforce-agent-incidents-api-openapi.yml
  format: yaml
  label: Traceforce Agent Incidents API
  slug: traceforce-agent-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-incidents-api-openapi.yml
- filename: traceforce-agent-instances-api-openapi.yml
  format: yaml
  label: Traceforce Agent Instances API
  slug: traceforce-agent-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-instances-api-openapi.yml
- filename: traceforce-agent-issues-api-openapi.yml
  format: yaml
  label: Traceforce Agent Issues API
  slug: traceforce-agent-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-issues-api-openapi.yml
- filename: traceforce-agents-api-openapi.yml
  format: yaml
  label: Traceforce Agents API
  slug: traceforce-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agents-api-openapi.yml
- filename: traceforce-auth-api-openapi.yml
  format: yaml
  label: Traceforce Auth API
  slug: traceforce-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-auth-api-openapi.yml
- filename: traceforce-devices-api-openapi.yml
  format: yaml
  label: Traceforce Devices API
  slug: traceforce-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-devices-api-openapi.yml
- filename: traceforce-directory-users-api-openapi.yml
  format: yaml
  label: Traceforce Directory Users API
  slug: traceforce-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-directory-users-api-openapi.yml
- filename: traceforce-llm-model-instances-api-openapi.yml
  format: yaml
  label: Traceforce LLM Model Instances API
  slug: traceforce-llm-model-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-model-instances-api-openapi.yml
- filename: traceforce-llm-models-api-openapi.yml
  format: yaml
  label: Traceforce LLM Models API
  slug: traceforce-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-models-api-openapi.yml
- filename: traceforce-mcp-incidents-api-openapi.yml
  format: yaml
  label: Traceforce MCP Incidents API
  slug: traceforce-mcp-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-incidents-api-openapi.yml
- filename: traceforce-mcp-instances-api-openapi.yml
  format: yaml
  label: Traceforce MCP Instances API
  slug: traceforce-mcp-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-instances-api-openapi.yml
- filename: traceforce-mcp-issues-api-openapi.yml
  format: yaml
  label: Traceforce MCP Issues API
  slug: traceforce-mcp-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-issues-api-openapi.yml
- filename: traceforce-mcps-api-openapi.yml
  format: yaml
  label: Traceforce MCPs API
  slug: traceforce-mcps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcps-api-openapi.yml
- filename: traceforce-prompt-injection-findings-api-openapi.yml
  format: yaml
  label: Traceforce Prompt Injection Findings API
  slug: traceforce-prompt-injection-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-prompt-injection-findings-api-openapi.yml
- filename: traceforce-risky-action-findings-api-openapi.yml
  format: yaml
  label: Traceforce Risky Action Findings API
  slug: traceforce-risky-action-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-risky-action-findings-api-openapi.yml
- filename: traceforce-sensitive-data-findings-api-openapi.yml
  format: yaml
  label: Traceforce Sensitive Data Findings API
  slug: traceforce-sensitive-data-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-sensitive-data-findings-api-openapi.yml
- filename: traceforce-user-groups-api-openapi.yml
  format: yaml
  label: Traceforce User Groups API
  slug: traceforce-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-user-groups-api-openapi.yml
consequence_counts:
  read: 42
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Traceforce Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 43
overview: 'Traceforce exposes 43 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Traceforce
provider_slug: traceforce
slug: traceforce-agentic-access
source_filename: traceforce-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/traceforce-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 42\n    acting: 1\n  by_consequence:\n    read: 42\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent-accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-accounts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-incidents\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-incidents/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-instances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-instances/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-issues\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-issues/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{id}/devices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connector-containment-findings\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connector-containment-findings/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connector-containment-findings/{id}/snippet/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connector-containment-findings/{id}/source/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/devices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/devices/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory-users\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-model-instances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-model-instances/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-models\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/llm-models/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-models/{id}/devices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-incidents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-incidents/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-instances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-instances/{id}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-issues\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-issues/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcps\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcps/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcps/{id}/devices\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompt-injection-findings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompt-injection-findings/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompt-injection-findings/{id}/snippet/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prompt-injection-findings/{id}/source/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sensitive-data-findings\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sensitive-data-findings/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sensitive-data-findings/{id}/snippet/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sensitive-data-findings/{id}/source/download\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user-groups\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/user-groups/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/traceforce/agentic-access/traceforce-agentic-access.yml
summary_line: 43 operations · 1 acting
tags:
- Company
- Cybersecurity
- AI Security
- AI Agents
- MCP
- Endpoint Security
- Device Management
- Observability
---
