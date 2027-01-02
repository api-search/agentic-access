---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 28
api_specs:
- filename: lemongraph-dev-agents-api-openapi.yml
  format: yaml
  label: Lemongraph Agents API
  slug: lemongraph-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-agents-api-openapi.yml
- filename: lemongraph-dev-allowlist-api-openapi.yml
  format: yaml
  label: Lemongraph Allowlist API
  slug: lemongraph-dev-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-allowlist-api-openapi.yml
- filename: lemongraph-dev-approvals-api-openapi.yml
  format: yaml
  label: Lemongraph Approvals API
  slug: lemongraph-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-approvals-api-openapi.yml
- filename: lemongraph-dev-completed-api-openapi.yml
  format: yaml
  label: Lemongraph Completed API
  slug: lemongraph-dev-completed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-completed-api-openapi.yml
- filename: lemongraph-dev-contacts-api-openapi.yml
  format: yaml
  label: Lemongraph Contacts API
  slug: lemongraph-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-contacts-api-openapi.yml
- filename: lemongraph-dev-entitlement-api-openapi.yml
  format: yaml
  label: Lemongraph Entitlement API
  slug: lemongraph-dev-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-entitlement-api-openapi.yml
- filename: lemongraph-dev-imports-api-openapi.yml
  format: yaml
  label: Lemongraph Imports API
  slug: lemongraph-dev-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-imports-api-openapi.yml
- filename: lemongraph-dev-integrations-api-openapi.yml
  format: yaml
  label: Lemongraph Integrations API
  slug: lemongraph-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-integrations-api-openapi.yml
- filename: lemongraph-dev-jobs-api-openapi.yml
  format: yaml
  label: Lemongraph Jobs API
  slug: lemongraph-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-jobs-api-openapi.yml
- filename: lemongraph-dev-me-api-openapi.yml
  format: yaml
  label: Lemongraph Me API
  slug: lemongraph-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-me-api-openapi.yml
- filename: lemongraph-dev-notes-api-openapi.yml
  format: yaml
  label: Lemongraph Notes API
  slug: lemongraph-dev-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-notes-api-openapi.yml
- filename: lemongraph-dev-onboarding-api-openapi.yml
  format: yaml
  label: Lemongraph Onboarding API
  slug: lemongraph-dev-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-onboarding-api-openapi.yml
- filename: lemongraph-dev-scheduling-api-openapi.yml
  format: yaml
  label: Lemongraph Scheduling API
  slug: lemongraph-dev-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-scheduling-api-openapi.yml
- filename: lemongraph-dev-suggested-api-openapi.yml
  format: yaml
  label: Lemongraph Suggested API
  slug: lemongraph-dev-suggested-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-suggested-api-openapi.yml
- filename: lemongraph-dev-tasks-api-openapi.yml
  format: yaml
  label: Lemongraph Tasks API
  slug: lemongraph-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-tasks-api-openapi.yml
- filename: lemongraph-dev-transcriptions-api-openapi.yml
  format: yaml
  label: Lemongraph Transcriptions API
  slug: lemongraph-dev-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-transcriptions-api-openapi.yml
- filename: lemongraph-dev-up-next-api-openapi.yml
  format: yaml
  label: Lemongraph Up Next API
  slug: lemongraph-dev-up-next-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-up-next-api-openapi.yml
- filename: lemongraph-dev-upload-api-openapi.yml
  format: yaml
  label: Lemongraph Upload API
  slug: lemongraph-dev-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemongraph-dev/openapi/lemongraph-dev-upload-api-openapi.yml
consequence_counts:
  physical: 1
  read: 28
  safety-critical: 1
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Lemongraph Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tasks/by-key/{key}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/up-next/order
operation_count: 75
overview: 'Lemongraph exposes 75 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 45 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lemongraph
provider_slug: lemongraph-dev
slug: lemongraph-dev-agentic-access
source_filename: lemongraph-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/lemongraph-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    connected: 28\n    acting: 47\n  by_consequence:\n    read: 28\n    write: 45\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/integrations/{providerConfigKey}/callback\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/image\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/by-key/{key}/delegate\n\
  \  method: post\n  operationId: tasks.delegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/by-key/{key}/assign\n  method: post\n  operationId: tasks.assign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/by-key/{key}/message\n  method: post\n  operationId: tasks.message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/tasks/assigned\n  method: get\n  operationId: tasks.getAssigned\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/by-key/{key}/start\n  method: post\n  operationId: tasks.start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/by-key/{key}/stop\n  method: post\n  operationId: tasks.stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n  \
  \  audit: required\n- path: /v1/tasks/by-key/{key}/progress\n  method: post\n  operationId: tasks.log\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/tags/{id}\n  method: patch\n  operationId: tasks.renameTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/tags/{id}/icon\n  method: patch\n  operationId: tasks.saveTagIcon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/tags/{id}/agents\n  method: patch\n  operationId: tasks.saveTagAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/tags/move\n  method: post\n  operationId: tasks.moveTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/onboarding\n  method: get\n  operationId: tasks.getOnboarding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/tasks/tags\n  method: get\n  operationId: tasks.getTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: tasks.getUnfinished\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: tasks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}\n  method: get\n  operationId: tasks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/tasks/{id}\n  method: patch\n  operationId: tasks.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/complete\n  method: post\n  operationId: tasks.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/by-key/{key}/close\n  method: post\n  operationId: tasks.close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}/history\n  method: get\n  operationId: tasks.getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/move\n  method: post\n  operationId: tasks.move\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/today\n  method: get\n  operationId: tasks.getToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/today/{commitment}\n  method: delete\n  operationId: tasks.removeFromToday\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/by-key/{key}\n  method: get\n  operationId: tasks.getByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/manifest\n  method: get\n  operationId: agents.manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: agents.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: agents.create\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}\n  method: patch\n  operationId: agents.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{id}\n  method: delete\n  operationId: agents.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcriptions\n  method: post\n  operationId: transcriptions.create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations\n  method: get\n  operationId: integrations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/{providerConfigKey}/credential\n  method: put\n  operationId: integrations.saveCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{providerConfigKey}/credential\n  method: delete\n  operationId: integrations.deleteCredential\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{providerConfigKey}/authorize\n  method: get\n  operationId: integrations.authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/apple-calendar/events\n  method: put\n  operationId: integrations.saveAppleCalendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/apple-notes/manifest\n  method: post\n  operationId: integrations.reconcileAppleNotes\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/apple-notes/notes\n  method: put\n  operationId: integrations.saveAppleNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/apple-mail/manifest\n  method: post\n  operationId: integrations.reconcileAppleMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/integrations/apple-mail/messages\n  method: put\n  operationId: integrations.saveAppleMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/apple-mail/attachments\n  method: put\n  operationId: integrations.saveAppleMailAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/onboarding\n  method: post\n  operationId: me.completeOnboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: patch\n  operationId: me.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: delete\n  operationId: me.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/me/character\n  method: get\n  operationId: me.getCharacter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/character\n  method: put\n  operationId: me.saveCharacter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/up-next/order\n  method: put\n  operationId: upNext.saveOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/up-next\n  method: get\n  operationId: upNext.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/up-next/snoozes\n  method: post\n  operationId: upNext.snooze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals\n  method: get\n  operationId: approvals.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/{integration}/{tool}\n  method: put\n  operationId: approvals.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/completed\n  method: get\n  operationId: completed.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: jobs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/complete\n  method: post\n  operationId: jobs.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suggested\n  method: get\n  operationId: suggested.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suggested/{id}/approve\n  method: post\n  operationId: suggested.approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suggested/{id}/reject\n  method: post\n  operationId: suggested.reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notes\n  method: get\n  operationId: notes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notes/{jobId}/{milestoneId}\n  method: get\n  operationId: notes.detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notes/{jobId}/{milestoneId}\n  method: put\n  operationId: notes.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notes/{jobId}/{milestoneId}\n  method: delete\n  operationId: notes.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/notes/{jobId}/{milestoneId}/read\n  method: post\n  operationId: notes.read\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts\n  method: get\n  operationId: contacts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}\n  method: delete\n  operationId: contacts.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{id}/wiki\n  method: get\n\
  \  operationId: contacts.wiki\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduling\n  method: get\n  operationId: scheduling.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduling\n  method: put\n  operationId: scheduling.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/allowlist\n  method: get\n  operationId: allowlist.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/allowlist\n  method: post\n  operationId:\
  \ allowlist.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/allowlist/{email}\n  method: delete\n  operationId: allowlist.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entitlement\n  method: get\n  operationId: entitlement.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imports\n  method: post\n  operationId: imports.start\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/upload\n  method: post\n  operationId: upload.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lemongraph-dev/agentic-access/lemongraph-dev-agentic-access.yml
summary_line: 75 operations · 47 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Collaboration
- Productivity
- Platform
---
