---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 17
api_specs:
- filename: stack-auth-auth-api-openapi.yml
  format: yaml
  label: Stack Auth API
  slug: stack-auth-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-auth-api-openapi.yml
- filename: stack-auth-connected-accounts-api-openapi.yml
  format: yaml
  label: Stack Auth Connected Accounts API
  slug: stack-auth-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-connected-accounts-api-openapi.yml
- filename: stack-auth-contact-channels-api-openapi.yml
  format: yaml
  label: Stack Auth Contact Channels API
  slug: stack-auth-contact-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-contact-channels-api-openapi.yml
- filename: stack-auth-emails-api-openapi.yml
  format: yaml
  label: Stack Auth Emails API
  slug: stack-auth-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-emails-api-openapi.yml
- filename: stack-auth-sessions-api-openapi.yml
  format: yaml
  label: Stack Auth Sessions API
  slug: stack-auth-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-sessions-api-openapi.yml
- filename: stack-auth-stack-auth-rest-api-api-openapi.yml
  format: yaml
  label: Stack Auth Stack Auth REST API
  slug: stack-auth-stack-auth-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-stack-auth-rest-api-api-openapi.yml
- filename: stack-auth-team-api-keys-api-openapi.yml
  format: yaml
  label: Stack Auth Team Api Keys API
  slug: stack-auth-team-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-api-keys-api-openapi.yml
- filename: stack-auth-team-memberships-api-openapi.yml
  format: yaml
  label: Stack Auth Team Memberships API
  slug: stack-auth-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-memberships-api-openapi.yml
- filename: stack-auth-team-permissions-api-openapi.yml
  format: yaml
  label: Stack Auth Team Permissions API
  slug: stack-auth-team-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-team-permissions-api-openapi.yml
- filename: stack-auth-teams-api-openapi.yml
  format: yaml
  label: Stack Auth Teams API
  slug: stack-auth-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-teams-api-openapi.yml
- filename: stack-auth-user-api-keys-api-openapi.yml
  format: yaml
  label: Stack Auth User Api Keys API
  slug: stack-auth-user-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-user-api-keys-api-openapi.yml
- filename: stack-auth-users-api-openapi.yml
  format: yaml
  label: Stack Auth Users API
  slug: stack-auth-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-users-api-openapi.yml
- filename: stack-auth-webhooks-api-openapi.yml
  format: yaml
  label: Stack Auth Webhooks API
  slug: stack-auth-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-auth/openapi/stack-auth-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 17
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stack Auth Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contact-channels/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /emails/send-email
operation_count: 45
overview: 'Stack Auth exposes 45 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 26 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stack Auth
provider_slug: stack-auth
slug: stack-auth-agentic-access
source_filename: stack-auth-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/stack-auth-auth-api-openapi.yml, openapi/stack-auth-connected-accounts-api-openapi.yml,\n  openapi/stack-auth-contact-channels-api-openapi.yml, openapi/stack-auth-emails-api-openapi.yml,\n  openapi/stack-auth-sessions-api-openapi.yml, openapi/stack-auth-stack-auth-rest-api-api-openapi.yml,\n  openapi/stack-auth-team-api-keys-api-openapi.yml, openapi/stack-auth-team-memberships-api-openapi.yml,\n  openapi/stack-auth-team-permissions-api-openapi.yml, openapi/stack-auth-teams-api-openapi.yml,\n  openapi/stack-auth-user-api-keys-api-openapi.yml, openapi/stack-auth-users-api-openapi.yml,\n  openapi/stack-auth-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n \
  \ by_action_class:\n    acting: 28\n    connected: 17\n  by_consequence:\n    write: 26\n    read: 17\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/anonymous/sign-up\n  method: post\n  operationId: postAuthAnonymousSignUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/cli\n  method: post\n  operationId: postAuthCli\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/cli/complete\n  method: post\n  operationId: postAuthCliComplete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/cli/poll\n  method: post\n  operationId: postAuthCliPoll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connected-accounts/{user_id}\n  method: get\n  operationId: getConnectedAccountsByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-channels\n  method: get\n  operationId: getContactChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-channels\n  method: post\n  operationId: postContactChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-channels/verify\n  method: post\n  operationId: postContactChannelsVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-channels/verify/check-code\n  method: post\n  operationId: postContactChannelsVerifyCheckCode\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-channels/{user_id}/{contact_channel_id}\n  method: get\n  operationId: getContactChannelsByUserIdByContactChannelId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-channels/{user_id}/{contact_channel_id}\n  method: patch\n  operationId: patchContactChannelsByUserIdByContactChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-channels/{user_id}/{contact_channel_id}\n  method: delete\n  operationId:\
  \ deleteContactChannelsByUserIdByContactChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/send-email\n  method: post\n  operationId: postEmailsSendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/outbox\n  method: get\n  operationId: getEmailsOutbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions\n  method: get\n  operationId:\
  \ getSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions\n  method: post\n  operationId: postSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/current\n  method: get\n  operationId: getSessionsCurrent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/current\n  method: delete\n  operationId: deleteSessionsCurrent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/current/refresh\n  method: post\n  operationId: postSessionsCurrentRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: getRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team-api-keys\n  method: get\n  operationId: getTeamApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team-api-keys\n  method: post\n  operationId: postTeamApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team-api-keys/{api_key_id}\n  method: get\n  operationId: getTeamApiKeysByApiKeyId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team-api-keys/{api_key_id}\n  method: patch\n  operationId: patchTeamApiKeysByApiKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team-api-keys/check\n  method: post\n  operationId: postTeamApiKeysCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team-memberships/{team_id}/{user_id}\n  method: post\n  operationId: postTeamMembershipsByTeamIdByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team-memberships/{team_id}/{user_id}\n  method: delete\n  operationId: deleteTeamMembershipsByTeamIdByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team-permissions\n  method:\
  \ get\n  operationId: getTeamPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: post\n  operationId: postTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}\n  method: get\n  operationId: getTeamsByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_id}\n  method: patch\n  operationId:\
  \ patchTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_id}\n  method: delete\n  operationId: deleteTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-api-keys\n  method: get\n  operationId: getUserApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-api-keys\n  method: post\n  operationId: postUserApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-api-keys/{api_key_id}\n  method: get\n  operationId: getUserApiKeysByApiKeyId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-api-keys/{api_key_id}\n  method: patch\n  operationId: patchUserApiKeysByApiKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-api-keys/check\n  method: post\n  operationId: postUserApiKeysCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: postUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{user_id}\n  method: get\n  operationId: getUsersByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user_id}\n  method: patch\n  operationId: patchUsersByUserId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{user_id}\n  method: delete\n  operationId: deleteUsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stack-auth/agentic-access/stack-auth-agentic-access.yml
summary_line: 45 operations · 28 acting
tags:
- Authentication
- User Management
- Open Source
- Self-Hosted
- Identity
- Organization
- RBAC
- A2A
---
