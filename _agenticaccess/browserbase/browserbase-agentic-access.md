---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 38
api_specs:
- filename: browserbase-extensions-api-openapi.yml
  format: yaml
  label: Browserbase Extensions API
  slug: browserbase-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-extensions-api-openapi.yml
- filename: browserbase-projects-api-openapi.yml
  format: yaml
  label: Browserbase Projects API
  slug: browserbase-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-projects-api-openapi.yml
- filename: browserbase-sessions-api-openapi.yml
  format: yaml
  label: Browserbase Sessions API
  slug: browserbase-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-sessions-api-openapi.yml
- filename: browserbase-agents-api-openapi.yml
  format: yaml
  label: Browserbase Agents API
  slug: browserbase-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-agents-api-openapi.yml
- filename: browserbase-certificates-api-openapi.yml
  format: yaml
  label: Browserbase Certificates API
  slug: browserbase-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-certificates-api-openapi.yml
- filename: browserbase-downloads-api-openapi.yml
  format: yaml
  label: Browserbase Downloads API
  slug: browserbase-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-downloads-api-openapi.yml
- filename: browserbase-fetch-api-openapi.yml
  format: yaml
  label: Browserbase Fetch API
  slug: browserbase-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-fetch-api-openapi.yml
- filename: browserbase-functions-api-openapi.yml
  format: yaml
  label: Browserbase Functions API
  slug: browserbase-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-functions-api-openapi.yml
- filename: browserbase-search-api-openapi.yml
  format: yaml
  label: Browserbase Search API
  slug: browserbase-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-search-api-openapi.yml
- filename: browserbase-secrets-api-openapi.yml
  format: yaml
  label: Browserbase Secrets API
  slug: browserbase-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-secrets-api-openapi.yml
- filename: browserbase-webhooks-api-openapi.yml
  format: yaml
  label: Browserbase Webhooks API
  slug: browserbase-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-webhooks-api-openapi.yml
- filename: browserbase-contexts-api-openapi.yml
  format: yaml
  label: Browserbase Contexts API
  slug: browserbase-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-contexts-api-openapi.yml
- filename: browserbase-labels-api-openapi.yml
  format: yaml
  label: Browserbase Labels API
  slug: browserbase-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-labels-api-openapi.yml
- filename: browserbase-navigation-policies-api-openapi.yml
  format: yaml
  label: Browserbase Navigation Policies API
  slug: browserbase-navigation-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserbase/openapi/browserbase-navigation-policies-api-openapi.yml
consequence_counts:
  read: 38
  safety-critical: 1
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Browserbase Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/runs/{runId}/stop
operation_count: 66
overview: 'Browserbase exposes 66 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 27 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Browserbase
provider_slug: browserbase
slug: browserbase-agentic-access
source_filename: browserbase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/browserbase-agents-api-openapi.yml, openapi/browserbase-certificates-api-openapi.yml,\n  openapi/browserbase-contexts-api-openapi.yml, openapi/browserbase-downloads-api-openapi.yml,\n  openapi/browserbase-extensions-api-openapi.yml, openapi/browserbase-fetch-api-openapi.yml,\n  openapi/browserbase-functions-api-openapi.yml, openapi/browserbase-projects-api-openapi.yml,\n  openapi/browserbase-search-api-openapi.yml, openapi/browserbase-secrets-api-openapi.yml, openapi/browserbase-sessions-api-openapi.yml,\n  openapi/browserbase-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    acting: 28\n    connected: 38\n  by_consequence:\n    write:\
  \ 27\n    read: 38\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/agents\n  method: post\n  operationId: Agents_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: get\n  operationId: Agents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/runs\n  method: post\n  operationId: AgentRuns_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/agents/runs\n  method: get\n  operationId: AgentRuns_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/runs/{runId}\n  method: get\n  operationId: AgentRuns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/runs/{runId}/messages\n  method: get\n  operationId: AgentRuns_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/runs/{runId}/resume\n  method: post\n  operationId: AgentRuns_resume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v1/agents/runs/{runId}/stop\n  method: post\n  operationId: AgentRuns_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/{agentId}\n  method: get\n  operationId: Agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}\n  method: patch\n  operationId: Agents_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/agents/{agentId}\n  method: delete\n  operationId: Agents_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/certificates\n  method: post\n  operationId: Certificates_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/certificates\n  method: get\n  operationId: Certificates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certificates/{id}\n  method: get\n  operationId:\
  \ Certificates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/certificates/{id}\n  method: delete\n  operationId: Certificates_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contexts\n  method: post\n  operationId: Contexts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contexts/{id}\n  method: get\n  operationId: Contexts_get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contexts/{id}\n  method: delete\n  operationId: Contexts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/downloads\n  method: get\n  operationId: Downloads_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/downloads/{id}\n  method: get\n  operationId: Downloads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/downloads/{id}\n  method: delete\n  operationId: Downloads_delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extensions\n  method: post\n  operationId: Extensions_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extensions/{id}\n  method: get\n  operationId: Extensions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extensions/{id}\n  method: delete\n  operationId: Extensions_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fetch\n  method: post\n  operationId: Fetch_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions\n  method: get\n  operationId: Functions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/builds\n  method: get\n  operationId: FunctionBuilds_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/builds/{id}\n  method: get\n\
  \  operationId: FunctionBuilds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/builds/{id}/logs\n  method: get\n  operationId: FunctionBuilds_getLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/invocations/{id}\n  method: get\n  operationId: Invocations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/invocations/{id}/logs\n  method: get\n  operationId: Invocations_getLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/versions/{id}\n  method: get\n  operationId: FunctionVersions_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/versions/{id}/invocations\n  method: get\n  operationId: FunctionVersions_listInvocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{id}\n  method: get\n  operationId: Functions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{id}/invoke\n  method: post\n  operationId: Functions_invoke\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{id}/secrets\n\
  \  method: get\n  operationId: Functions_listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/functions/{id}/secrets\n  method: post\n  operationId: Functions_attachSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{id}/secrets/{secretId}\n  method: delete\n  operationId: Functions_detachSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/functions/{id}/versions\n  method: get\n\
  \  operationId: Functions_listVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: Projects_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: get\n  operationId: Projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/usage\n  method: get\n  operationId: Projects_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: Search_web\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets\n  method: get\n  operationId: Secrets_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets\n  method: post\n  operationId: Secrets_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/keypair\n  method: get\n  operationId: Secrets_getKeypair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets/{id}\n  method: get\n  operationId: Secrets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets/{id}\n  method: delete\n  operationId: Secrets_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/{id}\n  method: patch\n  operationId: Secrets_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions\n  method: get\n  operationId: Sessions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: post\n\
  \  operationId: Sessions_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}\n  method: get\n  operationId: Sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}\n  method: post\n  operationId: Sessions_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}/debug\n  method: get\n  operationId: Sessions_getDebug\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/logs\n  method: get\n  operationId: Sessions_getLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/recording/downloads\n  method: post\n  operationId: Sessions_createRecordingDownloads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}/recording/downloads\n  method: get\n  operationId: Sessions_listRecordingDownloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/replays\n\
  \  method: get\n  operationId: Sessions_getReplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/replays/{pageId}\n  method: get\n  operationId: Sessions_getReplayPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}/uploads\n  method: post\n  operationId: Sessions_uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: Webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: Webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: get\n  operationId: Webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: Webhooks_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: Webhooks_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/secret\n  method: post\n  operationId: Webhooks_rotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/browserbase/agentic-access/browserbase-agentic-access.yml
summary_line: 66 operations · 28 acting · 1 human-in-the-loop
tags:
- Browser Automation
- Browser Infrastructure
- AI Agents
- Web Scraping
- Stagehand
- Playwright
- Puppeteer
- Web Search
- Web Fetch
- Model Gateway
- MCP
- Session Recording
- Agent Identity
---
