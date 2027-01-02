---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: ai21-labs-asyncapi.yml
  format: yaml
  label: AI21 Jamba Chat Completions API
  slug: chat-completions
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/ai21-labs/refs/heads/main/asyncapi/ai21-labs-asyncapi.yml
- filename: ai21-labs-library-api-openapi.yml
  format: yaml
  label: AI21 Labs Library API
  slug: ai21-labs-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-api-openapi.yml
- filename: ai21-labs-maestro-api-openapi.yml
  format: yaml
  label: AI21 Labs Maestro API
  slug: ai21-labs-maestro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-maestro-api-openapi.yml
- filename: ai21-labs-gateway-api-openapi.yml
  format: yaml
  label: AI21 Labs Gateway API
  slug: ai21-labs-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-gateway-api-openapi.yml
- filename: ai21-labs-harness-api-openapi.yml
  format: yaml
  label: AI21 Labs Harness API
  slug: ai21-labs-harness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-harness-api-openapi.yml
- filename: ai21-labs-jamba-complete-api-openapi.yml
  format: yaml
  label: AI21 Labs Jamba Complete API
  slug: ai21-labs-jamba-complete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-jamba-complete-api-openapi.yml
- filename: ai21-labs-library-management-api-openapi.yml
  format: yaml
  label: AI21 Labs Library management API
  slug: ai21-labs-library-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-management-api-openapi.yml
- filename: ai21-labs-rag-engine-api-openapi.yml
  format: yaml
  label: AI21 Labs RAG Engine API
  slug: ai21-labs-rag-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-rag-engine-api-openapi.yml
- filename: ai21-labs-secrets-api-openapi.yml
  format: yaml
  label: AI21 Labs Secrets API
  slug: ai21-labs-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-secrets-api-openapi.yml
- filename: ai21-labs-solutions-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions API
  slug: ai21-labs-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-api-openapi.yml
- filename: ai21-labs-solutions-preview-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions Preview API
  slug: ai21-labs-solutions-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-preview-api-openapi.yml
- filename: ai21-labs-studio-api-openapi.yml
  format: yaml
  label: AI21 Labs Studio API
  slug: ai21-labs-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-studio-api-openapi.yml
- filename: ai21-labs-tokenwise-api-openapi.yml
  format: yaml
  label: AI21 Labs Tokenwise API
  slug: ai21-labs-tokenwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-tokenwise-api-openapi.yml
- filename: ai21-labs-website-connector-api-openapi.yml
  format: yaml
  label: AI21 Labs Website Connector API
  slug: ai21-labs-website-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-website-connector-api-openapi.yml
- filename: ai21-labs-chat-completions-api-openapi.yml
  format: yaml
  label: AI21 Labs Chat Completions API
  slug: ai21-labs-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-chat-completions-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AI21 Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'AI21 Labs exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI21 Labs
provider_slug: ai21-labs
slug: ai21-labs-agentic-access
source_filename: ai21-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/ai21-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /studio/v1/chat/completions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/v1/maestro/runs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/v1/maestro/runs/{run_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/v1/library/files\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/v1/library/files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ai21-labs/agentic-access/ai21-labs-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Artificial Intelligence
- Foundation Models
- LLM
- Jamba
- Mamba
- RAG
- Agents
- Maestro
- Inference
- Enterprise AI
- Fine-Tuning
---
