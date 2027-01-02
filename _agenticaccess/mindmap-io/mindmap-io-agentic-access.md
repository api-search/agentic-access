---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 5
api_specs:
- filename: mindmap-io-attachments-api-openapi.yml
  format: yaml
  label: mindmap.io Attachments API
  slug: mindmap-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-attachments-api-openapi.yml
- filename: mindmap-io-feedback-api-openapi.yml
  format: yaml
  label: mindmap.io Feedback API
  slug: mindmap-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-feedback-api-openapi.yml
- filename: mindmap-io-generation-api-openapi.yml
  format: yaml
  label: mindmap.io Generation API
  slug: mindmap-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-generation-api-openapi.yml
- filename: mindmap-io-maps-api-openapi.yml
  format: yaml
  label: mindmap.io Maps API
  slug: mindmap-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-maps-api-openapi.yml
- filename: mindmap-io-nodes-api-openapi.yml
  format: yaml
  label: mindmap.io Nodes API
  slug: mindmap-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-nodes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mindmap.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback
operation_count: 21
overview: 'mindmap.io exposes 21 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mindmap.io
provider_slug: mindmap-io
slug: mindmap-io-agentic-access
source_filename: mindmap-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mindmap-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 5\n    acting: 16\n  by_consequence:\n    read: 5\n    write: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mindmaps\n  method: get\n  operationId: listMindmaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mindmaps\n  method: post\n  operationId: createMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/import\n  method: post\n  operationId: importMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{id}\n  method: get\n  operationId: getMindmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mindmaps/{id}\n  method: delete\n  operationId: deleteMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/mindmaps/{id}/publish\n  method: post\n  operationId: publishMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{id}/publish\n  method: delete\n  operationId: unpublishMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{id}/layout\n  method: put\n  operationId: setMapLayout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{id}/title\n  method: put\n  operationId: renameMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/files\n  method: post\n  operationId: uploadAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/files/{attachmentId}\n  method: get\n  operationId: readAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes\n  method: post\n  operationId: createNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}\n  method: get\n  operationId: getNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}\n  method: patch\n  operationId: updateNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}\n  method: delete\n  operationId: deleteNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}/submit\n  method: post\n  operationId: submitNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}/auto-expand\n  method: post\n  operationId: autoExpandNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}/retry\n  method: post\n  operationId: retryNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}/interrupt\n  method: post\n  operationId: interruptNode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mindmaps/{mapId}/nodes/{nodeId}/subtree\n  method: get\n  operationId: getSubtree\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mindmap-io/agentic-access/mindmap-io-agentic-access.yml
summary_line: 21 operations · 16 acting
tags:
- Company
- Mind Mapping
- Artificial Intelligence
- Productivity
- MCP
- Agents
- Knowledge Management
---
