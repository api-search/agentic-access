---
acting_count: 95
action_class_counts:
  acting: 95
  connected: 69
api_specs:
- filename: condux-ai-admin-api-openapi.yml
  format: yaml
  label: Condux Admin API
  slug: condux-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-admin-api-openapi.yml
- filename: condux-ai-alerts-api-openapi.yml
  format: yaml
  label: Condux Alerts API
  slug: condux-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-alerts-api-openapi.yml
- filename: condux-ai-auth-api-openapi.yml
  format: yaml
  label: Condux Auth API
  slug: condux-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-auth-api-openapi.yml
- filename: condux-ai-billing-api-openapi.yml
  format: yaml
  label: Condux Billing API
  slug: condux-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-billing-api-openapi.yml
- filename: condux-ai-conductor-api-openapi.yml
  format: yaml
  label: Condux Conductor API
  slug: condux-ai-conductor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-conductor-api-openapi.yml
- filename: condux-ai-debugfiles-api-openapi.yml
  format: yaml
  label: Condux Debug Files API
  slug: condux-ai-debugfiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-debugfiles-api-openapi.yml
- filename: condux-ai-github-api-openapi.yml
  format: yaml
  label: Condux GitHub API
  slug: condux-ai-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-github-api-openapi.yml
- filename: condux-ai-invites-api-openapi.yml
  format: yaml
  label: Condux Invites API
  slug: condux-ai-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-invites-api-openapi.yml
- filename: condux-ai-issues-api-openapi.yml
  format: yaml
  label: Condux Issues API
  slug: condux-ai-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-issues-api-openapi.yml
- filename: condux-ai-linear-api-openapi.yml
  format: yaml
  label: Condux Linear API
  slug: condux-ai-linear-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-linear-api-openapi.yml
- filename: condux-ai-mcptokens-api-openapi.yml
  format: yaml
  label: Condux MCP Tokens API
  slug: condux-ai-mcptokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-mcptokens-api-openapi.yml
- filename: condux-ai-members-api-openapi.yml
  format: yaml
  label: Condux Members API
  slug: condux-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-members-api-openapi.yml
- filename: condux-ai-notifications-api-openapi.yml
  format: yaml
  label: Condux Notifications API
  slug: condux-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-notifications-api-openapi.yml
- filename: condux-ai-onboarding-api-openapi.yml
  format: yaml
  label: Condux Onboarding API
  slug: condux-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-onboarding-api-openapi.yml
- filename: condux-ai-provisioning-api-openapi.yml
  format: yaml
  label: Condux Provisioning API
  slug: condux-ai-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-provisioning-api-openapi.yml
- filename: condux-ai-releasetokens-api-openapi.yml
  format: yaml
  label: Condux Release Tokens API
  slug: condux-ai-releasetokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-releasetokens-api-openapi.yml
- filename: condux-ai-repos-api-openapi.yml
  format: yaml
  label: Condux Repos API
  slug: condux-ai-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-repos-api-openapi.yml
- filename: condux-ai-runnertokens-api-openapi.yml
  format: yaml
  label: Condux Runner Tokens API
  slug: condux-ai-runnertokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-runnertokens-api-openapi.yml
- filename: condux-ai-sourcemaps-api-openapi.yml
  format: yaml
  label: Condux Source Maps API
  slug: condux-ai-sourcemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-sourcemaps-api-openapi.yml
- filename: condux-ai-weeklysummary-api-openapi.yml
  format: yaml
  label: Condux Weekly Summary API
  slug: condux-ai-weeklysummary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/condux-ai/openapi/condux-ai-weeklysummary-api-openapi.yml
consequence_counts:
  physical: 8
  read: 69
  safety-critical: 8
  write: 79
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Condux Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/admin/impersonation/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/mfa/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/password/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/orgs/{orgId}/invites/{inviteId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/orgs/{orgId}/runner-tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/projects/{projectId}/keys/{keyId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/projects/{projectId}/mcp-tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/projects/{projectId}/release-tokens/{tokenId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orgs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orgs/{orgId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orgs/{orgId}/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orgs/{orgId}/projects
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/projects/{projectId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/projects/{projectId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/projects/{projectId}/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/projects/{projectId}/keys/{keyId}
operation_count: 164
overview: 'Condux exposes 164 API operations that an AI agent could call, of which 95 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 69 read, 79 write, 8 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Condux
provider_slug: condux-ai
slug: condux-ai-agentic-access
source_filename: condux-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/condux-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 164\n  by_action_class:\n    connected: 69\n    acting: 95\n  by_consequence:\n    read: 69\n    write: 79\n    physical: 8\n    safety-critical: 8\n  human_in_the_loop_required: 8\noperations:\n- path: /api/projects/{projectId}/issues\n  method: get\n  operationId: listIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/counts\n  method: get\n  operationId: listIssueCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/new-count\n  method: get\n  operationId: newIssueCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/seen\n  method: post\n  operationId: markIssuesSeen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}\n  method: get\n  operationId: getIssue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/{issueId}\n  method: patch\n  operationId: updateIssueStatus\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/events\n  method: get\n  operationId: listIssueEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/{issueId}/assignee\n  method: patch\n  operationId: assignIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/stats\n  method: get\n  operationId:\
  \ getIssueStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/issues/stats\n  method: get\n  operationId: listIssueSparklines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/views\n  method: get\n  operationId: listSavedViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/views\n  method: post\n  operationId: createSavedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/projects/{projectId}/views/{viewId}\n  method: patch\n  operationId: updateSavedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/views/{viewId}\n  method: delete\n  operationId: deleteSavedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/notes\n  method: get\n  operationId: listIssueNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/projects/{projectId}/issues/{issueId}/notes\n  method: post\n  operationId: createIssueNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/notes/{noteId}\n  method: delete\n  operationId: deleteIssueNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs\n  method: get\n  operationId: listMyOrgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs\n\
  \  method: post\n  operationId: createOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}\n  method: get\n  operationId: getOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}\n  method: patch\n  operationId: updateOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/ai-fix-usage\n\
  \  method: get\n  operationId: aiFixUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/keys/{keyId}\n  method: patch\n  operationId: updateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/keys/{keyId}/revoke\n  method: post\n\
  \  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/projects/{projectId}/repos\n  method: post\n  operationId: linkRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos\n  method: get\n  operationId: listRepos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/repos/{repoId}\n  method: patch\n  operationId:\
  \ updateRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos/{repoId}\n  method: delete\n  operationId: unlinkRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos/{repoId}/code-mappings\n  method: post\n  operationId: addCodeMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos/{repoId}/code-mappings\n  method: get\n  operationId: listCodeMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/repos/{repoId}/code-mappings/{mappingId}\n  method: delete\n  operationId: deleteCodeMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/releases\n  method: post\n  operationId: recordRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/releases\n  method: get\n  operationId: listReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/repos/{repoId}/suggested-mappings\n  method: get\n  operationId: suggestedMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/release-tokens\n  method: post\n  operationId: createReleaseToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/release-tokens\n\
  \  method: get\n  operationId: listReleaseTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/release-tokens/{tokenId}\n  method: delete\n  operationId: revokeReleaseToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/releases\n  method: post\n  operationId: recordReleaseViaToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/mcp-tokens\n\
  \  method: post\n  operationId: createMcpToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/mcp-tokens\n  method: get\n  operationId: listMcpTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/mcp-tokens/{tokenId}\n  method: delete\n  operationId: revokeMcpToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/orgs/{orgId}/runner-tokens\n\
  \  method: post\n  operationId: createRunnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/runner-tokens\n  method: get\n  operationId: listRunnerTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/runner-tokens/{tokenId}\n  method: delete\n  operationId: revokeRunnerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/sourcemaps\n\
  \  method: post\n  operationId: uploadSourceMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/debug-files\n  method: post\n  operationId: uploadDebugFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dart-symbol-maps\n  method: post\n  operationId: uploadDartSymbolMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/fix\n  method: post\n  operationId: requestFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/issues/{issueId}/fixes\n  method: get\n  operationId: listFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/repos/{repoId}/cve-findings\n  method: get\n  operationId: cveFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/repos/{repoId}/cve-fixes\n  method: post\n  operationId:\
  \ startCveFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos/{repoId}/cve-fixes\n  method: get\n  operationId: listCveFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/fixes\n  method: get\n  operationId: listProjectFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/fixes/unviewed-count\n  method: get\n  operationId: unviewedFixCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/projects/{projectId}/fixes/cost\n  method: get\n  operationId: fixCostRollup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/fixes/{fixId}\n  method: get\n  operationId: getFix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/fixes/{fixId}\n  method: patch\n  operationId: archiveFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/fixes/{fixId}/view\n  method: post\n  operationId: markFixViewed\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/fixes/{fixId}/cancel\n  method: post\n  operationId: cancelFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/repos/{repoId}/cve-fixes/{runId}/cancel\n  method: post\n  operationId: cancelCveFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/orgs/{orgId}/llm-config\n  method: get\n  operationId: getLlmConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/llm-config\n  method: put\n  operationId: setLlmConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/llm-config\n  method: delete\n  operationId: deleteLlmConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/llm-config/models\n\
  \  method: post\n  operationId: listLlmModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/alert-rules\n  method: get\n  operationId: listAlertRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{projectId}/alert-rules\n  method: post\n  operationId: createAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}\n  method: patch\n  operationId: updateAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}\n  method: delete\n  operationId: deleteAlertRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}/channels\n  method: post\n  operationId: addAlertChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}/channels/{channelId}\n\
  \  method: patch\n  operationId: updateAlertChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}/channels/{channelId}\n  method: delete\n  operationId: deleteAlertChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{projectId}/alert-rules/{ruleId}/channels/{channelId}/test\n  method: post\n  operationId: testAlertChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/notification-channels\n  method: get\n  operationId: listNotificationChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/notification-channels\n  method: post\n  operationId: addNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/notification-channels/{id}\n  method: delete\n  operationId: deleteNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/notification-channels/{id}/test\n  method: post\n  operationId: testNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/weekly-summary\n  method: get\n  operationId: getWeeklySummarySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/weekly-summary\n  method: patch\n  operationId: updateWeeklySummarySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/weekly-summary/test\n  method: post\n  operationId: testWeeklySummary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/members/{userId}\n  method: patch\n  operationId: updateMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/members/{userId}\n  method: delete\n  operationId: removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/invites\n  method: post\n  operationId: createInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{orgId}/invites\n  method: get\n  operationId: listInvites\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{orgId}/invites/{inviteId}\n  method: delete\n  operationId: revokeInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/invites/accept\n  method: post\n  operationId: acceptInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/signup\n  method: post\n  operationId: signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/password\n  method: post\n  operationId: changePassword\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/password/forgot\n  method: post\n  operationId: forgotPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/password/reset\n  method: post\n  operationId: resetPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/me\n\
  \  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/me/weekly-summary\n  method: put\n  operationId: updateWeeklySummarySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/mfa\n  method: get\n  operationId: mfaStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (49 KB total) ---\n# Full source: https://artifacts.apis.io/condux-ai/agentic-access/condux-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/condux-ai/agentic-access/condux-ai-agentic-access.yml
summary_line: 164 operations · 95 acting · 8 human-in-the-loop
tags:
- Company
- Error Monitoring
- Observability
- Artificial Intelligence
- Developer Tools
- OpenTelemetry
- MCP
- Self-Hosted
---
