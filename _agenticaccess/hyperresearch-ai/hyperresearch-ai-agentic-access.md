---
acting_count: 100
action_class_counts:
  acting: 100
  connected: 83
api_specs:
- filename: hyperresearch-ai-account-api-openapi.yml
  format: yaml
  label: Hyperresearch Account API
  slug: hyperresearch-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-account-api-openapi.yml
- filename: hyperresearch-ai-agent-connections-api-openapi.yml
  format: yaml
  label: Hyperresearch agent connections API
  slug: hyperresearch-ai-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-agent-connections-api-openapi.yml
- filename: hyperresearch-ai-answers-api-openapi.yml
  format: yaml
  label: Hyperresearch Answers API
  slug: hyperresearch-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-answers-api-openapi.yml
- filename: hyperresearch-ai-auth-api-openapi.yml
  format: yaml
  label: Hyperresearch Auth API
  slug: hyperresearch-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-auth-api-openapi.yml
- filename: hyperresearch-ai-billing-api-openapi.yml
  format: yaml
  label: Hyperresearch Billing API
  slug: hyperresearch-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-billing-api-openapi.yml
- filename: hyperresearch-ai-demo-api-openapi.yml
  format: yaml
  label: Hyperresearch Demo API
  slug: hyperresearch-ai-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-demo-api-openapi.yml
- filename: hyperresearch-ai-keys-api-openapi.yml
  format: yaml
  label: Hyperresearch Keys API
  slug: hyperresearch-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-keys-api-openapi.yml
- filename: hyperresearch-ai-meta-api-openapi.yml
  format: yaml
  label: Hyperresearch Meta API
  slug: hyperresearch-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-meta-api-openapi.yml
- filename: hyperresearch-ai-projects-api-openapi.yml
  format: yaml
  label: Hyperresearch Projects API
  slug: hyperresearch-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-projects-api-openapi.yml
- filename: hyperresearch-ai-runs-api-openapi.yml
  format: yaml
  label: Hyperresearch Runs API
  slug: hyperresearch-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-runs-api-openapi.yml
- filename: hyperresearch-ai-scholar-api-openapi.yml
  format: yaml
  label: Hyperresearch Scholar API
  slug: hyperresearch-ai-scholar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-scholar-api-openapi.yml
- filename: hyperresearch-ai-usage-api-openapi.yml
  format: yaml
  label: Hyperresearch Usage API
  slug: hyperresearch-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-usage-api-openapi.yml
- filename: hyperresearch-ai-vault-api-openapi.yml
  format: yaml
  label: Hyperresearch Vault API
  slug: hyperresearch-ai-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-vault-api-openapi.yml
- filename: hyperresearch-ai-verify-api-openapi.yml
  format: yaml
  label: Hyperresearch Verify API
  slug: hyperresearch-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-verify-api-openapi.yml
- filename: hyperresearch-ai-webhooks-api-openapi.yml
  format: yaml
  label: Hyperresearch Webhooks API
  slug: hyperresearch-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-webhooks-api-openapi.yml
- filename: hyperresearch-ai-workspaces-api-openapi.yml
  format: yaml
  label: Hyperresearch Workspaces API
  slug: hyperresearch-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperresearch-ai/openapi/hyperresearch-ai-workspaces-api-openapi.yml
consequence_counts:
  physical: 6
  read: 83
  safety-critical: 8
  write: 86
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Hyperresearch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/agent-connections/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/runs/{id}/resume-finish
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/runs/{id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/verify/{id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{id}/members/invitations/{invitationId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{id}/members/{userId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/notices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/notices/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/runs/{id}/rebill
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/auth/billing/setup-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/setup-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/test
operation_count: 183
overview: 'Hyperresearch exposes 183 API operations that an AI agent could call, of which 100 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 83 read, 86 write, 6 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hyperresearch
provider_slug: hyperresearch-ai
slug: hyperresearch-ai-agentic-access
source_filename: hyperresearch-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/hyperresearch-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 183\n  by_action_class:\n    connected: 83\n    acting: 100\n  by_consequence:\n    read: 83\n    write: 86\n    safety-critical: 8\n    physical: 6\n  human_in_the_loop_required: 8\noperations:\n- path: /v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/health/deep\n  method: get\n  operationId: getDeepHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tiers\n  method: get\n  operationId: listTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dev/bootstrap\n  method: post\n  operationId: devBootstrap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs\n  method: post\n  operationId: createRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/clarify\n  method: post\n  operationId: answerRunClarification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/runs/{id}\n  method: patch\n  operationId: updateRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/result\n  method: get\n  operationId: getRunResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/artifacts/{name}\n  method: get\n  operationId: getRunArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts/download\n  method: get\n  operationId: downloadArtifact\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/pause\n  method: post\n  operationId: pauseRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/resume\n  method: post\n  operationId: resumeRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/abort\n  method: post\n  operationId: abortRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/rerun-from\n  method: post\n  operationId: rerunFrom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/resume-finish\n  method: post\n  operationId: resumeRunFinish\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/runs/{id}/events\n  method: get\n  operationId: streamRunEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assess\n  method: post\n  operationId: assessQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assess/flow\n  method: post\n  operationId: assessFlowStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/runs/{id}/result.pdf\n  method: get\n  operationId: getRunResultPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/reader\n  method: get\n  operationId: getRunReader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/sources/{n}/saved\n  method: get\n  operationId: getRunSourceSavedCopy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/export/saved\n  method: get\n  operationId: listRunExportSavedCopies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/ask\n  method: post\n  operationId: askRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/ask/web\n  method: post\n  operationId: askRunWeb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - answers:ask\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/share\n  method: post\n  operationId: createRunShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/share\n  method: delete\n  operationId: revokeRunShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/shared/{token}\n  method: get\n  operationId: getSharedRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shared/{token}/export\n  method: get\n  operationId: getSharedRunExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shared/{token}/unlock\n  method: post\n\
  \  operationId: unlockSharedRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shared/{token}/ask\n  method: post\n  operationId: askSharedRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/feedback\n  method: get\n  operationId: getReportFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{id}/feedback\n  method: patch\n  operationId: saveReportFeedback\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{id}/community\n  method: get\n  operationId: getRunCommunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createApiKey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: patch\n  operationId: updateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{id}/deletion-writers\n  method: get\n  operationId: listWorkspaceDeletionWriters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{id}/deletion-writers/reconcile\n  method: post\n  operationId: reconcileWorkspaceDeletionWriters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: post\n  operationId: createWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/robots-modes\n  method: get\n  operationId: listRobotsModes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{id}\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{id}\n  method: patch\n  operationId: updateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{id}\n  method: delete\n  operationId: deleteWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/workspaces/{id}/members\n  method: get\n  operationId: listWorkspaceMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{id}/members\n  method: post\n  operationId: addWorkspaceMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{id}/members/{userId}\n  method: patch\n  operationId: updateWorkspaceMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{id}/members/{userId}\n  method: delete\n  operationId: removeWorkspaceMember\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{id}/members/invitations\n  method: post\n  operationId: createWorkspaceInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{id}/members/invitations\n  method:\
  \ get\n  operationId: listWorkspaceInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{id}/members/invitations/{invitationId}\n  method: delete\n  operationId: revokeWorkspaceInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/invitations/accept\n  method: post\n  operationId: acceptWorkspaceInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - runs:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{id}/audit\n  method: get\n  operationId: listWorkspaceAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/health/providers\n  method: get\n  operationId: adminGetProviderHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/backfills/run-counters\n  method: post\n  operationId: adminBackfillRunCounters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/admin/backfills/note-titles\n  method: post\n  operationId: adminBackfillNoteTitles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/backfills/run-usage\n  method: post\n  operationId: adminBackfillRunUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/accounts/{id}\n  method: patch\n  operationId: adminUpdateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/accounts/{id}/unsuspend\n  method: post\n  operationId: adminUnsuspendAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/health/spend\n  method: get\n  operationId: adminGetSpendHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/health\n  method: get\n  operationId: adminGetHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/health/alerts\n  method: get\n  operationId: adminGetHealthAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/alerts/recent\n  method: get\n  operationId: adminListRecentAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/billing/unsynced\n  method: get\n  operationId: adminListUnsyncedUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/billing/summary\n  method: get\n  operationId: adminGetBillingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/billing/redrive\n  method: post\n  operationId: adminRedriveBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/runs/{id}/events\n  method: get\n  operationId: adminListRunEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/runs/{id}\n  method: get\n  operationId: adminGetRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/admin/runs/{id}/cost\n  method: get\n  operationId: adminGetRunCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/runs/{id}/flags\n  method: post\n  operationId: adminSetRunFlags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/runs/{id}/rebill\n  method: post\n  operationId: adminRebillRun\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/runs\n  method: get\n  operationId: adminListRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/runs/{id}/platform-rerun\n  method: post\n  operationId: adminPlatformRerun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/config\n  method: get\n  operationId: getDemoConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/verify\n  method: post\n  operationId: createDemoVerification\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/verify/{id}\n  method: get\n  operationId: getDemoVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/verify/{id}/result\n  method: get\n  operationId: getDemoVerificationResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/attribution\n  method: post\n  operationId: recordAttribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ads/conversions.csv\n  method: get\n  operationId: exportAdsConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads/data-manager/conversions.csv\n  method: get\n  operationId: exportAdsDataManagerConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/attribution/stats\n  method: get\n  operationId: adminGetAttributionStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/events\n  method: get\n  operationId: listWebhookEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - runs:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/test\n  method:\
  \ post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/vault/fetch\n  method: post\n  operationId: fetchIntoVault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/status\n  method: get\n  operationId: getVaultStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/notes\n  method: get\n  operationId: listVaultNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/notes\n  method: post\n  operationId: createVaultNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - vault:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/notes/batch\n  method: post\n  operationId: readVaultNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - vault:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/notes/{id}\n  method: get\n  operationId: getVaultNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/notes/{id}\n  method: patch\n  operationId: updateVaultNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - vault:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/notes/{id}\n  method: delete\n  operationId: deleteVaultNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - vault:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/search\n  method: get\n  operationId: searchVault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/notes/{id}/backlinks\n  method: get\n  operationId: listVaultNoteBacklinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vault:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (55 KB total) ---\n# Full source: https://artifacts.apis.io/hyperresearch-ai/agentic-access/hyperresearch-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/hyperresearch-ai/agentic-access/hyperresearch-ai-agentic-access.yml
summary_line: 183 operations · 100 acting · 8 human-in-the-loop
tags:
- Artificial Intelligence
- Search
- Research
- Data
---
