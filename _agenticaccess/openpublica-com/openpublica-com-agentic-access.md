---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: openpublica-com-corpus-api-openapi.yml
  format: yaml
  label: Open Publica Corpus API
  slug: openpublica-com-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpublica-com/openapi/openpublica-com-corpus-api-openapi.yml
- filename: openpublica-com-documents-api-openapi.yml
  format: yaml
  label: Open Publica Documents API
  slug: openpublica-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpublica-com/openapi/openpublica-com-documents-api-openapi.yml
- filename: openpublica-com-governments-api-openapi.yml
  format: yaml
  label: Open Publica Governments API
  slug: openpublica-com-governments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpublica-com/openapi/openpublica-com-governments-api-openapi.yml
- filename: openpublica-com-meetings-api-openapi.yml
  format: yaml
  label: Open Publica Meetings API
  slug: openpublica-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openpublica-com/openapi/openpublica-com-meetings-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Publica Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Open Publica exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Publica
provider_slug: openpublica-com
slug: openpublica-com-agentic-access
source_filename: openpublica-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openpublica-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings\n  method: get\n  operationId: listMeetings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/search\n  method: get\n  operationId: searchMeetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/{id}\n  method: get\n  operationId: getMeeting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vocabulary\n  method: get\n  operationId: getVocabulary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governments\n  method: get\n  operationId: findGovernments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/governments/{id}\n  method: get\n  operationId: getGovernment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governments/{id}/stats\n  method: get\n  operationId: getGovernmentStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governments/{id}/documents\n  method: get\n  operationId: listGovernmentDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governments/{id}/plan\n  method: get\n  operationId: getGovernmentPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/search\n  method: get\n  operationId: searchDocuments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{id}/text\n  method: get\n  operationId: getDocumentText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getCorpusStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations\n  method: get\n  operationId: getOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/transcripts/search\n  method: get\n  operationId: searchTranscriptPhrases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/catalog-search\n  method: get\n  operationId: searchPublishedTranscriptCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/content-search\n  method: get\n  operationId: searchMeetingContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governments/{id}/observations\n  method: get\n  operationId: getGovernmentTopicEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations\n  method: get\n\
  \  operationId: getMultiGovernmentTopicEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openpublica-com/agentic-access/openpublica-com-agentic-access.yml
summary_line: 21 operations
tags:
- Open Publica
- Civic Tech
- Transparency
- Meetings
- Summary
---
