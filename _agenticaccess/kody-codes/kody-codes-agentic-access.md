---
acting_count: 172
action_class_counts:
  acting: 172
  connected: 95
api_specs:
- filename: kody-codes-account-api-openapi.yml
  format: yaml
  label: Kody Account API
  slug: kody-codes-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-account-api-openapi.yml
- filename: kody-codes-capability-proxy-api-openapi.yml
  format: yaml
  label: Kody Capability Proxy API
  slug: kody-codes-capability-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-capability-proxy-api-openapi.yml
- filename: kody-codes-community-api-openapi.yml
  format: yaml
  label: Kody Community API
  slug: kody-codes-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-community-api-openapi.yml
- filename: kody-codes-email-api-openapi.yml
  format: yaml
  label: Kody Email API
  slug: kody-codes-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-email-api-openapi.yml
- filename: kody-codes-execute-api-openapi.yml
  format: yaml
  label: Kody Execute API
  slug: kody-codes-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-execute-api-openapi.yml
- filename: kody-codes-execution-contexts-api-openapi.yml
  format: yaml
  label: Kody Execution Contexts API
  slug: kody-codes-execution-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-execution-contexts-api-openapi.yml
- filename: kody-codes-files-api-openapi.yml
  format: yaml
  label: Kody Files API
  slug: kody-codes-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-files-api-openapi.yml
- filename: kody-codes-follows-api-openapi.yml
  format: yaml
  label: Kody Follows API
  slug: kody-codes-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-follows-api-openapi.yml
- filename: kody-codes-integrations-api-openapi.yml
  format: yaml
  label: Kody Integrations API
  slug: kody-codes-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-integrations-api-openapi.yml
- filename: kody-codes-jobs-api-openapi.yml
  format: yaml
  label: Kody Jobs API
  slug: kody-codes-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-jobs-api-openapi.yml
- filename: kody-codes-mcp-servers-api-openapi.yml
  format: yaml
  label: Kody MCP Servers API
  slug: kody-codes-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-mcp-servers-api-openapi.yml
- filename: kody-codes-memories-api-openapi.yml
  format: yaml
  label: Kody Memories API
  slug: kody-codes-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-memories-api-openapi.yml
- filename: kody-codes-packages-api-openapi.yml
  format: yaml
  label: Kody Packages API
  slug: kody-codes-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-packages-api-openapi.yml
- filename: kody-codes-profiles-api-openapi.yml
  format: yaml
  label: Kody Profiles API
  slug: kody-codes-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-profiles-api-openapi.yml
- filename: kody-codes-repos-api-openapi.yml
  format: yaml
  label: Kody Repos API
  slug: kody-codes-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-repos-api-openapi.yml
- filename: kody-codes-runs-api-openapi.yml
  format: yaml
  label: Kody Runs API
  slug: kody-codes-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-runs-api-openapi.yml
- filename: kody-codes-search-api-openapi.yml
  format: yaml
  label: Kody Search API
  slug: kody-codes-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-search-api-openapi.yml
- filename: kody-codes-secrets-api-openapi.yml
  format: yaml
  label: Kody Secrets API
  slug: kody-codes-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-secrets-api-openapi.yml
- filename: kody-codes-storage-api-openapi.yml
  format: yaml
  label: Kody Storage API
  slug: kody-codes-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-storage-api-openapi.yml
- filename: kody-codes-tokens-api-openapi.yml
  format: yaml
  label: Kody Tokens API
  slug: kody-codes-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-tokens-api-openapi.yml
- filename: kody-codes-webhooks-api-openapi.yml
  format: yaml
  label: Kody Webhooks API
  slug: kody-codes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kody-codes/openapi/kody-codes-webhooks-api-openapi.yml
consequence_counts:
  physical: 7
  read: 95
  safety-critical: 22
  write: 143
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 22
kind: agentic-access
layout: agentic-access
method: generated
name: Kody Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access/grants/{grant_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access/invite-links/{invite_link_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access/invites/{invite_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/enablements/{enablementId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/execution-contexts/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/execution-contexts/{id}/attachments/{org_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/execution-contexts/{id}/daemon/restart
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/execution-contexts/{id}/delete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/execution-contexts/{id}/opt-in
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/execution-contexts/{id}/pause
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/execution-contexts/{id}/runs/{run_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/execution-contexts/{id}/sharing/{grant_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/files/{file_id}/asset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/files/{file_id}/public-link
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/jobs/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/mcp-servers/{server}/enabled
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/oauth-apps/member-connections/{credential_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/packages/{package_id}/connected-people/{grant_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/personal-credential-grants/{credential_id}/{org}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/profiles/{profile_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/tokens/current
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/tokens/{token_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capability-proxy/call
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/community/listings/{listing_id}/report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/email/destinations/{id}/default
operation_count: 267
overview: 'Kody exposes 267 API operations that an AI agent could call, of which 172 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 95 read, 143 write, 7 physical, and 22 safety-critical.


  22 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kody
provider_slug: kody-codes
slug: kody-codes-agentic-access
source_filename: kody-codes-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kody-codes-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 267\n  by_action_class:\n    connected: 95\n    acting: 172\n  by_consequence:\n    read: 95\n    write: 143\n    safety-critical: 22\n    physical: 7\n  human_in_the_loop_required: 22\noperations:\n- path: /v1/me\n  method: get\n  operationId: metaGetCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/experiments\n  method: get\n  operationId: experimentList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/account/experiments/{experiment}\n  method: put\n  operationId: experimentSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/usage\n  method: get\n  operationId: usageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage/trend\n  method: get\n  operationId: usageTrendGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage/by-package\n  method: get\n  operationId: usageByPackageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/waiting\n  method: get\n  operationId: waitingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/export\n  method: get\n  operationId: accountExportManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/export/{section}\n  method: get\n  operationId: accountExportSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/feedback\n  method: get\n  operationId: metaPlatformFeedbackList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/feedback\n  method:\
  \ post\n  operationId: metaPlatformFeedbackSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/feedback/{feedback_id}\n  method: get\n  operationId: metaPlatformFeedbackGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/guest-claim\n  method: post\n  operationId: guestClaimStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/guest-claim/finish\n  method: post\n  operationId:\
  \ guestClaimFinish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/grants\n  method: get\n  operationId: accessList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access/grants\n  method: post\n  operationId: accessGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/grants/{grant_id}/revoke\n  method: post\n  operationId: accessRevoke\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access/invites\n  method: post\n  operationId: inviteCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/invites/accept\n  method: post\n  operationId: inviteAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/invites/{invite_id}/revoke\n\
  \  method: post\n  operationId: inviteRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access/invite-links\n  method: post\n  operationId: inviteLinkCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access/invite-links\n  method: get\n  operationId: inviteLinkList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access/invite-links/{invite_link_id}/revoke\n\
  \  method: post\n  operationId: inviteLinkRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access/invite-links/accept\n  method: post\n  operationId: inviteLinkAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: post\n  operationId: orgCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: patch\n  operationId: orgUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/package-app-custom-hostnames\n  method: get\n  operationId: packageAppCustomHostnameList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/package-app-custom-hostnames\n  method: post\n  operationId: packageAppCustomHostnameAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/orgs/package-app-custom-hostnames/{id}/sync\n  method: post\n  operationId: packageAppCustomHostnameSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/package-app-custom-hostnames/{id}\n  method: delete\n  operationId: packageAppCustomHostnameDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/members\n  method: get\n  operationId: orgMemberList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/members/{user_id}\n  method: patch\n  operationId: orgMemberUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/members/{user_id}\n  method: delete\n  operationId: orgMemberRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/teams\n  method: get\n  operationId: teamList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/teams\n \
  \ method: post\n  operationId: teamCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/teams/{team_id}\n  method: delete\n  operationId: teamDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/teams/{team_id}/members\n  method: post\n  operationId: teamMemberAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/orgs/teams/{team_id}/members/{user_id}\n  method: delete\n  operationId: teamMemberRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories\n  method: get\n  operationId: metaMemorySearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories\n  method: post\n  operationId: metaMemoryUpsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/verify\n  method: post\n  operationId: metaMemoryVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}\n  method: get\n  operationId: metaMemoryGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}\n  method: delete\n  operationId: metaMemoryDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp-server-instructions\n  method: get\n  operationId: metaGetMcpServerInstructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp-server-instructions\n  method: put\n  operationId: metaSetMcpServerInstructions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets\n  method: get\n  operationId: secretList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets/batch\n  method: post\n  operationId: secretSetMany\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/lock\n  method: post\n  operationId: secretLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resource-locks\n  method: post\n  operationId: resourceLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/jwt\n\
  \  method: post\n  operationId: secretJwtSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/{scope}/{name}\n  method: put\n  operationId: secretSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/{scope}/{name}\n  method: delete\n  operationId: secretDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/secrets/{scope}/{name}/disconnect\n  method: post\n  operationId: secretDisconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials\n  method: get\n  operationId: credentialList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{credential_id}\n  method: patch\n  operationId: credentialUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/credential-placement-approvals\n  method: post\n  operationId: credentialPlacementApprovalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credential-proposals\n  method: post\n  operationId: credentialMappingPropose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/personal-credential-grants\n  method: get\n  operationId: credentialOrgGrantList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/personal-credential-grants/{credential_id}/{org}\n  method: put\n  operationId: credentialOrgGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/personal-credential-grants/{credential_id}/{org}\n  method: delete\n  operationId: credentialOrgRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/credential-trigger-picks\n  method: put\n  operationId: credentialTriggerPickSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secret-providers\n  method: get\n  operationId: secretProviderList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secret-providers/{provider}\n  method: put\n  operationId: secretProviderBind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secret-providers/{provider}\n  method: delete\n  operationId: secretProviderUnbind\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secret-providers/{provider}/lock\n  method: post\n  operationId: secretProviderLock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: get\n  operationId: fileList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files\n  method: post\n  operationId: fileCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}\n  method: get\n  operationId: fileGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}\n  method: put\n  operationId: fileWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}\n  method: delete\n  operationId: fileDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/manage\n\
  \  method: post\n  operationId: fileManage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/blocks\n  method: post\n  operationId: pagePatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/collaboration\n  method: get\n  operationId: fileCollaborationGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}/comments\n  method: post\n  operationId: fileComment\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/threads/{thread_id}/comments\n  method: get\n  operationId: fileThreadCommentsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}/history\n  method: get\n  operationId: fileHistoryGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/file-directory\n  method: get\n  operationId: fileDirectoryList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/file-storage\n\
  \  method: get\n  operationId: fileStorageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/file-storage\n  method: post\n  operationId: fileStorageSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/public-link\n  method: post\n  operationId: filePublicLinkSet\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/files/{file_id}/asset\n  method: get\n \
  \ operationId: fileAssetGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}/asset\n  method: put\n  operationId: fileAssetSet\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/files/{file_id}/asset/sign\n  method: post\n  operationId: fileAssetSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/move-preview\n  method: get\n  operationId:\
  \ fileMovePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/batch-write\n  method: post\n  operationId: fileBatchWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/batch-download\n  method: post\n  operationId: fileBatchDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/shared-copy/prepare\n  method: post\n  operationId:\
  \ fileSharedCopyPrepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/shared-copy/step\n  method: post\n  operationId: fileSharedCopyStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}/live-update\n  method: post\n  operationId: fileLiveUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/files/{file_id}/presence\n  method: put\n  operationId: filePresenceSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles\n  method: get\n  operationId: profileList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles\n  method: post\n  operationId: profileCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{profile_id}\n  method: get\n  operationId:\
  \ profileGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{profile_id}\n  method: patch\n  operationId: profileUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{profile_id}\n  method: delete\n  operationId: profileRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/packages\n  method: get\n  operationId: packageList\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages\n  method: post\n  operationId: packageSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/check\n  method: post\n  operationId: packageCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/fork\n  method: post\n  operationId: packageFork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/{package_id}\n  method: get\n  operationId: packageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{package_id}\n  method: patch\n  operationId: packageUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/{package_id}\n  method: delete\n  operationId: packageDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/{package_id}/collaborators\n  method: get\n  operationId: packageCollaboratorList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{package_id}/collaborators\n  method: post\n  operationId: packageCollaboratorSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages/{package_id}/collaborators/{grant_id}\n  method: delete\n  operationId: packageCollaboratorRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (80 KB total) ---\n# Full source: https://artifacts.apis.io/kody-codes/agentic-access/kody-codes-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/kody-codes/agentic-access/kody-codes-agentic-access.yml
summary_line: 267 operations · 172 acting · 22 human-in-the-loop
tags:
- Artificial Intelligence
- Cloud
- Platform
- Agents
- Collaboration
- Company
---
