---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 12
api_specs:
- filename: llamacloud-documents-api-openapi.yml
  format: yaml
  label: LlamaCloud Documents API
  slug: llamacloud-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llamacloud/openapi/llamacloud-documents-api-openapi.yml
- filename: llamacloud-extraction-api-openapi.yml
  format: yaml
  label: LlamaCloud Extraction API
  slug: llamacloud-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llamacloud/openapi/llamacloud-extraction-api-openapi.yml
- filename: llamacloud-parsing-api-openapi.yml
  format: yaml
  label: LlamaCloud Parsing API
  slug: llamacloud-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llamacloud/openapi/llamacloud-parsing-api-openapi.yml
- filename: llamacloud-pipelines-api-openapi.yml
  format: yaml
  label: LlamaCloud Pipelines API
  slug: llamacloud-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llamacloud/openapi/llamacloud-pipelines-api-openapi.yml
- filename: llamacloud-retrieval-api-openapi.yml
  format: yaml
  label: LlamaCloud Retrieval API
  slug: llamacloud-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llamacloud/openapi/llamacloud-retrieval-api-openapi.yml
consequence_counts:
  read: 12
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LlamaCloud Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'LlamaCloud exposes 19 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LlamaCloud
provider_slug: llamacloud
slug: llamacloud-agentic-access
source_filename: llamacloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/llamacloud-documents-api-openapi.yml, openapi/llamacloud-extraction-api-openapi.yml,\n  openapi/llamacloud-parsing-api-openapi.yml, openapi/llamacloud-pipelines-api-openapi.yml,\n  openapi/llamacloud-retrieval-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 7\n    connected: 12\n  by_consequence:\n    write: 7\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines/{pipeline_id}/documents\n  method: post\n  operationId: createPipelineDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipelines/{pipeline_id}/documents\n  method: get\n  operationId: listPipelineDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extraction/extraction-agents\n  method: post\n  operationId: createExtractionAgent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extraction/extraction-agents\n  method: get\n  operationId: listExtractionAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extraction/jobs\n  method: post\n  operationId: runExtractionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extraction/jobs/{job_id}\n  method: get\n  operationId: getExtractionJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extraction/jobs/{job_id}/result\n  method: get\n  operationId: getExtractionJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parsing/upload\n  method: post\n  operationId: uploadParsingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parsing/job/{job_id}\n  method: get\n  operationId: getParsingJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parsing/job/{job_id}/result/markdown\n  method: get\n  operationId: getParsingResultMarkdown\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parsing/job/{job_id}/result/json\n  method: get\n  operationId: getParsingResultJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines\n  method: post\n  operationId: createPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipelines\n  method: get\n  operationId: listPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines/{pipeline_id}\n  method: get\n  operationId: getPipeline\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines/{pipeline_id}/status\n  method: get\n  operationId: getPipelineStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines/{pipeline_id}/files\n  method: post\n  operationId: addFilesToPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipelines/{pipeline_id}/retrieve\n  method: post\n  operationId: retrieveFromPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/llamacloud/agentic-access/llamacloud-agentic-access.yml
summary_line: 19 operations · 7 acting
tags:
- Artificial Intelligence
- Document Parsing
- Extraction
- Indexing
- Retrieval
- RAG
---
