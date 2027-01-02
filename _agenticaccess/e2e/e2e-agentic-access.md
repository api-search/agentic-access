---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 17
api_specs:
- filename: e2e-api-keys-api-openapi.yml
  format: yaml
  label: e2e Api Keys API
  slug: e2e-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-api-keys-api-openapi.yml
- filename: e2e-invitations-api-openapi.yml
  format: yaml
  label: e2e Invitations API
  slug: e2e-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-invitations-api-openapi.yml
- filename: e2e-me-api-openapi.yml
  format: yaml
  label: e2e Me API
  slug: e2e-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-me-api-openapi.yml
- filename: e2e-members-api-openapi.yml
  format: yaml
  label: e2e Members API
  slug: e2e-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-members-api-openapi.yml
- filename: e2e-organization-api-openapi.yml
  format: yaml
  label: e2e Organization API
  slug: e2e-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-api-openapi.yml
- filename: e2e-organization-slugs-api-openapi.yml
  format: yaml
  label: e2e Organization Slugs API
  slug: e2e-organization-slugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-slugs-api-openapi.yml
- filename: e2e-organizations-api-openapi.yml
  format: yaml
  label: e2e Organizations API
  slug: e2e-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organizations-api-openapi.yml
- filename: e2e-personal-organization-api-openapi.yml
  format: yaml
  label: e2e Personal Organization API
  slug: e2e-personal-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-personal-organization-api-openapi.yml
- filename: e2e-projects-api-openapi.yml
  format: yaml
  label: e2e Projects API
  slug: e2e-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-projects-api-openapi.yml
- filename: e2e-provider-keys-api-openapi.yml
  format: yaml
  label: e2e Provider Keys API
  slug: e2e-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-provider-keys-api-openapi.yml
- filename: e2e-runs-api-openapi.yml
  format: yaml
  label: e2e Runs API
  slug: e2e-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-runs-api-openapi.yml
- filename: e2e-usage-api-openapi.yml
  format: yaml
  label: e2e Usage API
  slug: e2e-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-usage-api-openapi.yml
- filename: e2e-user-api-openapi.yml
  format: yaml
  label: e2e User API
  slug: e2e-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-user-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 2
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: e2e Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{apiKeyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/invitations/{invitationId}/revoke
operation_count: 37
overview: 'e2e exposes 37 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 18 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: e2e
provider_slug: e2e
slug: e2e-agentic-access
source_filename: e2e-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/e2e-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 17\n    acting: 20\n  by_consequence:\n    read: 17\n    write: 18\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: patch\n  operationId: updateMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization\n  method: patch\n  operationId: renameOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/slug\n  method: put\n  operationId: changeOrganizationSlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/organization-slugs/{slug}\n  method: get\n  operationId: resolveOrganizationSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/personal-organization\n  method: post\n  operationId: ensurePersonalOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{userId}\n  method: patch\n  operationId: changeMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{userId}\n  method: delete\n  operationId: removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invitations\n  method: get\n  operationId: listInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations\n  method: post\n  operationId: inviteMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invitations/{invitationId}/revoke\n  method: post\n  operationId: revokeInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/invitations/{invitationId}/resend\n  method: post\n  operationId: resendInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/invitations\n  method: get\n  operationId: listUserInvitations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/invitations/{invitationId}/accept\n  method: post\n  operationId: acceptUserInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/projects/{project}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/runs\n  method: post\n  operationId: startRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{runId}/files\n  method: post\n  operationId: declareRunFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{runId}/events\n  method: post\n  operationId: ingestRunEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{runId}/heartbeat\n  method: post\n  operationId: heartbeatRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{runId}/finish\n  method: post\n  operationId: finishRun\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project}/runs/{number}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/runs/{number}/tests/{testId}\n  method: get\n  operationId: getRunTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/tests\n  method: get\n  operationId: listProjectTests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/tests/{testId}/history\n\
  \  method: get\n  operationId: getTestHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project}/metrics\n  method: get\n  operationId: getProjectMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{apiKeyId}\n\
  \  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/provider-keys\n  method: get\n  operationId: listProviderKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provider-keys/{provider}\n  method: put\n  operationId: setProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provider-keys/{provider}\n  method: delete\n\
  \  operationId: deleteProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/e2e/agentic-access/e2e-agentic-access.yml
summary_line: 37 operations · 20 acting · 2 human-in-the-loop
tags:
- Company
- Software
- Verification
- Artificial Intelligence
- Testing
---
