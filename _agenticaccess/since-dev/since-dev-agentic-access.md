---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 20
api_specs:
- filename: since-dev-agent-api-openapi.yml
  format: yaml
  label: Since.dev Agent API
  slug: since-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-agent-api-openapi.yml
- filename: since-dev-calendar-api-openapi.yml
  format: yaml
  label: Since.dev Calendar API
  slug: since-dev-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-api-openapi.yml
- filename: since-dev-calendar-ics-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.ics API
  slug: since-dev-calendar-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-ics-api-openapi.yml
- filename: since-dev-calendar-rss-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.rss API
  slug: since-dev-calendar-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-rss-api-openapi.yml
- filename: since-dev-changes-api-openapi.yml
  format: yaml
  label: Since.dev Changes API
  slug: since-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-api-openapi.yml
- filename: since-dev-changes-ics-api-openapi.yml
  format: yaml
  label: Since.dev Changes.ics API
  slug: since-dev-changes-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-ics-api-openapi.yml
- filename: since-dev-check-api-openapi.yml
  format: yaml
  label: Since.dev Check API
  slug: since-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-check-api-openapi.yml
- filename: since-dev-impact-api-openapi.yml
  format: yaml
  label: Since.dev Impact API
  slug: since-dev-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-impact-api-openapi.yml
- filename: since-dev-index-api-openapi.yml
  format: yaml
  label: Since.dev Index API
  slug: since-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-index-api-openapi.yml
- filename: since-dev-packages-api-openapi.yml
  format: yaml
  label: Since.dev Packages API
  slug: since-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-packages-api-openapi.yml
- filename: since-dev-repos-api-openapi.yml
  format: yaml
  label: Since.dev Repos API
  slug: since-dev-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-repos-api-openapi.yml
- filename: since-dev-scan-api-openapi.yml
  format: yaml
  label: Since.dev Scan API
  slug: since-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-scan-api-openapi.yml
- filename: since-dev-since-api-openapi.yml
  format: yaml
  label: Since.dev Since API
  slug: since-dev-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-since-api-openapi.yml
- filename: since-dev-stack-api-openapi.yml
  format: yaml
  label: Since.dev Stack API
  slug: since-dev-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stack-api-openapi.yml
- filename: since-dev-stats-api-openapi.yml
  format: yaml
  label: Since.dev Stats API
  slug: since-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stats-api-openapi.yml
- filename: since-dev-watches-api-openapi.yml
  format: yaml
  label: Since.dev Watches API
  slug: since-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-watches-api-openapi.yml
- filename: since-dev-webhooks-api-openapi.yml
  format: yaml
  label: Since.dev Webhooks API
  slug: since-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-webhooks-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Since.dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/watches/{id}
operation_count: 27
overview: 'Since.dev exposes 27 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Since.dev
provider_slug: since-dev
slug: since-dev-agentic-access
source_filename: since-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/since-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 20\n    acting: 7\n  by_consequence:\n    read: 20\n    write: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes.ics\n  method: get\n  operationId: changes.ics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method:\
  \ post\n  operationId: check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: webhooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: webhooks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: webhooks.delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches\n  method: get\n  operationId: watches.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches/{id}\n  method: delete\n  operationId: watches.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/repos\n  method: get\n  operationId: repos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/stack\n  method: get\n  operationId: stack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/impact\n  method: get\n  operationId: impact.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/impact/{ecosystem}/{name}\n  method: get\n  operationId: impact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar\n  method: get\n  operationId: calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar/releases\n  method: get\n  operationId: calendar.releases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar.ics\n  method: get\n  operationId: calendar.ics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar.rss\n  method: get\n  operationId: calendar.rss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages\n  method: get\n  operationId: packages\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{ecosystem}/{name}\n  method: get\n  operationId: packages.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/since\n  method: get\n  operationId: since\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/since/{model}\n  method: get\n  operationId: since.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scan/{owner}/{repo}\n  method: get\n  operationId: scan.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/scan/{owner}/{repo}/badge.svg\n  method: get\n  operationId: scan.badge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/register\n  method: post\n  operationId: agent.register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/token\n  method: post\n  operationId: agent.token\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/since-dev/agentic-access/since-dev-agentic-access.yml
summary_line: 27 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Dependency Management
- Software Maintenance
- Breaking Changes
- Developer Tools
- MCP
- AI Agents
- Package Registries
---
