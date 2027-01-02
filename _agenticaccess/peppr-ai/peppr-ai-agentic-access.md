---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 16
api_specs:
- filename: peppr-ai-call-analysis-api-openapi.yml
  format: yaml
  label: Peppr Call Analysis API
  slug: peppr-ai-call-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-analysis-api-openapi.yml
- filename: peppr-ai-call-notes-api-openapi.yml
  format: yaml
  label: Peppr Call Notes API
  slug: peppr-ai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-notes-api-openapi.yml
- filename: peppr-ai-dashboard-api-openapi.yml
  format: yaml
  label: Peppr Dashboard API
  slug: peppr-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-dashboard-api-openapi.yml
- filename: peppr-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: Peppr Knowledge Base API
  slug: peppr-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-knowledge-base-api-openapi.yml
- filename: peppr-ai-qa-pairs-api-openapi.yml
  format: yaml
  label: Peppr QA Pairs API
  slug: peppr-ai-qa-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-qa-pairs-api-openapi.yml
- filename: peppr-ai-sessions-api-openapi.yml
  format: yaml
  label: Peppr Sessions API
  slug: peppr-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-sessions-api-openapi.yml
- filename: peppr-ai-system-api-openapi.yml
  format: yaml
  label: Peppr System API
  slug: peppr-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-system-api-openapi.yml
- filename: peppr-ai-transcripts-api-openapi.yml
  format: yaml
  label: Peppr Transcripts API
  slug: peppr-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-transcripts-api-openapi.yml
consequence_counts:
  read: 16
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Peppr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Peppr exposes 19 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Peppr
provider_slug: peppr-ai
slug: peppr-ai-agentic-access
source_filename: peppr-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/peppr-ai-caspr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 16\n    acting: 3\n  by_consequence:\n    read: 16\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /copilot-sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copilot-sessions/{session_id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /copilot-sessions/{session_id}/transcript\n\
  \  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-analysis/session/{session_id}\n  method: get\n  operationId: getSessionAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-analysis/session/{session_id}/summary\n  method: get\n  operationId: getSessionAnalysisSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-analysis/session/{session_id}/events\n  method: get\n  operationId: getSessionAnalysisEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-analysis/knowledge-gaps\n  method: get\n  operationId:\
  \ listKnowledgeGaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-analysis/coaching-queue\n  method: get\n  operationId: listCoachingQueue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /call-notes/session/{session_id}\n  method: get\n  operationId: getSessionNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qa-pairs\n  method: get\n  operationId: listQAPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qa-pairs\n  method: post\n  operationId: createQAPair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qa-pairs/{qa_pair_id}\n  method: get\n  operationId: getQAPair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qa-pairs/{qa_pair_id}\n  method: patch\n  operationId: updateQAPair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qa-pairs/{qa_pair_id}\n  method: delete\n  operationId: deleteQAPair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qa-pairs/recommendations\n  method: get\n  operationId: listQARecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors\n  method: get\n  operationId: listConnectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connectors/{connector_id}\n  method: get\n  operationId: getConnector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/analytics\n  method: get\n  operationId: getDashboardAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /ping\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/peppr-ai/agentic-access/peppr-ai-agentic-access.yml
summary_line: 19 operations · 3 acting
tags:
- AI Copilot
- Call Analytics
- Sales Enablement
- Conversation Intelligence
- Knowledge Management
- Sales Coaching
- Integration
---
