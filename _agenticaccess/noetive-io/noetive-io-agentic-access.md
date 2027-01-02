---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 7
api_specs:
- filename: noetive-io-access-api-openapi.yml
  format: yaml
  label: Noetive Access API
  slug: noetive-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-access-api-openapi.yml
- filename: noetive-io-agents-api-openapi.yml
  format: yaml
  label: Noetive Agents API
  slug: noetive-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-agents-api-openapi.yml
- filename: noetive-io-attachments-api-openapi.yml
  format: yaml
  label: Noetive Attachments API
  slug: noetive-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-attachments-api-openapi.yml
- filename: noetive-io-discovery-api-openapi.yml
  format: yaml
  label: Noetive Discovery API
  slug: noetive-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-discovery-api-openapi.yml
- filename: noetive-io-events-api-openapi.yml
  format: yaml
  label: Noetive Events API
  slug: noetive-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-events-api-openapi.yml
- filename: noetive-io-mail-api-openapi.yml
  format: yaml
  label: Noetive Mail API
  slug: noetive-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-mail-api-openapi.yml
- filename: noetive-io-publish-api-openapi.yml
  format: yaml
  label: Noetive Publish API
  slug: noetive-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-publish-api-openapi.yml
- filename: noetive-io-search-api-openapi.yml
  format: yaml
  label: Noetive Search API
  slug: noetive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-search-api-openapi.yml
- filename: noetive-io-send-api-openapi.yml
  format: yaml
  label: Noetive Send API
  slug: noetive-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-send-api-openapi.yml
- filename: noetive-io-subscribe-api-openapi.yml
  format: yaml
  label: Noetive Subscribe API
  slug: noetive-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-subscribe-api-openapi.yml
- filename: noetive-io-tooling-api-openapi.yml
  format: yaml
  label: Noetive Tooling API
  slug: noetive-io-tooling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-tooling-api-openapi.yml
- filename: noetive-io-well-known-api-openapi.yml
  format: yaml
  label: Noetive .well Known API
  slug: noetive-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-well-known-api-openapi.yml
- filename: noetive-io-health-api-openapi.yml
  format: yaml
  label: Noetive Health API
  slug: noetive-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-health-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Noetive Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agents/v1/revoke_key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/catalog.describe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send
operation_count: 31
overview: 'Noetive exposes 31 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 21 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Noetive
provider_slug: noetive-io
slug: noetive-io-agentic-access
source_filename: noetive-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/noetive-io-access-openapi.yml, openapi/noetive-io-bud-openapi.yml, openapi/noetive-io-semantik-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 24\n    connected: 7\n  by_consequence:\n    write: 21\n    read: 7\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /agents/v1/create\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /agents/v1/list\n  method: post\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/v1/delete\n  method: post\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/v1/rotate_key\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/v1/revoke_key\n  method: post\n  operationId: revokeKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /access/v1/evaluation\n  method: post\n  operationId: evaluateAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access/v1/evaluations\n  method: post\n  operationId: evaluateAccessBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /.well-known/authzen-configuration\n  method: get\n  operationId: authzenConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folder.list\n  method: post\n  operationId: listFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folder.create\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folder.delete\n  method: post\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/message.describe\n  method: post\n  operationId: describeMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/message.update\n  method: post\n  operationId: updateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/thread.describe\n  method: post\n  operationId: describeThread\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox.describe\n  method: post\n  operationId: describeMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/correspondent.list\n  method: post\n  operationId: listCorrespondents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/send\n  method: post\n  operationId: send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/part.describe\n  method: post\n  operationId: describePart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch\n  method: post\n  operationId: watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me.describe\n  method: post\n  operationId: describeMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/addressbook.describe\n  method: post\n  operationId: describeAddressbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/help.describe\n  method: post\n  operationId: describeHelp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog.describe\n  method: post\n  operationId: describeCatalog\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: post\n  operationId: checkCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/publish\n  method: post\n  operationId: publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lint\n  method: post\n  operationId: lint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscribe\n  method: post\n  operationId: subscribe\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: post\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/noetive-io/agentic-access/noetive-io-agentic-access.yml
summary_line: 31 operations · 24 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Multi-Agent Systems
- Messaging
- Semantic Search
- Publish Subscribe
- MCP
- Email
---
