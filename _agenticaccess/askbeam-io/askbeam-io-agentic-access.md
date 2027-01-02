---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 7
api_specs:
- filename: askbeam-io-agents-api-openapi.yml
  format: yaml
  label: Beam Agents API
  slug: askbeam-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-agents-api-openapi.yml
- filename: askbeam-io-chat-api-openapi.yml
  format: yaml
  label: Beam Chat API
  slug: askbeam-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-chat-api-openapi.yml
- filename: askbeam-io-embeddings-api-openapi.yml
  format: yaml
  label: Beam Embeddings API
  slug: askbeam-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-embeddings-api-openapi.yml
- filename: askbeam-io-knowledge-api-openapi.yml
  format: yaml
  label: Beam Knowledge API
  slug: askbeam-io-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-knowledge-api-openapi.yml
- filename: askbeam-io-me-api-openapi.yml
  format: yaml
  label: Beam Me API
  slug: askbeam-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-me-api-openapi.yml
- filename: askbeam-io-skills-api-openapi.yml
  format: yaml
  label: Beam Skills API
  slug: askbeam-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-skills-api-openapi.yml
consequence_counts:
  read: 7
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Beam Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Beam exposes 19 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Beam
provider_slug: askbeam-io
slug: askbeam-io-agentic-access
source_filename: askbeam-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/askbeam-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 7\n    acting: 12\n  by_consequence:\n    read: 7\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: v1_me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: v1_list_agents_v1_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agents\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/agents\n  method: post\n  operationId: v1_create_agent_v1_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agents\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: get\n  operationId: v1_get_agent_v1_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - agents\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/publish\n  method: post\n  operationId: v1_publish_agent_v1_agents__agent_id__publish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agents\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/messages\n  method: post\n  operationId: v1_agent_message_v1_agents__agent_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: post\n  operationId: v1_chat_v1_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: v1_chat_completions_v1_chat_completions_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - chat\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings\n  method: post\n  operationId: v1_embeddings_v1_embeddings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - embeddings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/knowledge/query\n  method: post\n  operationId: v1_knowledge_query_v1_knowledge_query_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - knowledge\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills\n  method: get\n  operationId: v1_list_skills_v1_skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - skills\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills\n  method: post\n  operationId: v1_create_skill_v1_skills_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - skills\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{skill_id}\n  method: get\n  operationId: v1_get_skill_v1_skills__skill_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - skills\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/{skill_id}\n\
  \  method: patch\n  operationId: v1_update_skill_v1_skills__skill_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - skills\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{skill_id}\n  method: delete\n  operationId: v1_delete_skill_v1_skills__skill_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - skills\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{skill_id}/files\n  method: get\n  operationId: v1_get_skill_file_v1_skills__skill_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - skills\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/{skill_id}/versions\n  method: get\n  operationId: v1_list_skill_versions_v1_skills__skill_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - skills\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/{skill_id}/versions/{version_id}/restore\n  method: post\n  operationId: v1_restore_skill_version_v1_skills__skill_id__versions__version_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - skills\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/import\n  method: post\n  operationId: v1_import_skill_v1_skills_import_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    scope:\n    - skills\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/askbeam-io/agentic-access/askbeam-io-agentic-access.yml
summary_line: 19 operations · 12 acting
tags:
- Artificial Intelligence
- AI Agents
- Chat
- Knowledge Management
- MCP
- Workflows
- Embeddings
- Enterprise Search
---
