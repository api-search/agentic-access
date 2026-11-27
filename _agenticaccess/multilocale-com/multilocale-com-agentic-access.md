---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: multilocale-com-phrases-api-openapi.yml
  format: yaml
  label: MultiLocale Phrases API
  slug: multilocale-com-phrases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multilocale-com/openapi/multilocale-com-phrases-api-openapi.yml
- filename: multilocale-com-projects-api-openapi.yml
  format: yaml
  label: MultiLocale Projects API
  slug: multilocale-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multilocale-com/openapi/multilocale-com-projects-api-openapi.yml
- filename: multilocale-com-sandbox-api-openapi.yml
  format: yaml
  label: MultiLocale Sandbox API
  slug: multilocale-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multilocale-com/openapi/multilocale-com-sandbox-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MultiLocale Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'MultiLocale exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MultiLocale
provider_slug: multilocale-com
slug: multilocale-com-agentic-access
source_filename: multilocale-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/multilocale-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/phrases/{phraseId}\n  method: get\n  operationId: getPhrasesByPhraseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - phrases:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/phrases/{phraseId}\n  method: put\n  operationId: putPhrasesByPhraseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ phrases:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/phrases\n  method: get\n  operationId: getPhrases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - phrases:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/phrases\n  method: post\n  operationId: postPhrases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - phrases:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/phrases\n  method: delete\n  operationId: deletePhrases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - phrases:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/phrases/batch\n  method: post\n  operationId: batchUpsertPhrases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - phrases:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: postProjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectId}\n  method: get\n  operationId: getProjectsByProjectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{projectId}\n  method: put\n  operationId: putProjectsByProjectId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{projectName}\n  method: get\n  operationId: getProjectsByProjectName\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox/phrases\n  method: get\n  operationId: getSandboxPhrases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox/translationjobs\n  method: post\n  operationId: postSandboxTranslationjobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/translationjobs/{jobId}\n  method: get\n  operationId: getSandboxTranslationjobsByJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/multilocale-com/agentic-access/multilocale-com-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Localization
- Translation
- Developer Tools
- Software-as-a-Service
---
