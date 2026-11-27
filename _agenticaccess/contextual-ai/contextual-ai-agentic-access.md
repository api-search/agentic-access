---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 35
api_specs:
- filename: contextual-ai-agents-api-openapi.yml
  format: yaml
  label: Contextual AI Agents API
  slug: contextual-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-agents-api-openapi.yml
- filename: contextual-ai-datastores-api-openapi.yml
  format: yaml
  label: Contextual AI Datastores API
  slug: contextual-ai-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-datastores-api-openapi.yml
- filename: contextual-ai-generate-api-openapi.yml
  format: yaml
  label: Contextual AI Generate API
  slug: contextual-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-generate-api-openapi.yml
- filename: contextual-ai-lmunit-api-openapi.yml
  format: yaml
  label: Contextual AI LMUnit API
  slug: contextual-ai-lmunit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-lmunit-api-openapi.yml
- filename: contextual-ai-parse-api-openapi.yml
  format: yaml
  label: Contextual AI Parse API
  slug: contextual-ai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-parse-api-openapi.yml
- filename: contextual-ai-rerank-api-openapi.yml
  format: yaml
  label: Contextual AI Rerank API
  slug: contextual-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-rerank-api-openapi.yml
- filename: contextual-ai-users-api-openapi.yml
  format: yaml
  label: Contextual AI Users API
  slug: contextual-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-users-api-openapi.yml
- filename: contextual-ai-agents-id-query-api-openapi.yml
  format: yaml
  label: Contextual AI /agents/{id}/query API
  slug: contextual-ai-agents-id-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-agents-id-query-api-openapi.yml
- filename: contextual-ai-billing-api-openapi.yml
  format: yaml
  label: Contextual AI /billing API
  slug: contextual-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-billing-api-openapi.yml
- filename: contextual-ai-contents-api-openapi.yml
  format: yaml
  label: Contextual AI /contents API
  slug: contextual-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-contents-api-openapi.yml
- filename: contextual-ai-datastores-id-documents-api-openapi.yml
  format: yaml
  label: Contextual AI /datastores/{id}/documents API
  slug: contextual-ai-datastores-id-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-datastores-id-documents-api-openapi.yml
- filename: contextual-ai-extract-api-openapi.yml
  format: yaml
  label: Contextual AI /extract API
  slug: contextual-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-extract-api-openapi.yml
- filename: contextual-ai-workspaces-api-openapi.yml
  format: yaml
  label: Contextual AI /workspaces API
  slug: contextual-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextual-ai/openapi/contextual-ai-workspaces-api-openapi.yml
consequence_counts:
  read: 35
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Contextual AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 63
overview: 'Contextual AI exposes 63 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read and 28 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Contextual AI
provider_slug: contextual-ai
slug: contextual-ai-agentic-access
source_filename: contextual-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/contextual-ai-agents-api-openapi.yml, openapi/contextual-ai-agents-id-query-api-openapi.yml,\n  openapi/contextual-ai-agents-query-api-openapi.yml, openapi/contextual-ai-billing-api-openapi.yml,\n  openapi/contextual-ai-contents-api-openapi.yml, openapi/contextual-ai-datastores-api-openapi.yml,\n  openapi/contextual-ai-datastores-id-documents-api-openapi.yml, openapi/contextual-ai-documents-api-openapi.yml,\n  openapi/contextual-ai-extract-api-openapi.yml, openapi/contextual-ai-generate-api-openapi.yml,\n  openapi/contextual-ai-lmunit-api-openapi.yml, openapi/contextual-ai-parse-api-openapi.yml,\n  openapi/contextual-ai-rerank-api-openapi.yml, openapi/contextual-ai-users-api-openapi.yml,\n  openapi/contextual-ai-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    acting: 28\n    connected: 35\n  by_consequence:\n    write: 28\n    read: 35\n  human_in_the_loop_required: 0\noperations:\n- path: /agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: get\n  operationId: getAgentMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: patch\n  operationId: editAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/query/acl\n  method: post\n  operationId: Query_agents__agent_id__query_acl_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/query\n\
  \  method: post\n  operationId: Query_agents__agent_id__query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/query/{message_id}/retrieval/info\n  method: get\n  operationId: Get_Retrieval_Info_agents__agent_id__query__message_id__retrieval_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/feedback\n  method: post\n  operationId: provide_feedback_agents__agent_id__feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/metrics\n  method: get\n  operationId: Get_Metrics_agents__agent_id__metrics_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/query\n  method: post\n  operationId: queryAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/feedback\n  method: post\n  operationId: provideFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/balance\n  method: get\n  operationId: get_balance_billing_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/balance/top-ups\n\
  \  method: get\n  operationId: get_top_up_history_endpoint_billing_balance_top_ups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/usages/monthly\n  method: get\n  operationId: get_monthly_usage_endpoint_billing_usages_monthly_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/usages/acl\n  method: get\n  operationId: get_acl_step_usage_endpoint_billing_usages_acl_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/usages/earliest_date\n  method: get\n  operationId: get_earliest_usage_date_endpoint_billing_usages_earliest_date_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /billing/billing_mode/history\n  method: get\n  operationId: get_billing_mode_history_billing_billing_mode_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/metadata\n  method: get\n  operationId: get_billing_metadata_billing_metadata_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/contents\n  method: get\n  operationId: get_document_contents_datastores__datastore_id__contents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/contents/{content_id}/metadata\n  method: get\n  operationId: get_content_metadata_datastores__datastore_id__contents__content_id__metadata_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores\n  method: post\n  operationId: createDatastore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores\n  method: get\n  operationId: listDatastores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}\n  method: get\n  operationId: getDatastoreMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}\n  method: delete\n  operationId:\
  \ deleteDatastore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents\n  method: post\n  operationId: ingest_document_datastores__datastore_id__documents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents\n  method: get\n  operationId: list_documents_datastores__datastore_id__documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/documents/{document_id}/metadata\n\
  \  method: get\n  operationId: get_document_metadata_datastores__datastore_id__documents__document_id__metadata_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/documents/{document_id}/metadata\n  method: put\n  operationId: update_document_metadata_datastores__datastore_id__documents__document_id__metadata_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents/{document_id}\n  method: delete\n  operationId: delete_document_datastores__datastore_id__documents__document_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents/{document_id}/parse\n  method: get\n  operationId: get_parse_results_datastores__datastore_id__documents__document_id__parse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/chunks/{content_id}/content\n  method: put\n  operationId: edit_chunk_content_datastores__datastore_id__chunks__content_id__content_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents\n  method: post\n\
  \  operationId: ingestDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datastores/{datastore_id}/documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datastores/{datastore_id}/documents/{document_id}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/schemas\n  method: get\n  operationId: list_schemas_extract_schemas_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/schemas\n  method: post\n  operationId: create_schema_extract_schemas_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/schemas/{schema_id}\n  method: get\n  operationId: get_schema_extract_schemas__schema_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/schemas/{schema_id}\n  method: put\n  operationId: update_schema_extract_schemas__schema_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/schemas/{schema_id}\n  method: delete\n  operationId: delete_schema_extract_schemas__schema_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/documents\n  method: get\n  operationId: list_documents_extract_documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/documents/upload\n  method: post\n  operationId: upload_document_extract_documents_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/documents/{document_id}\n  method: get\n  operationId: get_document_extract_documents__document_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/documents/{document_id}\n  method: delete\n  operationId: delete_document_extract_documents__document_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/jobs\n  method: get\n  operationId: list_jobs_extract_jobs_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/jobs\n  method: post\n  operationId: start_extraction_job_extract_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/jobs/{job_id}/stream\n  method: get\n  operationId: resume_streaming_extraction_extract_jobs__job_id__stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/jobs/{job_id}\n  method: get\n  operationId: get_job_status_extract_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /extract/jobs/{job_id}/results\n  method: get\n  operationId: get_job_results_extract_jobs__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/jobs/{job_id}/results\n  method: put\n  operationId: update_job_results_extract_jobs__job_id__results_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /lmunit\n  method: post\n  operationId: lmunit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse\n  method: post\n  operationId: parseFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse/jobs/{job_id}/status\n  method: get\n  operationId: parseStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parse/jobs/{job_id}/results\n  method: get\n  operationId: parseResult\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parse/jobs\n  method: get\n  operationId: parseListJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rerank\n  method: post\n  operationId: rerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: patch\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: delete\n  operationId: removeUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/invite\n  method: post\n  operationId: inviteUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/consent\n  method: get\n  operationId: get_consent_workspaces_consent_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/consent\n  method: put\n  operationId: update_consent_workspaces_consent_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/contextual-ai/agentic-access/contextual-ai-agentic-access.yml
summary_line: 63 operations · 28 acting
tags:
- Artificial Intelligence
- RAG
- LLM
- Grounded Language Model
- Enterprise
- Real-Time
- Foundation Models
---
