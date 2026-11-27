---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 48
api_specs:
- filename: fwozen-com-api-keys-api-openapi.yml
  format: yaml
  label: Fwozen API keys API
  slug: fwozen-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-api-keys-api-openapi.yml
- filename: fwozen-com-audit-api-openapi.yml
  format: yaml
  label: Fwozen Audit API
  slug: fwozen-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-audit-api-openapi.yml
- filename: fwozen-com-billing-api-openapi.yml
  format: yaml
  label: Fwozen Billing API
  slug: fwozen-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-billing-api-openapi.yml
- filename: fwozen-com-branches-api-openapi.yml
  format: yaml
  label: Fwozen Branches API
  slug: fwozen-com-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-branches-api-openapi.yml
- filename: fwozen-com-enforcement-api-openapi.yml
  format: yaml
  label: Fwozen Enforcement API
  slug: fwozen-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-enforcement-api-openapi.yml
- filename: fwozen-com-exceptions-api-openapi.yml
  format: yaml
  label: Fwozen Exceptions API
  slug: fwozen-com-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-exceptions-api-openapi.yml
- filename: fwozen-com-freezes-api-openapi.yml
  format: yaml
  label: Fwozen Freezes API
  slug: fwozen-com-freezes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-freezes-api-openapi.yml
- filename: fwozen-com-organizations-api-openapi.yml
  format: yaml
  label: Fwozen Organizations API
  slug: fwozen-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-organizations-api-openapi.yml
- filename: fwozen-com-repositories-api-openapi.yml
  format: yaml
  label: Fwozen Repositories API
  slug: fwozen-com-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-repositories-api-openapi.yml
- filename: fwozen-com-schedules-api-openapi.yml
  format: yaml
  label: Fwozen Schedules API
  slug: fwozen-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fwozen-com/openapi/fwozen-com-schedules-api-openapi.yml
consequence_counts:
  physical: 1
  read: 48
  safety-critical: 6
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Fwozen Agentic Access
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
  method: DELETE
  path: /v1/branches/{branchId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/exceptions/{exceptionId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/freezes/{freezeId}/thaw-override
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/invitations/{invitationId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/repos/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 88
overview: 'Fwozen exposes 88 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 33 write, 1 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fwozen
provider_slug: fwozen-com
slug: fwozen-com-agentic-access
source_filename: fwozen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fwozen-com-api-keys-api-openapi.yml, openapi/fwozen-com-audit-api-openapi.yml,\n  openapi/fwozen-com-billing-api-openapi.yml, openapi/fwozen-com-branches-api-openapi.yml, openapi/fwozen-com-enforcement-api-openapi.yml,\n  openapi/fwozen-com-exceptions-api-openapi.yml, openapi/fwozen-com-freezes-api-openapi.yml,\n  openapi/fwozen-com-organizations-api-openapi.yml, openapi/fwozen-com-repositories-api-openapi.yml,\n  openapi/fwozen-com-schedules-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 88\n  by_action_class:\n    connected: 48\n    acting: 40\n  by_consequence:\n    read: 48\n    write: 33\n    safety-critical: 6\n    physical: 1\n  human_in_the_loop_required: 6\n\
  operations:\n- path: /v1/api-keys/scopes\n  method: get\n  operationId: listApiKeyScopes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{apiKeyId}/rotate\n  method: post\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{apiKeyId}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/audit\n  method: get\n  operationId: listAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - audit:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit/export\n  method: get\n  operationId: exportAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - audit:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/audit/actions\n  method: get\n  operationId: listAuditActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - audit:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/prices\n  method: get\n  operationId: listBillingPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId:\
  \ createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - billing:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: createPortalSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - billing:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/trial\n  method: post\n  operationId: startTrial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - billing:write\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/entitlements\n  method: get\n  operationId: getEntitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos/{repoId}/branches\n  method: get\n  operationId: listRepoBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos/{repoId}/branches\n  method: post\n  operationId: watchBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/repos/{repoId}/remote-branches\n  method: get\n  operationId: listRemoteBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/branches\n  method: get\n  operationId: listBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/branches/{branchId}\n  method: get\n  operationId: getBranch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/branches/{branchId}\n  method: patch\n  operationId: updateBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/branches/{branchId}\n  method: delete\n  operationId: unwatchBranch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/enforcement\n  method: get\n  operationId: getEnforcementSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement/branches/{branchId}\n  method: get\n  operationId: getEnforcementDetail\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement/branches/{branchId}/snippets\n  method: get\n  operationId: getEnforcementSnippets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement/verify\n  method: post\n  operationId: verifyEnforcement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enforcement/setup\n  method: post\n  operationId: setupEnforcement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enforcement/seed-check\n  method: post\n  operationId: seedCheckRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exceptions\n  method: get\n  operationId: listExceptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exception:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exceptions\n  method: post\n  operationId: grantException\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - exception:write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exceptions/{exceptionId}\n  method: get\n  operationId: getException\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exception:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exceptions/{exceptionId}/revoke\n  method: post\n  operationId: revokeException\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - exception:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/exception-requests\n  method: get\n  operationId: listExceptionRequests\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - exception:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exception-requests\n  method: post\n  operationId: requestException\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - exception:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exception-requests/{exceptionId}/decide\n  method: post\n  operationId: decideExceptionRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - exception:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scope/preview\n  method: post\n  operationId:\
  \ previewScope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freezes\n  method: post\n  operationId: createFreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - freeze:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/freezes\n  method: get\n  operationId: listFreezes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freezes/lift\n  method: post\n  operationId: liftFreezesByScope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - freeze:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/freezes/{freezeId}\n  method: get\n  operationId: getFreeze\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freezes/{freezeId}/targets\n  method: get\n  operationId: listFreezeTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freezes/{freezeId}/lift\n  method: post\n  operationId: liftFreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - freeze:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/freezes/{freezeId}/extend\n  method: post\n  operationId: extendFreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - freeze:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/freezes/{freezeId}/thaw-override\n  method: post\n  operationId: createThawOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - freeze:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/freezes/{freezeId}/retry\n  method: post\n  operationId: retryFreezeTargets\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - freeze:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/freeze-state\n  method: get\n  operationId: getFreezeState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/organizations\n  method: get\n  operationId: listMyOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onboarding\n\
  \  method: get\n  operationId: getOnboarding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onboarding/bootstrap\n  method: post\n  operationId: bootstrapOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/github/install-url\n  method: get\n  operationId: getGithubInstallUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/installations/status\n  method: get\n  operationId: getInstallationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/installations/claim\n  method: post\n  operationId: claimInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/current\n  method: get\n  operationId: getCurrentOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/current\n  method: patch\n  operationId: updateCurrentOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{userId}\n  method: patch\n  operationId: updateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{userId}\n  method: delete\n  operationId: removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invitations\n  method: get\n  operationId: listInvitations\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations\n  method: post\n  operationId: createInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invitations/{invitationId}\n  method: delete\n  operationId: revokeInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/invitations/pending\n  method: get\n  operationId: listPendingInvitations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations/preview\n  method: get\n  operationId: previewInvitation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invitations/{invitationId}/accept\n  method: post\n  operationId: acceptInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invitations/{invitationId}/link\n  method: get\n  operationId: getInvitationLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/overview\n  method: get\n  operationId:\
  \ getOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention\n  method: get\n  operationId: getAttention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos\n  method: get\n  operationId: listRepos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos/sync\n  method: post\n  operationId: syncRepos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/repos/enable\n  method: post\n  operationId: enableRepos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/repos/disable\n  method: post\n  operationId: disableRepos\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/repos/preview-glob\n  method: post\n  operationId: previewRepoGlob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos/{repoId}\n  method: get\n  operationId: getRepo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - repo:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/repos/{repoId}\n  method: patch\n  operationId: updateRepo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - repo:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/repos/{repoId}/pulls\n  method: get\n  operationId: listRepoPulls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pulls/lookup\n  method:\
  \ get\n  operationId: lookupPull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - freeze:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules\n  method: get\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - schedule:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/preview\n  method: post\n  operationId: previewScheduleDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/occurrences\n  method: get\n  operationId: listOccurrences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/calendar\n  method: get\n  operationId: getScheduleCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/import\n  method: post\n  operationId: importSchedules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{scheduleId}\n\
  \  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{scheduleId}\n  method: patch\n  operationId: updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - schedule:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{scheduleId}\n  method: delete\n  operationId: deleteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - schedule:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/schedules/{scheduleId}/preview\n  method: get\n  operationId: previewSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - schedule:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{scheduleId}/skip-next\n  method: post\n  operationId: skipNextOccurrence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - schedule:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{scheduleId}/run-now\n  method: post\n  operationId: runScheduleNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fwozen-com/agentic-access/fwozen-com-agentic-access.yml
summary_line: 88 operations · 40 acting · 6 human-in-the-loop
tags:
- GitHub
- code freeze
- merge freeze
- deploy gate
- Security
---
