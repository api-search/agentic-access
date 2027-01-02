---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: stemconsole-ai-batches-api-openapi.yml
  format: yaml
  label: StemConsole Batches API
  slug: stemconsole-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-batches-api-openapi.yml
- filename: stemconsole-ai-health-api-openapi.yml
  format: yaml
  label: StemConsole Health API
  slug: stemconsole-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-health-api-openapi.yml
- filename: stemconsole-ai-me-api-openapi.yml
  format: yaml
  label: StemConsole Me API
  slug: stemconsole-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-me-api-openapi.yml
- filename: stemconsole-ai-setlists-api-openapi.yml
  format: yaml
  label: StemConsole Setlists API
  slug: stemconsole-ai-setlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-setlists-api-openapi.yml
- filename: stemconsole-ai-splits-api-openapi.yml
  format: yaml
  label: StemConsole Splits API
  slug: stemconsole-ai-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-splits-api-openapi.yml
- filename: stemconsole-ai-uploads-api-openapi.yml
  format: yaml
  label: StemConsole Uploads API
  slug: stemconsole-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stemconsole-ai/openapi/stemconsole-ai-uploads-api-openapi.yml
consequence_counts:
  read: 6
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StemConsole Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'StemConsole exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StemConsole
provider_slug: stemconsole-ai
slug: stemconsole-ai-agentic-access
source_filename: stemconsole-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stemconsole-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 6\n    acting: 10\n  by_consequence:\n    read: 6\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: v1_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: v1_me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /splits\n  method: post\n  operationId:\
  \ v1_create_split_splits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /splits\n  method: get\n  operationId: v1_list_splits_splits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /splits/batch\n  method: post\n  operationId: v1_create_batch_splits_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batch_id}\n  method: get\n  operationId: v1_get_batch_batches__batch_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{batch_id}\n  method: delete\n  operationId: v1_cancel_batch_batches__batch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: v1_start_upload_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/complete\n  method: post\n  operationId: v1_complete_upload_uploads_complete_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /splits/{split_id}\n  method: get\n  operationId: v1_get_split_splits__split_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /splits/{split_id}\n  method: patch\n  operationId: v1_rename_split_splits__split_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /splits/{split_id}\n  method: delete\n  operationId: v1_delete_split_splits__split_id__delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setlists\n  method: get\n  operationId: v1_list_setlists_setlists_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setlists\n  method: post\n  operationId: v1_create_setlist_setlists_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setlists/{setlist_id}\n  method: put\n  operationId: v1_update_setlist_setlists__setlist_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setlists/{setlist_id}\n  method: delete\n  operationId: v1_delete_setlist_setlists__setlist_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stemconsole-ai/agentic-access/stemconsole-ai-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Audio
- Artificial Intelligence
- Music
- Stem Splitting
- Web App
---
