---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 12
api_specs:
- filename: version-story-compare-api-keys-api-openapi.yml
  format: yaml
  label: Version Story Api Keys API
  slug: version-story-compare-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-api-keys-api-openapi.yml
- filename: version-story-compare-compare-api-openapi.yml
  format: yaml
  label: Version Story Compare API
  slug: version-story-compare-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-compare-api-openapi.yml
- filename: version-story-compare-create-api-openapi.yml
  format: yaml
  label: Version Story Create API
  slug: version-story-compare-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-create-api-openapi.yml
- filename: version-story-compare-documents-api-openapi.yml
  format: yaml
  label: Version Story Documents API
  slug: version-story-compare-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-documents-api-openapi.yml
- filename: version-story-compare-edit-api-openapi.yml
  format: yaml
  label: Version Story Edit API
  slug: version-story-compare-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-edit-api-openapi.yml
- filename: version-story-compare-files-api-openapi.yml
  format: yaml
  label: Version Story Files API
  slug: version-story-compare-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-files-api-openapi.yml
- filename: version-story-compare-health-api-openapi.yml
  format: yaml
  label: Version Story Health API
  slug: version-story-compare-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-health-api-openapi.yml
- filename: version-story-compare-merge-api-openapi.yml
  format: yaml
  label: Version Story Merge API
  slug: version-story-compare-merge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-merge-api-openapi.yml
- filename: version-story-compare-reference-api-openapi.yml
  format: yaml
  label: Version Story Reference API
  slug: version-story-compare-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-reference-api-openapi.yml
consequence_counts:
  read: 12
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Version Story Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Version Story exposes 30 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Version Story
provider_slug: version-story-compare
slug: version-story-compare-agentic-access
source_filename: version-story-compare-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/version-story-compare-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 12\n    acting: 18\n  by_consequence:\n    read: 12\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: create_api_key_v1_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reference/{topic}\n  method: get\n  operationId: reference_v1_reference__topic__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare\n  method: post\n  operationId: create_comparison_v1_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare/{comparison_id}\n  method: get\n  operationId: get_comparison_v1_compare__comparison_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare/{comparison_id}/acknowledge\n\
  \  method: post\n  operationId: acknowledge_comparison_download_v1_compare__comparison_id__acknowledge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merge\n  method: post\n  operationId: create_merge_v1_merge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merge/{merge_id}\n  method: get\n  operationId: get_merge_v1_merge__merge_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merge/{merge_id}/acknowledge\n\
  \  method: post\n  operationId: acknowledge_merge_download_v1_merge__merge_id__acknowledge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/content\n  method: get\n  operationId: get_edit_document_v1_files__file_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/edit\n  method: post\n  operationId: create_edit_v1_edit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/edit/{edit_id}\n\
  \  method: get\n  operationId: get_edit_v1_edit__edit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/edit/{edit_id}/acknowledge\n  method: post\n  operationId: acknowledge_edit_download_v1_edit__edit_id__acknowledge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compare/selective\n  method: post\n  operationId: create_selective_comparison_v1_compare_selective_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/create\n  method: post\n  operationId: create_document_file_v1_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/create/{creation_id}\n  method: get\n  operationId: get_created_document_v1_create__creation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/create/{creation_id}/acknowledge\n  method: post\n  operationId: acknowledge_created_document_download_v1_create__creation_id__acknowledge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents\n  method: post\n  operationId: create_document_v1_documents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents\n  method: get\n  operationId: list_documents_v1_documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_id}\n  method: get\n  operationId: get_document_v1_documents__document_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_id}\n  method: patch\n  operationId: patch_document_v1_documents__document_id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{document_id}\n  method: delete\n  operationId: delete_document_v1_documents__document_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{document_id}/versions\n  method: post\n  operationId: create_version_v1_documents__document_id__versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{document_id}/versions/{version_id}\n  method: get\n  operationId: get_version_v1_documents__document_id__versions__version_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_id}/versions/{version_id}\n  method: patch\n  operationId: patch_version_v1_documents__document_id__versions__version_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{document_id}/versions/{version_id}\n  method: delete\n  operationId: delete_version_v1_documents__document_id__versions__version_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{document_id}/elements/lookup\n  method: post\n  operationId: lookup_elements_v1_documents__document_id__elements_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files\n  method: post\n  operationId: upload_file_v1_files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}\n  method: get\n  operationId: get_file_v1_files__file_id__get\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}/acknowledge\n  method: post\n  operationId: acknowledge_file_download_v1_files__file_id__acknowledge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/version-story-compare/agentic-access/version-story-compare-agentic-access.yml
summary_line: 30 operations · 18 acting
tags:
- Company
- Document-Comparison
- Redlining
- Legal Tech
- Microsoft Word
- PDF
- Version Control
- MCP
---
