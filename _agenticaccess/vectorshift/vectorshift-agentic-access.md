---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 32
api_specs:
- filename: vectorshift-actions-api-openapi.yml
  format: yaml
  label: VectorShift Actions API
  slug: vectorshift-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-actions-api-openapi.yml
- filename: vectorshift-changes-api-openapi.yml
  format: yaml
  label: VectorShift Changes API
  slug: vectorshift-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-changes-api-openapi.yml
- filename: vectorshift-chatbot-api-openapi.yml
  format: yaml
  label: VectorShift Chatbot API
  slug: vectorshift-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbot-api-openapi.yml
- filename: vectorshift-chatbots-api-openapi.yml
  format: yaml
  label: VectorShift Chatbots API
  slug: vectorshift-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbots-api-openapi.yml
- filename: vectorshift-decisions-api-openapi.yml
  format: yaml
  label: VectorShift Decisions API
  slug: vectorshift-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-decisions-api-openapi.yml
- filename: vectorshift-facts-and-figures-api-openapi.yml
  format: yaml
  label: VectorShift facts and figures API
  slug: vectorshift-facts-and-figures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-facts-and-figures-api-openapi.yml
- filename: vectorshift-imports-api-openapi.yml
  format: yaml
  label: VectorShift Imports API
  slug: vectorshift-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-imports-api-openapi.yml
- filename: vectorshift-knowledge-base-api-openapi.yml
  format: yaml
  label: VectorShift Knowledge Base API
  slug: vectorshift-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-knowledge-base-api-openapi.yml
- filename: vectorshift-model-api-openapi.yml
  format: yaml
  label: VectorShift Model API
  slug: vectorshift-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-model-api-openapi.yml
- filename: vectorshift-pipeline-api-openapi.yml
  format: yaml
  label: VectorShift Pipeline API
  slug: vectorshift-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipeline-api-openapi.yml
- filename: vectorshift-pipelines-api-openapi.yml
  format: yaml
  label: VectorShift Pipelines API
  slug: vectorshift-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipelines-api-openapi.yml
- filename: vectorshift-record-search-api-openapi.yml
  format: yaml
  label: VectorShift Record Search API
  slug: vectorshift-record-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-search-api-openapi.yml
- filename: vectorshift-record-write-jobs-api-openapi.yml
  format: yaml
  label: VectorShift Record Write Jobs API
  slug: vectorshift-record-write-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-write-jobs-api-openapi.yml
- filename: vectorshift-records-api-openapi.yml
  format: yaml
  label: VectorShift Records API
  slug: vectorshift-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-records-api-openapi.yml
- filename: vectorshift-scenarios-api-openapi.yml
  format: yaml
  label: VectorShift Scenarios API
  slug: vectorshift-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-scenarios-api-openapi.yml
- filename: vectorshift-schema-api-openapi.yml
  format: yaml
  label: VectorShift Schema API
  slug: vectorshift-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-schema-api-openapi.yml
- filename: vectorshift-transformation-api-openapi.yml
  format: yaml
  label: VectorShift Transformation API
  slug: vectorshift-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformation-api-openapi.yml
- filename: vectorshift-transformations-api-openapi.yml
  format: yaml
  label: VectorShift Transformations API
  slug: vectorshift-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformations-api-openapi.yml
- filename: vectorshift-users-api-openapi.yml
  format: yaml
  label: VectorShift Users API
  slug: vectorshift-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 32
  safety-critical: 3
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: VectorShift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /chatbot/{id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pipeline/{id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/object-model/facts/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/object-model/actions/batch
operation_count: 81
overview: 'VectorShift exposes 81 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 45 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VectorShift
provider_slug: vectorshift
slug: vectorshift-agentic-access
source_filename: vectorshift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vectorshift-chatbots-openapi.yml, openapi/vectorshift-knowledge-bases-openapi.yml,\n  openapi/vectorshift-object-model-openapi.yml, openapi/vectorshift-pipelines-openapi.yml, openapi/vectorshift-transformations-openapi.yml,\n  openapi/vectorshift-users-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 81\n  by_action_class:\n    acting: 49\n    connected: 32\n  by_consequence:\n    write: 45\n    safety-critical: 3\n    read: 32\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /chatbot/{id}/run\n  method: post\n  operationId: runChatbot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chatbot/{id}/upload\n  method: post\n  operationId: uploadChatbotFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chatbot/{id}/terminate\n  method: post\n  operationId: terminateChatbotRun\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /chatbot\n  method: post\n  operationId: createChatbot\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chatbot\n  method: get\n  operationId: fetchChatbot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chatbots\n  method: get\n  operationId: listChatbots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chatbot/{id}\n  method: delete\n  operationId: deleteChatbot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /knowledge-base\n  method: post\n  operationId: createKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-base\n  method: get\n  operationId: fetchKnowledgeBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-bases\n  method: get\n  operationId: listKnowledgeBases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-base/{id}/documents\n  method: delete\n  operationId: deleteDocumentsFromKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-base/{id}/documents\n  method: get\n  operationId: findDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-base/{id}\n  method: delete\n  operationId: deleteKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-base/{id}/index\n  method: post\n  operationId: indexDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-base/{id}/query\n  method: post\n  operationId: queryKnowledgeBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-base/{id}/delete\n  method: post\n  operationId: deleteDocumentsFromKnowledgeBaseByPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model\n  method: get\n  operationId: get_model_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:actions:run\n    - object_model:facts:read\n\
  \    - object_model:model:read\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model\n  method: post\n  operationId: post_model_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/actions\n  method: get\n  operationId: get_actions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:actions:run\n    - object_model:model:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/actions/batch\n  method: post\n  operationId: post_actions_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - object_model:actions:run\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/actions/{action_id}/run\n  method: post\n  operationId: post_actions_by_action_id_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:actions:run\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/changes\n  method: get\n  operationId: get_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:changes:read\n    - object_model:facts:read\n    - object_model:records:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/changes/cursor\n  method: get\n  operationId: get_changes_cursor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:changes:read\n    - object_model:facts:read\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/changes/query\n  method: post\n  operationId: post_changes_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:changes:read\n    - object_model:facts:read\n    - object_model:records:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/decisions/{decision_id}\n  method: get\n  operationId: get_decisions_by_decision_id\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:actions:run\n    - object_model:model:configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/facts\n  method: get\n  operationId: get_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:facts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/facts\n  method: post\n  operationId: post_facts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/facts/query\n  method: post\n  operationId: post_facts_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - object_model:facts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/facts/withdraw\n  method: post\n  operationId: post_facts_withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - object_model:facts:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/object-model/figures/explain\n  method: post\n  operationId: post_figures_explain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/figures/query\n  method: post\n  operationId: post_figures_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/imports/{import_id}/run\n  method: post\n  operationId: post_imports_by_import_id_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:write\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/object-model/imports/{import_id}/template\n  method: get\n  operationId: get_imports_by_import_id_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:facts:write\n    - object_model:records:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/model\n  method: get\n  operationId: get_model\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:model:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/model/configure\n  method: post\n  operationId: post_model_configure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/object-model/model/diff\n  method: get\n  operationId: get_model_diff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:model:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/model/drafts\n  method: get\n  operationId: get_model_drafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:model:configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/model/drafts\n  method: post\n  operationId: post_model_drafts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/model/drafts/{draft_id}\n\
  \  method: delete\n  operationId: delete_model_drafts_by_draft_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/model/drafts/{draft_id}\n  method: get\n  operationId: get_model_drafts_by_draft_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:model:configure\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/model/drafts/{draft_id}/edit\n  method: post\n  operationId: post_model_drafts_by_draft_id_edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/model/drafts/{draft_id}/publish\n  method: post\n  operationId: post_model_drafts_by_draft_id_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/model/revert\n  method: post\n  operationId: post_model_revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/object-model/model/upgrade\n  method: post\n  operationId: post_model_upgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:model:configure\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/model/versions\n  method: get\n  operationId: get_model_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:model:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/record-search\n  method: post\n  operationId: post_record_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/record-write-jobs\n  method: post\n  operationId: post_record_write_jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/record-write-jobs/{job_id}\n  method: get\n  operationId: get_record_write_jobs_by_job_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/record-write-jobs/{job_id}/cancel\n  method: post\n  operationId: post_record_write_jobs_by_job_id_cancel\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/record-write-jobs/{job_id}/parts\n  method: post\n  operationId: post_record_write_jobs_by_job_id_parts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/record-write-jobs/{job_id}/results\n  method: get\n  operationId: get_record_write_jobs_by_job_id_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:write\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/record-write-jobs/{job_id}/seal\n  method: post\n  operationId: post_record_write_jobs_by_job_id_seal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}\n  method: get\n  operationId: get_records_by_type_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/records/{type_id}\n  method: post\n  operationId: post_records_by_type_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n  \
  \  - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}/query\n  method: post\n  operationId: post_records_by_type_id_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}/{record_id}\n  method: delete\n  operationId: delete_records_by_type_id_by_record_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}/{record_id}\n  method: get\n  operationId: get_records_by_type_id_by_record_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/records/{type_id}/{record_id}\n  method: patch\n  operationId: patch_records_by_type_id_by_record_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}/{record_id}/activity\n  method: get\n  operationId: get_records_by_type_id_by_record_id_activity\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/records/{type_id}/{record_id}/activity/query\n  method: post\n  operationId: post_records_by_type_id_by_record_id_activity_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:records:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/records/{type_id}/{record_id}/evidence\n  method: get\n  operationId: get_records_by_type_id_by_record_id_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/records/{type_id}/{record_id}/related/{relation_id}\n\
  \  method: get\n  operationId: get_records_by_type_id_by_record_id_related_by_relation_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/schema\n  method: get\n  operationId: get_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:actions:run\n    - object_model:facts:read\n    - object_model:model:read\n    - object_model:records:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/worlds\n  method: get\n  operationId: get_worlds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - object_model:facts:read\n    - object_model:model:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-model/worlds/{world_id}\n  method: delete\n\
  \  operationId: delete_worlds_by_world_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-model/worlds/{world_id}\n  method: put\n  operationId: put_worlds_by_world_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - object_model:facts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline/{id}/run\n  method: post\n  operationId: runPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline/{id}/bulk_run\n  method: post\n  operationId: bulkRunPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline/{id}/terminate\n  method: post\n  operationId: terminatePipelineRun\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /pipeline/{id}/pause\n  method: post\n  operationId: pausePipelineRun\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline/{id}/resume\n  method: post\n  operationId: resumePipelineRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline\n  method: post\n  operationId: createPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline\n  method: get\n  operationId: fetchPipeline\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipelines\n  method: get\n  operationId: listPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipeline/{id}\n  method: delete\n  operationId: deletePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transformation\n  method: post\n  operationId: createTransformation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /transformation\n  method: get\n  operationId: fetchTransformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transformations\n  method: get\n  operationId: listTransformations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transformation/{id}\n  method: delete\n  operationId: deleteTransformation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transformation/{id}/run\n  method: post\n  operationId: runTransformation\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: lookupUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vectorshift/agentic-access/vectorshift-agentic-access.yml
summary_line: 81 operations · 49 acting · 3 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- Generative AI
- No-Code
- Pipelines
- Knowledge Bases
- RAG
- Workflow Automation
- Chatbots
---
