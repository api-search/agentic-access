---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 26
api_specs:
- filename: lumeta-ai-account-api-openapi.yml
  format: yaml
  label: Lumeta AI Account API
  slug: lumeta-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-account-api-openapi.yml
- filename: lumeta-ai-estimate-api-openapi.yml
  format: yaml
  label: Lumeta AI Estimate API
  slug: lumeta-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-estimate-api-openapi.yml
- filename: lumeta-ai-files-api-openapi.yml
  format: yaml
  label: Lumeta AI Files API
  slug: lumeta-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-files-api-openapi.yml
- filename: lumeta-ai-generations-api-openapi.yml
  format: yaml
  label: Lumeta AI Generations API
  slug: lumeta-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-generations-api-openapi.yml
- filename: lumeta-ai-lumeta-api-api-openapi.yml
  format: yaml
  label: Lumeta AI Lumeta API
  slug: lumeta-ai-lumeta-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-lumeta-api-api-openapi.yml
- filename: lumeta-ai-models-api-openapi.yml
  format: yaml
  label: Lumeta AI Models API
  slug: lumeta-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-models-api-openapi.yml
- filename: lumeta-ai-openapi-json-api-openapi.yml
  format: yaml
  label: Lumeta AI Openapi.json API
  slug: lumeta-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-openapi-json-api-openapi.yml
- filename: lumeta-ai-projects-api-openapi.yml
  format: yaml
  label: Lumeta AI Projects API
  slug: lumeta-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-projects-api-openapi.yml
- filename: lumeta-ai-shelves-api-openapi.yml
  format: yaml
  label: Lumeta AI Shelves API
  slug: lumeta-ai-shelves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-shelves-api-openapi.yml
- filename: lumeta-ai-teams-api-openapi.yml
  format: yaml
  label: Lumeta AI Teams API
  slug: lumeta-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-teams-api-openapi.yml
- filename: lumeta-ai-voices-api-openapi.yml
  format: yaml
  label: Lumeta AI Voices API
  slug: lumeta-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-voices-api-openapi.yml
- filename: lumeta-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Lumeta AI Webhook Endpoints API
  slug: lumeta-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-webhook-endpoints-api-openapi.yml
- filename: lumeta-ai-well-known-api-openapi.yml
  format: yaml
  label: Lumeta AI .well Known API
  slug: lumeta-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 3
  read: 26
  safety-critical: 2
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Lumeta AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/generations/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/teams/{team}/invites/{invite}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/teams/{team}/invites
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/teams/{team}/requests/{request}/answer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook-endpoints/{id}/test
operation_count: 56
overview: 'Lumeta AI exposes 56 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 25 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lumeta AI
provider_slug: lumeta-ai
slug: lumeta-ai-agentic-access
source_filename: lumeta-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/lumeta-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 26\n    acting: 30\n  by_consequence:\n    read: 26\n    write: 25\n    safety-critical: 2\n    physical: 3\n  human_in_the_loop_required: 2\noperations:\n- path: /\n  method: get\n  operationId: root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n\
  \  method: get\n  operationId: protected_resource_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: models_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model}\n  method: get\n  operationId: model_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model}/schema\n  method: get\n  operationId: model_schema\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate\n  method: post\n  operationId: estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations\n  method: post\n  operationId: generations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generations\n  method: get\n  operationId: generations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/generations/{id}\n  method: get\n  operationId: generation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{id}/cancel\n  method: post\n  operationId: generation_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/generations/{id}/finalize\n  method: post\n  operationId: generation_finalize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: post\n  operationId: files_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: get\n  operationId: files_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/import\n  method: post\n  operationId: files_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{id}\n  method: get\n  operationId: file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shelves\n  method: get\n  operationId: shelves_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shelves/{project}/items\n  method: get\n  operationId: shelf_items_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shelves/{project}/items\n  method: post\n  operationId: shelf_item_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shelves/{project}/items/{id}\n  method: patch\n  operationId: shelf_item_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shelves/{project}/items/{id}\n  method: delete\n  operationId: shelf_item_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n\
  \  operationId: projects_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: projects_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}\n  method: get\n  operationId: project_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}\n  method: patch\n  operationId: project_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}\n  method: delete\n  operationId: project_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/folders\n  method: get\n  operationId: project_folders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/folders\n  method: post\n  operationId: project_folder_create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/folders/{folder}\n  method: patch\n  operationId: project_folder_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/folders/{folder}\n  method: delete\n  operationId: project_folder_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/members\n  method: post\n  operationId: project_member_add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/members/{user}\n  method: patch\n  operationId: project_member_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/members/{user}\n  method: delete\n  operationId: project_member_remove\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/sharing\n  method: patch\n  operationId: project_sharing_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams\n  method: get\n  operationId: teams_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team}\n  method: get\n  operationId: team_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team}\n  method: patch\n  operationId: team_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/invites\n  method: post\n  operationId: team_invite_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/invites/{invite}\n  method: delete\n  operationId:\
  \ team_invite_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/teams/{team}/members/{user}\n  method: patch\n  operationId: team_member_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/members/{user}\n  method: delete\n  operationId: team_member_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/requests\n  method: get\n  operationId: team_requests_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team}/requests\n  method: post\n  operationId: team_request_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/requests/{request}/answer\n  method: post\n  operationId: team_request_answer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n  \
  \  scope:\n    - share\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{team}/activity\n  method: get\n  operationId: team_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team}/log\n  method: get\n  operationId: team_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/folders/{folder}/generations\n  method: post\n  operationId: project_folder_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices\n  method: get\n  operationId: voices_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: get\n  operationId: webhook_endpoints_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: post\n  operationId: webhook_endpoint_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{id}\n  method: get\n  operationId: webhook_endpoint_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints/{id}\n  method: patch\n  operationId: webhook_endpoint_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{id}\n  method: delete\n  operationId: webhook_endpoint_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{id}/test\n  method: post\n  operationId: webhook_endpoint_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - library\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lumeta-ai/agentic-access/lumeta-ai-agentic-access.yml
summary_line: 56 operations · 30 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Generative AI
- Image
- Video
- Audio
- Platform
---
