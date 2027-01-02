---
acting_count: 126
action_class_counts:
  acting: 126
  connected: 53
api_specs:
- filename: snapvisor-io-analytics-api-openapi.yml
  format: yaml
  label: Snapvisor Analytics API
  slug: snapvisor-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-analytics-api-openapi.yml
- filename: snapvisor-io-authentication-api-openapi.yml
  format: yaml
  label: Snapvisor Authentication API
  slug: snapvisor-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-authentication-api-openapi.yml
- filename: snapvisor-io-automations-api-openapi.yml
  format: yaml
  label: Snapvisor Automations API
  slug: snapvisor-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-automations-api-openapi.yml
- filename: snapvisor-io-billing-api-openapi.yml
  format: yaml
  label: Snapvisor Billing API
  slug: snapvisor-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-billing-api-openapi.yml
- filename: snapvisor-io-builds-api-openapi.yml
  format: yaml
  label: Snapvisor Builds API
  slug: snapvisor-io-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-builds-api-openapi.yml
- filename: snapvisor-io-comments-api-openapi.yml
  format: yaml
  label: Snapvisor Comments API
  slug: snapvisor-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-comments-api-openapi.yml
- filename: snapvisor-io-deployments-api-openapi.yml
  format: yaml
  label: Snapvisor Deployments API
  slug: snapvisor-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-deployments-api-openapi.yml
- filename: snapvisor-io-free-tools-api-openapi.yml
  format: yaml
  label: Snapvisor Free tools API
  slug: snapvisor-io-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-free-tools-api-openapi.yml
- filename: snapvisor-io-integrations-api-openapi.yml
  format: yaml
  label: Snapvisor Integrations API
  slug: snapvisor-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-integrations-api-openapi.yml
- filename: snapvisor-io-media-api-openapi.yml
  format: yaml
  label: Snapvisor Media API
  slug: snapvisor-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-media-api-openapi.yml
- filename: snapvisor-io-members-api-openapi.yml
  format: yaml
  label: Snapvisor Members API
  slug: snapvisor-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-members-api-openapi.yml
- filename: snapvisor-io-projects-api-openapi.yml
  format: yaml
  label: Snapvisor Projects API
  slug: snapvisor-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-projects-api-openapi.yml
- filename: snapvisor-io-repos-api-openapi.yml
  format: yaml
  label: Snapvisor Repos API
  slug: snapvisor-io-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-repos-api-openapi.yml
- filename: snapvisor-io-reviews-api-openapi.yml
  format: yaml
  label: Snapvisor Reviews API
  slug: snapvisor-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-reviews-api-openapi.yml
- filename: snapvisor-io-support-api-openapi.yml
  format: yaml
  label: Snapvisor Support API
  slug: snapvisor-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-support-api-openapi.yml
- filename: snapvisor-io-teams-api-openapi.yml
  format: yaml
  label: Snapvisor Teams API
  slug: snapvisor-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-teams-api-openapi.yml
- filename: snapvisor-io-tests-api-openapi.yml
  format: yaml
  label: Snapvisor Tests API
  slug: snapvisor-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-tests-api-openapi.yml
- filename: snapvisor-io-users-api-openapi.yml
  format: yaml
  label: Snapvisor Users API
  slug: snapvisor-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-users-api-openapi.yml
consequence_counts:
  physical: 8
  read: 53
  safety-critical: 6
  write: 112
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Snapvisor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /accounts/{accountSlug}/invite-link/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/api-keys/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/authorized-apps/{grantId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/sessions/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/sessions/{sessionId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /projects/{owner}/{project}/contributors/{userId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/{accountSlug}/app-store-purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/{accountSlug}/billing/subscription
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/{accountSlug}/billing/upgrade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/{deploymentId}/finalize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/emails/{email}/verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /projects/{owner}/{project}/domain
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{owner}/{project}/transfer
operation_count: 179
overview: 'Snapvisor exposes 179 API operations that an AI agent could call, of which 126 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read, 112 write, 8 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Snapvisor
provider_slug: snapvisor-io
slug: snapvisor-io-agentic-access
source_filename: snapvisor-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/snapvisor-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 179\n  by_action_class:\n    connected: 53\n    acting: 126\n  by_consequence:\n    read: 53\n    write: 112\n    physical: 8\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /accounts/{accountSlug}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}\n  method: patch\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}\n  method: delete\n  operationId: deleteTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    - data:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/analytics\n  method: get\n  operationId: getAccountAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/members\n  method: get\n  operationId: listAccountMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/members/{userId}\n  method: patch\n  operationId: setAccountMemberLevel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/members/{userId}\n  method: delete\n  operationId: removeAccountMember\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/invites\n  method: get\n  operationId: listAccountInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/invites\n  method: post\n  operationId: createAccountInvites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/invites/{inviteId}\n  method: delete\n  operationId:\
  \ cancelAccountInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/domains\n  method: get\n  operationId: listTeamDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/domains\n  method: post\n  operationId: addTeamDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /accounts/{accountSlug}/domains/{domain}\n  method: delete\n  operationId: removeTeamDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/billing\n  method: get\n  operationId: billingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/billing/upgrade\n  method: post\n  operationId: upgradePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - billing:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/billing/subscription\n  method: post\n  operationId: manageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - billing:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/spend-limit\n  method: patch\n  operationId: setSpendLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - billing:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans\n\
  \  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/profile\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/profile\n  method: patch\n  operationId: updateProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/notification-preferences\n  method: put\n  operationId: updateNotificationPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/export\n  method: post\n  operationId: exportData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/api-keys\n  method:\
  \ get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - keys:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/api-keys/{keyId}\n  method: patch\n  operationId: renameApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - keys:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/api-keys/{keyId}\n  method:\
  \ delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - keys:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/api-keys/{keyId}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - keys:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/authorized-apps\n  method: get\n  operationId: listAuthorizedApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /me/authorized-apps/{grantId}\n  method: delete\n  operationId: revokeAuthorizedApp\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - keys:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/scopes\n  method: get\n  operationId: listGrantedScopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/scopes/request\n  method: post\n  operationId: requestScopes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - profile\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/referral\n  method: get\n  operationId: getReferralSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{owner}/{project}/custom-domains\n  method: post\n  operationId: addProjectCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/custom-domains/{domain}\n  method: delete\n  operationId: removeProjectCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data:delete\n    - projects:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/custom-domains/{domain}/check\n  method: post\n  operationId: checkProjectCustomDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/token\n  method: post\n  operationId: regenerateProjectToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - keys:manage\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/automation-rules/test\n  method: post\n  operationId: testAutomationRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/webhooks/discord\n  method: post\n  operationId: createDiscordWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    - connections:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/webhooks/msteams\n  method: post\n  operationId: createMsTeamsWebhook\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    - connections:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/github/repositories\n  method: get\n  operationId: listGithubRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/gitlab/projects\n  method: get\n  operationId: listGitlabProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/projects/import\n  method: post\n  operationId: importProject\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/gitlab-token\n  method: put\n  operationId: setGitlabAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    - connections:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/repository\n  method: put\n  operationId: linkRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connections:manage\n    - projects:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{owner}/{project}/repository\n  method: delete\n  operationId: unlinkRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connections:manage\n    - projects:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/sso\n  method: get\n  operationId: getTeamSso\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/sso/github\n  method: put\n  operationId: setTeamGithubSso\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - account:admin\n    - billing:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/sso/saml\n  method: put\n  operationId: configureTeamSaml\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/sso/saml\n  method: delete\n  operationId: removeTeamSaml\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/sso/saml/add-on\n  method: put\n  operationId: setTeamSamlAddOn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    - billing:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/sso/saml/metadata\n  method: post\n  operationId: importTeamSamlMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/emails\n  method: post\n  operationId: addUserEmail\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/emails/primary\n  method: put\n  operationId: setPrimaryEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/emails/{email}\n  method: delete\n  operationId: deleteUserEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /me/emails/{email}/verification\n  method: post\n  operationId: sendUserEmailVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/sessions/{sessionId}\n  method: delete\n  operationId: revokeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n \
  \     max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/sessions/revoke-all\n  method: post\n  operationId: revokeAllSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/passkeys/{passkeyId}\n  method: patch\n  operationId: renamePasskey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /accounts/{accountSlug}/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/connections/links\n  method: post\n  operationId: getConnectLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - connections:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{accountSlug}/connections/disconnect\n  method: post\n  operationId: disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connections:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/connections/reverify\n\
  \  method: post\n  operationId: reverify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connections:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /support/tickets\n  method: get\n  operationId: listSupportTickets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/tickets\n  method: post\n  operationId: createSupportTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - support:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /accounts/{accountSlug}/leave\n  method: post\n  operationId: leaveTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/invite-link/reset\n  method: post\n  operationId: resetAccountInviteLink\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /teams/invites/{secret}\n  method: get\n  operationId: getTeamInvite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/invites/accept\n  method: post\n  operationId: acceptTeamInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{accountSlug}/join\n  method: post\n  operationId: joinTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media\n  method: post\n  operationId: createMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}\n  method: patch\n  operationId: updateMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - media:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{mediaId}\n  method: delete\n  operationId: deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - data:delete\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/versions\n  method: get\n  operationId: listMediaVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - media:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{mediaId}/finalize\n  method: post\n  operationId: finalizeMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments\n  method: get\n  operationId: listMediaComments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - comments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{mediaId}/comments\n  method: post\n  operationId: createMediaComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}\n  method: get\n  operationId: getMediaComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - comments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{mediaId}/comments/{commentId}\n  method: patch\n  operationId: updateMediaComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}\n  method: delete\n  operationId: deleteMediaComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    - data:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/reactions\n  method: post\n  operationId: addMediaCommentReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/reactions\n  method: delete\n  operationId: removeMediaCommentReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/resolve\n  method: post\n  operationId: resolveMediaCommentThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/unresolve\n\
  \  method: post\n  operationId: unresolveMediaCommentThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/subscription\n  method: post\n  operationId: subscribeMediaCommentThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/{mediaId}/comments/{commentId}/subscription\n  method: delete\n  operationId: unsubscribeMediaCommentThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /builds\n  method: post\n  operationId: createBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/image-diff\n  method: post\n  operationId: diffImagesTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (62 KB total) ---\n# Full source: https://artifacts.apis.io/snapvisor-io/agentic-access/snapvisor-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/snapvisor-io/agentic-access/snapvisor-io-agentic-access.yml
summary_line: 179 operations · 126 acting · 6 human-in-the-loop
tags:
- Visual Regression
- CI/CD
- Open Source
- Software-as-a-Service
- AI Integration
---
