---
acting_count: 105
action_class_counts:
  acting: 105
  connected: 83
api_specs:
- filename: blinkvm-dev-admin-api-openapi.yml
  format: yaml
  label: BlinkVM Admin API
  slug: blinkvm-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-admin-api-openapi.yml
- filename: blinkvm-dev-agent-api-openapi.yml
  format: yaml
  label: BlinkVM Agent API
  slug: blinkvm-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-agent-api-openapi.yml
- filename: blinkvm-dev-audit-api-openapi.yml
  format: yaml
  label: BlinkVM Audit API
  slug: blinkvm-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-audit-api-openapi.yml
- filename: blinkvm-dev-connections-api-openapi.yml
  format: yaml
  label: BlinkVM Connections API
  slug: blinkvm-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-connections-api-openapi.yml
- filename: blinkvm-dev-hosted-api-openapi.yml
  format: yaml
  label: BlinkVM Hosted API
  slug: blinkvm-dev-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-hosted-api-openapi.yml
- filename: blinkvm-dev-models-api-openapi.yml
  format: yaml
  label: BlinkVM Models API
  slug: blinkvm-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-models-api-openapi.yml
- filename: blinkvm-dev-openapi-json-api-openapi.yml
  format: yaml
  label: BlinkVM Openapi.json API
  slug: blinkvm-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-openapi-json-api-openapi.yml
- filename: blinkvm-dev-preview-api-openapi.yml
  format: yaml
  label: BlinkVM Preview API
  slug: blinkvm-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-preview-api-openapi.yml
- filename: blinkvm-dev-registries-api-openapi.yml
  format: yaml
  label: BlinkVM Registries API
  slug: blinkvm-dev-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-registries-api-openapi.yml
- filename: blinkvm-dev-sandboxes-api-openapi.yml
  format: yaml
  label: BlinkVM Sandboxes API
  slug: blinkvm-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sandboxes-api-openapi.yml
- filename: blinkvm-dev-secrets-api-openapi.yml
  format: yaml
  label: BlinkVM Secrets API
  slug: blinkvm-dev-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-secrets-api-openapi.yml
- filename: blinkvm-dev-sessions-api-openapi.yml
  format: yaml
  label: BlinkVM Sessions API
  slug: blinkvm-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sessions-api-openapi.yml
- filename: blinkvm-dev-sizes-api-openapi.yml
  format: yaml
  label: BlinkVM Sizes API
  slug: blinkvm-dev-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-sizes-api-openapi.yml
- filename: blinkvm-dev-snapshots-api-openapi.yml
  format: yaml
  label: BlinkVM Snapshots API
  slug: blinkvm-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-snapshots-api-openapi.yml
- filename: blinkvm-dev-templates-api-openapi.yml
  format: yaml
  label: BlinkVM Templates API
  slug: blinkvm-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-templates-api-openapi.yml
- filename: blinkvm-dev-tokens-api-openapi.yml
  format: yaml
  label: BlinkVM Tokens API
  slug: blinkvm-dev-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-tokens-api-openapi.yml
- filename: blinkvm-dev-usage-api-openapi.yml
  format: yaml
  label: BlinkVM Usage API
  slug: blinkvm-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-usage-api-openapi.yml
- filename: blinkvm-dev-volumes-api-openapi.yml
  format: yaml
  label: BlinkVM Volumes API
  slug: blinkvm-dev-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkvm-dev/openapi/blinkvm-dev-volumes-api-openapi.yml
consequence_counts:
  physical: 5
  read: 83
  safety-critical: 16
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 16
kind: agentic-access
layout: agentic-access
method: generated
name: BlinkVM Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/me
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/teams/{team}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/teams/{team}/installations/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/teams/{team}/invitations/{id}/resend
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/teams/{team}/keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/teams/{team}/members/{login}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/teams/{team}/sandboxes/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/trials/claim
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/trials/current/claim-link
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/admin/teams/{team}/tokens/{kid}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/sandboxes/{id}/ai-access
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sandboxes/{id}/processes/{pid}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sandboxes/{id}/ssh/{kid}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sessions/{session}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/tokens/{kid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/signup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/signup/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/teams/{team}/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/teams/{team}/billing/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/teams/{team}/installations/link
operation_count: 188
overview: 'BlinkVM exposes 188 API operations that an AI agent could call, of which 105 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 83 read, 84 write, 5 physical, and 16 safety-critical.


  16 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BlinkVM
provider_slug: blinkvm-dev
slug: blinkvm-dev-agentic-access
source_filename: blinkvm-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/blinkvm-dev-hosted-account-openapi.yml, openapi/blinkvm-dev-sandbox-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 188\n  by_action_class:\n    connected: 83\n    acting: 105\n  by_consequence:\n    read: 83\n    physical: 5\n    safety-critical: 16\n    write: 84\n  human_in_the_loop_required: 16\noperations:\n- path: /api/v1/pricing\n  method: get\n  operationId: hostedPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/signup\n  method: post\n  operationId: hostedAgentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/signup/verify\n  method: post\n  operationId: hostedAgentSignupVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/status\n  method: get\n  operationId: hostedAgentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: hostedMe\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: delete\n  operationId: hostedDeleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/keys/{id}\n  method: delete\n  operationId: hostedRevokeOwnKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams\n  method: get\n  operationId: hostedListTeams\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams\n  method: post\n  operationId: hostedCreateTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}\n  method: get\n  operationId: hostedGetTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}\n  method: patch\n  operationId: hostedUpdateTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/teams/{team}\n  method: delete\n  operationId: hostedDeleteTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams/{team}/members\n  method: get\n  operationId: hostedListMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/members\n  method: post\n  operationId: hostedAddMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/teams/{team}/members/{login}\n  method: delete\n  operationId: hostedRemoveMember\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams/{team}/keys\n  method: get\n  operationId: hostedListKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/keys\n  method: post\n  operationId: hostedCreateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/teams/{team}/keys/{id}\n  method: delete\n  operationId: hostedRevokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams/{team}/installations/link\n  method: post\n  operationId: hostedInstallLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/installations/connect\n  method: post\n  operationId: hostedConnectInstallation\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/installations\n  method: get\n  operationId: hostedListInstallations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/installations\n  method: post\n  operationId: hostedBindInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/installations/{id}\n  method: delete\n  operationId: hostedUnbindInstallation\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams/{team}/usage\n  method: get\n  operationId: hostedUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/billing\n  method: get\n  operationId: hostedBillingRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/billing/auto-reload\n  method: patch\n  operationId: hostedBillingAutoReloadUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/billing/checkout\n  method: post\n  operationId: hostedBillingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/billing/portal\n  method: post\n  operationId: hostedBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/invoices/{month}\n  method: get\n  operationId: hostedInvoice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/audit\n  method: get\n  operationId: hostedAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/device\n  method: post\n  operationId: hostedDeviceStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/device/token\n  method: post\n  operationId: hostedDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/ci/plan\n  method: get\n  operationId: hostedCiPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/savings\n  method: get\n  operationId: hostedSavings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandboxes\n  method: get\n  operationId: hostedListTeamSandboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandboxes\n  method: post\n  operationId: hostedCreateTeamSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}\n  method: delete\n  operationId: hostedKillTeamSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}\n  method: get\n  operationId: hostedReadTeamSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandbox-usage\n  method: get\n  operationId: hostedTeamSandboxUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/overview\n  method: get\n  operationId: hostedTeamOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/usage/daily\n  method: get\n  operationId: hostedTeamUsageDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandboxes/{id}/metrics\n  method: get\n  operationId: hostedTeamSandboxMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/templates\n  method: get\n  operationId: hostedTeamTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/teams/{team}/templates\n  method: post\n  operationId: hostedBuildTeamTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/templates/{name}\n  method: delete\n  operationId: hostedDeleteTeamTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/templates/{name}/logs\n  method: get\n  operationId: hostedTeamTemplateLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandboxes/{id}/pause\n  method: post\n  operationId: hostedTeamSandboxPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/resume\n  method: post\n  operationId: hostedTeamSandboxResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/recover\n  method: post\n  operationId: hostedTeamSandboxRecover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/timeout\n  method: post\n  operationId: hostedTeamSandboxTimeout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/preview-urls\n  method: post\n  operationId: hostedTeamSandboxPreviewUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/starter-credit\n\
  \  method: get\n  operationId: hostedStarterCreditRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/billing/coupons\n  method: post\n  operationId: hostedRedeemCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/invitations\n  method: get\n  operationId: hostedListInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/invitations\n  method: post\n  operationId: hostedCreateInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/invitations/{id}\n  method: delete\n  operationId: hostedCancelInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/invitations/{id}/resend\n  method: post\n  operationId: hostedResendInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/me/invitations\n\
  \  method: get\n  operationId: hostedMyInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/invitations/claim\n  method: post\n  operationId: hostedClaimInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/invitations/{id}/accept\n  method: post\n  operationId: hostedAcceptInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/invitations/{id}/decline\n  method: post\n\
  \  operationId: hostedDeclineInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/billing/details\n  method: get\n  operationId: hostedReadBillingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/billing/details\n  method: patch\n  operationId: hostedUpdateBillingDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/teams/{team}/invoices\n  method: get\n  operationId: hostedListInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans\n  method: get\n  operationId: hostedListPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/plan\n  method: post\n  operationId: hostedChangePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/fork\n  method: post\n  operationId: hostedTeamSandboxFork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/snapshot\n  method: post\n  operationId: hostedTeamSandboxSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/sandboxes/{id}/files\n  method: get\n  operationId: hostedTeamSandboxFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/sandboxes/{id}/files/download\n  method: get\n  operationId: hostedTeamSandboxFileDownload\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/snapshots\n  method: get\n  operationId: hostedTeamSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/snapshots/{name}\n  method: delete\n  operationId: hostedDeleteTeamSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/volumes\n  method: get\n  operationId: hostedTeamVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teams/{team}/volumes\n  method: post\n\
  \  operationId: hostedCreateTeamVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/volumes/{name}\n  method: delete\n  operationId: hostedDeleteTeamVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/teams/{team}/limits\n  method: get\n  operationId: hostedTeamLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trials/challenge\n  method: post\n  operationId: hostedTrialChallenge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trials\n  method: post\n  operationId: hostedTrialCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trials/current\n  method: get\n  operationId: hostedTrialStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trials/current/claim-link\n  method: post\n  operationId: hostedTrialClaimLink\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/trials/claim/preview\n  method: post\n  operationId: hostedTrialClaimPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trials/claim\n  method: post\n  operationId: hostedTrialClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/v1/auth/cli\n  method: post\n  operationId: hostedCliLoginStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/cli/token\n  method: post\n  operationId: hostedCliLoginToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokens\n  method: post\n  operationId: createChildToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokens\n  method: get\n  operationId: listChildTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/self\n  method: get\n  operationId: getTokenSelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{kid}\n  method: delete\n  operationId: revokeChildToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tokens/{kid}/rotate\n  method: post\n  operationId: rotateChildToken\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets\n  method: get\n  operationId: listTeamSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets/{name}\n  method: put\n  operationId: putTeamSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/{name}\n  method: delete\n  operationId: deleteTeamSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sizes\n  method: get\n  operationId: listSizes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session}\n  method: delete\n  operationId: revokeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit\n  method: get\n  operationId: listAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandboxes\n  method: post\n  operationId: createSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandboxes\n  method: get\n  operationId: listSandboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandboxes/{id}\n  method: get\n  operationId: getSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandboxes/{id}\n  method: patch\n  operationId: updateSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandboxes/{id}\n  method: delete\n  operationId: deleteSandbox\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandboxes/{id}/secrets\n  method: put\n  operationId: setSandboxSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandboxes/{id}/secrets\n  method: delete\n  operationId: deleteSandboxSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (54 KB total)\
  \ ---\n# Full source: https://artifacts.apis.io/blinkvm-dev/agentic-access/blinkvm-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/blinkvm-dev/agentic-access/blinkvm-dev-agentic-access.yml
summary_line: 188 operations · 105 acting · 16 human-in-the-loop
tags:
- Company
- Sandbox
- AI Agents
- GitHub Actions
- CI/CD
- Virtual Machines
- Firecracker
- MCP
- Developer Tools
- Cloud Infrastructure
---
