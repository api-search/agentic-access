---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 11
api_specs:
- filename: geniusdecision-app-agents-api-openapi.yml
  format: yaml
  label: Genius Decision App Agents API
  slug: geniusdecision-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-agents-api-openapi.yml
- filename: geniusdecision-app-cases-api-openapi.yml
  format: yaml
  label: Genius Decision App Cases API
  slug: geniusdecision-app-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-cases-api-openapi.yml
- filename: geniusdecision-app-choice-api-openapi.yml
  format: yaml
  label: Genius Decision App Choice API
  slug: geniusdecision-app-choice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-choice-api-openapi.yml
- filename: geniusdecision-app-config-api-openapi.yml
  format: yaml
  label: Genius Decision App Config API
  slug: geniusdecision-app-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-config-api-openapi.yml
- filename: geniusdecision-app-examples-api-openapi.yml
  format: yaml
  label: Genius Decision App Examples API
  slug: geniusdecision-app-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-examples-api-openapi.yml
- filename: geniusdecision-app-health-api-openapi.yml
  format: yaml
  label: Genius Decision App Health API
  slug: geniusdecision-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-health-api-openapi.yml
- filename: geniusdecision-app-jobs-api-openapi.yml
  format: yaml
  label: Genius Decision App Jobs API
  slug: geniusdecision-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-jobs-api-openapi.yml
- filename: geniusdecision-app-me-api-openapi.yml
  format: yaml
  label: Genius Decision App Me API
  slug: geniusdecision-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-me-api-openapi.yml
- filename: geniusdecision-app-missions-api-openapi.yml
  format: yaml
  label: Genius Decision App Missions API
  slug: geniusdecision-app-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniusdecision-app/openapi/geniusdecision-app-missions-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Genius Decision App Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/agents/token
operation_count: 22
overview: 'Genius Decision App exposes 22 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 10 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Genius Decision App
provider_slug: geniusdecision-app
slug: geniusdecision-app-agentic-access
source_filename: geniusdecision-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/geniusdecision-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 11\n    acting: 11\n  by_consequence:\n    read: 11\n    write: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/config\n  method: get\n  operationId: getGeniusConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getGeniusHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/examples/{name}\n  method: get\n  operationId: getGeniusExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: get\n  operationId: checkGeniusConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases\n  method: get\n  operationId: listGeniusCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases\n  method: post\n  operationId: createGeniusCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/cases/{case_id}\n  method: get\n  operationId: readGeniusCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{case_id}\n  method: patch\n  operationId: reviseGeniusCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{case_id}\n  method: delete\n  operationId: deleteGeniusCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{case_id}/run\n  method: post\n  operationId:\
  \ runGeniusCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}\n  method: get\n  operationId: readGeniusJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelGeniusJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}/artifacts\n  method: get\n  operationId: downloadGeniusArtifacts\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/manifest.json\n  method: get\n  operationId: discoverDirectAgentAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/register\n  method: post\n  operationId: registerGeniusAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/demo\n  method: post\n  operationId: tryGeniusDemo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/agents/me\n  method: get\n  operationId: inspectGeniusAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/me\n  method: delete\n  operationId: deleteGeniusAgentSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/token\n  method: post\n  operationId: rotateGeniusAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/agents/token\n  method: delete\n  operationId: revokeGeniusAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/choice/review\n  method: post\n  operationId: prepareDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/missions/regulation\n  method: get\n  operationId: mission_regulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geniusdecision-app/agentic-access/geniusdecision-app-agentic-access.yml
summary_line: 22 operations · 11 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Decision-Making
- Sustainability
- Platform
---
