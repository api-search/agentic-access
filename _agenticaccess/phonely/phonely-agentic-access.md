---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: phonely-webhooks-asyncapi.yml
  format: yaml
  label: Phonely Webhooks API
  slug: phonely-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/phonely/asyncapi/phonely-webhooks-asyncapi.yml
- filename: phonely-agent-block-list-api-openapi.yml
  format: yaml
  label: Phonely Agent Block List API
  slug: phonely-agent-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-block-list-api-openapi.yml
- filename: phonely-agent-documents-api-openapi.yml
  format: yaml
  label: Phonely Agent Documents API
  slug: phonely-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-documents-api-openapi.yml
- filename: phonely-agent-generations-api-openapi.yml
  format: yaml
  label: Phonely Agent Generations API
  slug: phonely-agent-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-generations-api-openapi.yml
- filename: phonely-agent-websites-api-openapi.yml
  format: yaml
  label: Phonely Agent Websites API
  slug: phonely-agent-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agent-websites-api-openapi.yml
- filename: phonely-calls-api-openapi.yml
  format: yaml
  label: Phonely Calls API
  slug: phonely-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-calls-api-openapi.yml
- filename: phonely-duplicate-agent-api-openapi.yml
  format: yaml
  label: Phonely Duplicate Agent API
  slug: phonely-duplicate-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-duplicate-agent-api-openapi.yml
- filename: phonely-get-agent-api-openapi.yml
  format: yaml
  label: Phonely Get Agent API
  slug: phonely-get-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agent-api-openapi.yml
- filename: phonely-get-agents-api-openapi.yml
  format: yaml
  label: Phonely Get Agents API
  slug: phonely-get-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-agents-api-openapi.yml
- filename: phonely-get-call-api-openapi.yml
  format: yaml
  label: Phonely Get Call API
  slug: phonely-get-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-call-api-openapi.yml
- filename: phonely-get-orgs-api-openapi.yml
  format: yaml
  label: Phonely Get Orgs API
  slug: phonely-get-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-get-orgs-api-openapi.yml
- filename: phonely-import-number-api-openapi.yml
  format: yaml
  label: Phonely Import Number API
  slug: phonely-import-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-import-number-api-openapi.yml
- filename: phonely-list-voices-api-openapi.yml
  format: yaml
  label: Phonely List Voices API
  slug: phonely-list-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-list-voices-api-openapi.yml
- filename: phonely-report-call-error-api-openapi.yml
  format: yaml
  label: Phonely Report Call Error API
  slug: phonely-report-call-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-report-call-error-api-openapi.yml
- filename: phonely-update-agent-api-openapi.yml
  format: yaml
  label: Phonely Update Agent API
  slug: phonely-update-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-update-agent-api-openapi.yml
- filename: phonely-agents-api-openapi.yml
  format: yaml
  label: Phonely Agents API
  slug: phonely-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonely/openapi/phonely-agents-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Phonely Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Phonely exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phonely
provider_slug: phonely
slug: phonely-agentic-access
source_filename: phonely-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/phonely-agents-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /get-agent\n  method: post\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-agents\n  method: post\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /update-agent\n  method: post\n  operationId:\
  \ updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/phonely/agentic-access/phonely-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Artificial Intelligence
- Voice AI
- Voice Agents
- Conversational AI
- Telephony
- Phone
- Call Center
- Contact Center
- SMS
- Webhook
- Workflow Automation
- Scheduling
- CRM
---
