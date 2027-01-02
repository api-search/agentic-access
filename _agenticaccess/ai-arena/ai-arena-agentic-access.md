---
acting_count: 134
action_class_counts:
  acting: 134
  connected: 114
api_specs:
- filename: ai-arena-billing-api-openapi.yml
  format: yaml
  label: AI Arena Billing API
  slug: ai-arena-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-billing-api-openapi.yml
- filename: ai-arena-catalog-api-openapi.yml
  format: yaml
  label: AI Arena Catalog API
  slug: ai-arena-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-catalog-api-openapi.yml
- filename: ai-arena-clusters-api-openapi.yml
  format: yaml
  label: AI Arena Clusters API
  slug: ai-arena-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-clusters-api-openapi.yml
- filename: ai-arena-connections-api-openapi.yml
  format: yaml
  label: AI Arena Connections API
  slug: ai-arena-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-connections-api-openapi.yml
- filename: ai-arena-contact-api-openapi.yml
  format: yaml
  label: AI Arena Contact API
  slug: ai-arena-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-contact-api-openapi.yml
- filename: ai-arena-evaluations-api-openapi.yml
  format: yaml
  label: AI Arena Evaluations API
  slug: ai-arena-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-evaluations-api-openapi.yml
- filename: ai-arena-hub-api-openapi.yml
  format: yaml
  label: AI Arena Hub API
  slug: ai-arena-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-hub-api-openapi.yml
- filename: ai-arena-identity-api-openapi.yml
  format: yaml
  label: AI Arena Identity API
  slug: ai-arena-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-identity-api-openapi.yml
- filename: ai-arena-integrations-api-openapi.yml
  format: yaml
  label: AI Arena Integrations API
  slug: ai-arena-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-integrations-api-openapi.yml
- filename: ai-arena-organizations-api-openapi.yml
  format: yaml
  label: AI Arena Organizations API
  slug: ai-arena-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-organizations-api-openapi.yml
- filename: ai-arena-platform-api-openapi.yml
  format: yaml
  label: AI Arena Platform API
  slug: ai-arena-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-platform-api-openapi.yml
- filename: ai-arena-presets-api-openapi.yml
  format: yaml
  label: AI Arena Presets API
  slug: ai-arena-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-presets-api-openapi.yml
- filename: ai-arena-projects-api-openapi.yml
  format: yaml
  label: AI Arena Projects API
  slug: ai-arena-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-projects-api-openapi.yml
- filename: ai-arena-registry-api-openapi.yml
  format: yaml
  label: AI Arena Registry API
  slug: ai-arena-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-registry-api-openapi.yml
- filename: ai-arena-system-api-openapi.yml
  format: yaml
  label: AI Arena System API
  slug: ai-arena-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-arena/openapi/ai-arena-system-api-openapi.yml
consequence_counts:
  physical: 4
  read: 114
  safety-critical: 15
  write: 115
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 15
kind: agentic-access
layout: agentic-access
method: generated
name: AI Arena Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/clusters/{id}/credentials
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/clusters/{id}/offers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/password-reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/session
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/sessions/revoke-others
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/sessions/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organization/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organization/invitations/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/platform/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/platform/clusters/{id}/offers
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/platform/clusters/{id}/workloads-stopped
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/platform/probe-runs/cancellations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/platform/registry/publish-grants/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/repos/{path}/variants/{key}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evaluations/{id}/refreshes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/platform/billing/invoices/{id}/issue
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/platform/billing/invoices/{id}/void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/platform/organizations
operation_count: 248
overview: 'AI Arena exposes 248 API operations that an AI agent could call, of which 134 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 114 read, 115 write, 4 physical, and 15 safety-critical.


  15 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI Arena
provider_slug: ai-arena
slug: ai-arena-agentic-access
source_filename: ai-arena-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/ai-arena-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 248\n  by_action_class:\n    connected: 114\n    acting: 134\n  by_consequence:\n    read: 114\n    write: 115\n    safety-critical: 15\n    physical: 4\n  human_in_the_loop_required: 15\noperations:\n- path: /livez\n  method: get\n  operationId: getLiveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: getReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /version\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/organizations\n  method: get\n  operationId: listMyOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/organizations\n  method: post\n  operationId: createMyOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/password-reset\n  method: post\n  operationId: requestMyPasswordReset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/identities\n  method: get\n  operationId: listMyIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/profile\n  method: patch\n  operationId: updateMyProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/sessions\n  method: get\n  operationId: listMySessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/sessions/revoke-others\n  method: post\n  operationId: revokeMyOtherSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/sessions/{id}\n  method: delete\n  operationId: revokeMySession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organization/replay-policy\n  method: put\n  operationId: setOrganizationReplayPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/prerelease-policy\n  method: put\n  operationId: setOrganizationPrereleasePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/output-storage-policy\n  method: put\n  operationId:\
  \ setOrganizationOutputStoragePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/credential-env-policy\n  method: put\n  operationId: setOrganizationCredentialEnvPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/probe-policy\n  method: put\n  operationId: setOrganizationProbePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/research-contribution\n  method: put\n  operationId: setOrganizationResearchContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization\n  method: get\n  operationId: getCurrentOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/billing\n  method: get\n  operationId: getOrganizationBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/billing/invoices/{id}\n  method: get\n  operationId:\
  \ getOrganizationInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/billing/usage\n  method: get\n  operationId: getOrganizationBillingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/members\n  method: get\n  operationId: listOrganizationMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/members/{id}\n  method: get\n  operationId: getOrganizationMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization/members/{id}\n  method: patch\n  operationId: updateOrganizationMemberRole\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/members/{id}\n  method: delete\n  operationId: removeOrganizationMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/invitations\n  method: post\n  operationId: inviteOrganizationMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/organization/invitations/{id}\n  method: delete\n  operationId: revokeOrganizationInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organization/invitations/{id}/resend\n  method: post\n  operationId: resendOrganizationInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/api-keys\n  method: get\n  operationId: listOrganizationAPIKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/organization/api-keys\n  method: post\n  operationId: createOrganizationAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization/api-keys/{id}\n  method: delete\n  operationId: deleteOrganizationAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organization/audit-events\n  method: get\n  operationId: listOrganizationAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/api-keys\n  method: get\n  operationId: listPersonalAPIKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/api-keys\n  method: post\n  operationId: createPersonalAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/api-keys/{id}\n  method: delete\n  operationId: deletePersonalAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/me/audit-events\n  method: get\n  operationId: listMyAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/session\n  method: delete\n  operationId: revokeCurrentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/platform/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/organizations\n  method: post\n  operationId: provisionOrganization\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/organizations/{workosOrganizationId}\n  method: patch\n  operationId: renameOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/users\n  method: get\n  operationId: listPlatformUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations\n  method: get\n  operationId: listLinkedOrganizations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}\n  method: get\n  operationId: getLinkedOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}\n  method: delete\n  operationId: deleteLinkedOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/usage\n  method: get\n  operationId: getLinkedOrganizationUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}/billing\n  method: get\n  operationId: getLinkedOrganizationBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}/billing/usage\n  method: get\n  operationId: getLinkedOrganizationBillingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}/billing-account\n  method: put\n  operationId: setLinkedOrganizationBillingAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/credits\n\
  \  method: post\n  operationId: addLinkedOrganizationCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/access\n  method: get\n  operationId: getLinkedOrganizationAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}/pause-exemption\n  method: put\n  operationId: setLinkedOrganizationPauseExemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/platform/linked-organizations/{id}/shared-cluster-image-mirror\n  method: put\n  operationId: setLinkedOrganizationSharedClusterImageMirror\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/registry-namespace\n  method: put\n  operationId: setLinkedOrganizationRegistryNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/research-contribution\n  method: put\n  operationId: setLinkedOrganizationResearchContribution\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/offboarding\n  method: post\n  operationId: startLinkedOrganizationOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/offboarding\n  method: delete\n  operationId: cancelLinkedOrganizationOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/freeze\n  method: post\n  operationId: freezeLinkedOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/freeze\n  method: delete\n  operationId: unfreezeLinkedOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/linked-organizations/{id}/invitations\n  method: get\n  operationId: listLinkedOrganizationInvitations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/linked-organizations/{id}/invitations\n  method: post\n  operationId: inviteLinkedOrganizationAdmin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/organizations/{workosOrganizationId}/access\n  method: post\n  operationId: setOrganizationAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/organizations/{workosOrganizationId}/logo\n  method: put\n  operationId: uploadOrganizationLogo\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/organizations/{workosOrganizationId}/logo\n  method: delete\n  operationId: deleteOrganizationLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/organizations/{workosOrganizationId}/limits\n  method: put\n  operationId: setOrganizationLimits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/contact-submissions\n  method: get\n  operationId: listContactSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/contact-submissions/{id}/handled\n  method: post\n  operationId: setContactSubmissionHandled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/contact-submissions/{id}/lead\n  method: post\n  operationId: setContactSubmissionLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/contact-submissions/{id}/grant\n  method: post\n  operationId: grantAccessRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access-requests\n  method: get\n  operationId: listAccessRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-requests\n  method: post\n  operationId: createAccessRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/contact\n  method: post\n  operationId: submitContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/settings\n  method: get\n  operationId: getPlatformSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform/settings\n  method: put\n  operationId: setPlatformSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/platform/settings/cell-version-requirement\n  method: put\n  operationId: setCellVersionRequirement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/platform/settings/cell-version-requirement\n  method: delete\n  operationId: clearCellVersionRequirement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/artifact-links\n  method: post\n  operationId: createEvaluationArtifactLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/artifact-link-batches\n  method: post\n  operationId: createEvaluationArtifactLinkBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations\n  method: get\n  operationId: listEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations\n  method: post\n  operationId: createEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluation-previews\n  method: post\n  operationId: previewEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluation-imports\n  method: post\n  operationId: importEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluation-sweeps\n  method: get\n  operationId: listEvaluationSweeps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluation-sweeps\n  method: post\n  operationId:\
  \ createEvaluationSweep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluation-sweeps/{id}\n  method: get\n  operationId: getEvaluationSweep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/trash\n  method: get\n  operationId: listEvaluationTrash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}\n  method: get\n  operationId: getEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}\n\
  \  method: patch\n  operationId: updateEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}\n  method: delete\n  operationId: deleteEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/charge\n  method: get\n  operationId: getEvaluationCharge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/restore\n  method: post\n  operationId: restoreEvaluation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/cancellations\n  method: post\n  operationId: cancelEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/retries\n  method: post\n  operationId: retryEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/evaluations/{id}/refreshes\n  method: post\n  operationId: refreshEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/artifact-republishes\n  method: post\n  operationId: republishEvaluationArtifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations/{id}/workloads\n  method: get\n  operationId: listEvaluationWorkloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/episodes\n  method: get\n  operationId: listEvaluationEpisodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/logs\n  method: get\n  operationId: listEvaluationLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/telemetry\n  method: get\n  operationId: getEvaluationTelemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/telemetry/buckets\n  method: get\n  operationId: getEvaluationTelemetryBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/evaluations/{id}/artifacts\n  method: get\n  operationId: listEvaluationArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/metrics\n  method: get\n  operationId: listEvaluationMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/scores\n  method: get\n  operationId: getEvaluationScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}/diagnosis\n  method: get\n  operationId: getEvaluationDiagnosis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at\
  \ 32 KB (73 KB total) ---\n# Full source: https://artifacts.apis.io/ai-arena/agentic-access/ai-arena-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ai-arena/agentic-access/ai-arena-agentic-access.yml
summary_line: 248 operations · 134 acting · 15 human-in-the-loop
tags:
- Company
- Gaming
- Web3
- Artificial Intelligence
- Reinforcement Learning
- Machine Learning
- gRPC
- SDK
- Developer Tools
---
