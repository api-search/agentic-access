---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 23
api_specs:
- filename: sinatra-dev-access-api-openapi.yml
  format: yaml
  label: Sinatra Access API
  slug: sinatra-dev-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-access-api-openapi.yml
- filename: sinatra-dev-billing-api-openapi.yml
  format: yaml
  label: Sinatra Billing API
  slug: sinatra-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-billing-api-openapi.yml
- filename: sinatra-dev-connectors-api-openapi.yml
  format: yaml
  label: Sinatra Connectors API
  slug: sinatra-dev-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-connectors-api-openapi.yml
- filename: sinatra-dev-integrations-api-openapi.yml
  format: yaml
  label: Sinatra Integrations API
  slug: sinatra-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-integrations-api-openapi.yml
- filename: sinatra-dev-me-api-openapi.yml
  format: yaml
  label: Sinatra Me API
  slug: sinatra-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-me-api-openapi.yml
- filename: sinatra-dev-messages-api-openapi.yml
  format: yaml
  label: Sinatra Messages API
  slug: sinatra-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-messages-api-openapi.yml
- filename: sinatra-dev-models-api-openapi.yml
  format: yaml
  label: Sinatra Models API
  slug: sinatra-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-models-api-openapi.yml
- filename: sinatra-dev-repositories-api-openapi.yml
  format: yaml
  label: Sinatra Repositories API
  slug: sinatra-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-repositories-api-openapi.yml
- filename: sinatra-dev-subscriptions-api-openapi.yml
  format: yaml
  label: Sinatra Subscriptions API
  slug: sinatra-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-subscriptions-api-openapi.yml
- filename: sinatra-dev-tasks-api-openapi.yml
  format: yaml
  label: Sinatra Tasks API
  slug: sinatra-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tasks-api-openapi.yml
- filename: sinatra-dev-tickets-api-openapi.yml
  format: yaml
  label: Sinatra Tickets API
  slug: sinatra-dev-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tickets-api-openapi.yml
- filename: sinatra-dev-workspaces-api-openapi.yml
  format: yaml
  label: Sinatra Workspaces API
  slug: sinatra-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-workspaces-api-openapi.yml
consequence_counts:
  physical: 3
  read: 23
  safety-critical: 7
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Sinatra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{workspaceId}/invites/{inviteId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/workspaces/{workspaceId}/repos/{repoId}/config-preflight
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/workspaces/{workspaceId}/repos/{repoId}/review-external-prs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/workspaces/{workspaceId}/repos/{repoId}/user-override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/workspaces/{workspaceId}/repos/{repoId}/user-override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/workspaces/{workspaceId}/tasks/{taskId}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/workspaces/{workspaceId}/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/workspaces/{workspaceId}/memberships/{membershipId}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/workspaces/{workspaceId}/tasks/{taskId}/messages
operation_count: 62
overview: 'Sinatra exposes 62 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 29 write, 3 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sinatra
provider_slug: sinatra-dev
slug: sinatra-dev-agentic-access
source_filename: sinatra-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sinatra-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    connected: 23\n    acting: 39\n  by_consequence:\n    read: 23\n    safety-critical: 7\n    write: 29\n    physical: 3\n  human_in_the_loop_required: 7\noperations:\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/sinatrarc\n  method: get\n  operationId: repos.getConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/config-preflight\n  method: post\n  operationId: repos.preflight\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/user-override\n  method: put\n  operationId: repos.setOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/user-override\n  method: delete\n  operationId: repos.clearOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n     \
  \ purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/secrets\n  method: get\n  operationId: repos.listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/secrets/{name}\n  method: put\n  operationId: repos.putSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/secrets/{name}\n  method: patch\n  operationId: repos.patchSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/secrets/{name}\n  method: delete\n  operationId: repos.deleteSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repo-statuses\n  method: get\n  operationId: repos.getStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/environment\n  method: get\n  operationId: repos.getEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/capability-requests\n  method: get\n  operationId: repos.getCapabilityRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/capability-requests/{requestId}/dismiss\n  method: post\n  operationId: repos.dismissCapabilityRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/connectors\n  method: get\n  operationId: connectors.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/connectors\n  method: post\n  operationId: connectors.connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/connectors/{connectionId}\n  method: delete\n  operationId: connectors.disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/integrations/{integration}/connect\n  method: get\n  operationId: integrations.connect\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/model-default\n  method: get\n  operationId: workspaceModels.getDefault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/model-default\n  method: put\n  operationId: workspaceModels.setDefault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/model-default\n  method: delete\n  operationId: workspaceModels.clearDefault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/model-credentials\n  method: get\n  operationId: workspaceModels.listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/model-credentials\n  method: post\n  operationId: workspaceModels.addKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/model-credentials/{provider}\n  method: delete\n  operationId: workspaceModels.removeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/review-external-prs\n  method: get\n  operationId: workspaces.getReviewExternalPrs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/review-external-prs\n  method: put\n  operationId: workspaces.setReviewExternalPrs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/review-external-prs\n  method: get\n  operationId: repositories.getReviewExternalPrs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/repos/{repoId}/review-external-prs\n  method: put\n  operationId: repositories.setReviewExternalPrs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/plan-status\n  method: get\n  operationId: billing.status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/billing/checkout\n  method: post\n  operationId: billing.checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/billing/portal\n  method: post\n  operationId: billing.portal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/access\n  method: get\n  operationId: workspaceAccess.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/invites\n  method: post\n  operationId: workspaceAccess.createInvite\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/invites/{inviteId}/resend\n  method: post\n  operationId: workspaceAccess.resendInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/invites/{inviteId}\n  method: delete\n  operationId: workspaceAccess.revokeInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/access-requests/{requestId}/approve\n  method: post\n  operationId: workspaceAccess.approveRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/access-requests/{requestId}/deny\n  method: post\n  operationId: workspaceAccess.denyRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/memberships/{membershipId}\n  method: patch\n  operationId: workspaceAccess.setRole\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/memberships/{membershipId}\n  method: delete\n  operationId: workspaceAccess.removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/memberships/{membershipId}/transfer\n  method: post\n  operationId: workspaceAccess.transferOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/leave\n  method: post\n  operationId: workspaceAccess.leave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: post\n  operationId: workspaces.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}\n  method: get\n  operationId: workspaces.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/account\n  method: get\n  operationId: me.getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/email-preferences\n  method: get\n  operationId: me.getEmailPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/email-preferences\n  method: patch\n  operationId: me.updateEmailPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/token\n  method: delete\n  operationId: me.revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/tasks\n  method: get\n  operationId: tasks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/tasks\n  method: post\n  operationId: tasks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/tasks/{taskId}\n  method: get\n  operationId: tasks.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/tasks/{taskId}/stop\n  method: post\n  operationId: tasks.stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/workspaces/{workspaceId}/tasks/{taskId}/dismiss\n  method: post\n  operationId: tasks.dismiss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/tasks/{taskId}/messages\n  method: post\n  operationId: messages.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/tasks/{taskId}/messages\n  method: get\n  operationId: messages.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/tickets\n  method: get\n  operationId: tickets.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/tickets/delegate\n  method: post\n  operationId: tickets.delegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/subscriptions\n  method: get\n  operationId: subscriptions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/subscriptions/{connectionId}/usage\n  method: get\n  operationId: subscriptions.usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceId}/subscriptions/{connectionId}\n\
  \  method: patch\n  operationId: subscriptions.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/subscriptions/{connectionId}\n  method: delete\n  operationId: subscriptions.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/subscriptions/{provider}/start\n  method: post\n  operationId: subscriptions.start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/subscriptions/{provider}/poll\n  method: post\n  operationId: subscriptions.poll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceId}/subscriptions/claude/complete\n  method: post\n  operationId: subscriptions.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sinatra-dev/agentic-access/sinatra-dev-agentic-access.yml
summary_line: 62 operations · 39 acting · 7 human-in-the-loop
tags:
- Company
- AI Coding Agents
- Developer Tools
- Pull Requests
- MCP
- Code Review
- Automation
- CLI
---
