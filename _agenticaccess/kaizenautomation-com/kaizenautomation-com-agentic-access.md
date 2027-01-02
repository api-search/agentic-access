---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 5
api_specs:
- filename: kaizenautomation-com-agents-api-openapi.yml
  format: yaml
  label: Kaizen Agents API
  slug: kaizenautomation-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-agents-api-openapi.yml
- filename: kaizenautomation-com-authentication-api-openapi.yml
  format: yaml
  label: Kaizen Authentication API
  slug: kaizenautomation-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-authentication-api-openapi.yml
- filename: kaizenautomation-com-browser-sessions-api-openapi.yml
  format: yaml
  label: Kaizen Browser Sessions API
  slug: kaizenautomation-com-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-browser-sessions-api-openapi.yml
- filename: kaizenautomation-com-executions-api-openapi.yml
  format: yaml
  label: Kaizen Executions API
  slug: kaizenautomation-com-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-executions-api-openapi.yml
- filename: kaizenautomation-com-files-api-openapi.yml
  format: yaml
  label: Kaizen Files API
  slug: kaizenautomation-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-files-api-openapi.yml
- filename: kaizenautomation-com-instructor-api-openapi.yml
  format: yaml
  label: Kaizen Instructor API
  slug: kaizenautomation-com-instructor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-instructor-api-openapi.yml
- filename: kaizenautomation-com-logins-api-openapi.yml
  format: yaml
  label: Kaizen Logins API
  slug: kaizenautomation-com-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-logins-api-openapi.yml
- filename: kaizenautomation-com-webhooks-api-openapi.yml
  format: yaml
  label: Kaizen Webhooks API
  slug: kaizenautomation-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-webhooks-api-openapi.yml
- filename: kaizenautomation-com-workflows-api-openapi.yml
  format: yaml
  label: Kaizen Workflows API
  slug: kaizenautomation-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-workflows-api-openapi.yml
consequence_counts:
  read: 5
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kaizen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Kaizen exposes 24 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaizen
provider_slug: kaizenautomation-com
slug: kaizenautomation-com-agentic-access
source_filename: kaizenautomation-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/kaizenautomation-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 19\n    connected: 5\n  by_consequence:\n    write: 19\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /authentication/submitTwoFactorAuthCode\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authentication/completeLogin\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logins/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logins/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logins/delete\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logins/list\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /logins/getPassword\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /executions/list\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /browsers/getSessionRecording\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /executions/get\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /executions/retry\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /workflows/execute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/executeSync\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/executeBatch\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instructor/executions/runBlock\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/get\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/session/getFileArchiveUrl\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/execute\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/sessions/get\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/sessions/pause\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/session/messages/list\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kaizenautomation-com/agentic-access/kaizenautomation-com-agentic-access.yml
summary_line: 24 operations · 19 acting
tags:
- Healthcare Automation
- Eligibility Verification
- Claim Research
- Credentialing
- Patient Intake
---
