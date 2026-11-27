---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: leafchat-app-documents-api-openapi.yml
  format: yaml
  label: leafchat Documents API
  slug: leafchat-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-documents-api-openapi.yml
- filename: leafchat-app-drafts-api-openapi.yml
  format: yaml
  label: leafchat Drafts API
  slug: leafchat-app-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-drafts-api-openapi.yml
- filename: leafchat-app-folders-api-openapi.yml
  format: yaml
  label: leafchat Folders API
  slug: leafchat-app-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-folders-api-openapi.yml
- filename: leafchat-app-sources-api-openapi.yml
  format: yaml
  label: leafchat Sources API
  slug: leafchat-app-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-sources-api-openapi.yml
- filename: leafchat-app-sync-api-openapi.yml
  format: yaml
  label: leafchat Sync API
  slug: leafchat-app-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-sync-api-openapi.yml
consequence_counts:
  read: 10
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: leafchat Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'leafchat exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: leafchat
provider_slug: leafchat-app
slug: leafchat-app-agentic-access
source_filename: leafchat-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/leafchat-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 10\n    acting: 10\n  by_consequence:\n    read: 10\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /knowledge/sources\n  method: get\n  operationId: list_knowledge_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/sources/{source_id}\n  method: get\n  operationId: get_knowledge_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /knowledge/sources/{source_id}/sync\n  method: post\n  operationId: sync_knowledge_source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/sources/{source_id}/uploads/{sha256}\n  method: put\n  operationId: upload_knowledge_source_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/folders\n  method: get\n  operationId: list_knowledge_folders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /knowledge/documents\n  method: get\n  operationId: list_knowledge_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/documents\n  method: post\n  operationId: create_knowledge_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/documents/{document_id}\n  method: get\n  operationId: get_knowledge_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/documents/{document_id}\n  method: patch\n  operationId: update_knowledge_document\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/documents/{document_id}\n  method: delete\n  operationId: delete_knowledge_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/documents/{document_id}/content\n  method: get\n  operationId: get_knowledge_document_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/documents/{document_id}/revisions\n  method: get\n  operationId: list_knowledge_document_revisions\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/sources/{source_id}/documents/{external_id}\n  method: put\n  operationId: upsert_knowledge_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/documents/{document_id}/revisions/{revision_id}/restore\n  method: post\n  operationId: restore_knowledge_document_revision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/documents/{document_id}/retry\n  method:\
  \ post\n  operationId: retry_knowledge_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/drafts\n  method: get\n  operationId: list_knowledge_drafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/drafts\n  method: post\n  operationId: create_knowledge_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/drafts/{draft_id}\n  method: get\n  operationId: get_knowledge_draft\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/drafts/{draft_id}\n  method: delete\n  operationId: discard_knowledge_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/drafts/{draft_id}/content\n  method: get\n  operationId: get_knowledge_draft_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leafchat-app/agentic-access/leafchat-app-agentic-access.yml
summary_line: 20 operations · 10 acting
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Automation
- Software-as-a-Service
---
