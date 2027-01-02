---
acting_count: 57
action_class_counts:
  acting: 57
  connected: 45
api_specs:
- filename: oakallow-io-activity-api-openapi.yml
  format: yaml
  label: oakallow Activity API
  slug: oakallow-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-activity-api-openapi.yml
- filename: oakallow-io-approvals-api-openapi.yml
  format: yaml
  label: oakallow Approvals API
  slug: oakallow-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-approvals-api-openapi.yml
- filename: oakallow-io-billing-api-openapi.yml
  format: yaml
  label: oakallow Billing API
  slug: oakallow-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-billing-api-openapi.yml
- filename: oakallow-io-executions-api-openapi.yml
  format: yaml
  label: oakallow Executions API
  slug: oakallow-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-executions-api-openapi.yml
- filename: oakallow-io-internal-api-openapi.yml
  format: yaml
  label: oakallow Internal API
  slug: oakallow-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-internal-api-openapi.yml
- filename: oakallow-io-keyless-api-openapi.yml
  format: yaml
  label: oakallow Keyless API
  slug: oakallow-io-keyless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-keyless-api-openapi.yml
- filename: oakallow-io-methods-api-openapi.yml
  format: yaml
  label: oakallow Methods API
  slug: oakallow-io-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-methods-api-openapi.yml
- filename: oakallow-io-oakguard-api-openapi.yml
  format: yaml
  label: oakallow Oak Guard API
  slug: oakallow-io-oakguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-oakguard-api-openapi.yml
- filename: oakallow-io-organizations-api-openapi.yml
  format: yaml
  label: oakallow Organizations API
  slug: oakallow-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-organizations-api-openapi.yml
- filename: oakallow-io-partners-api-openapi.yml
  format: yaml
  label: oakallow Partners API
  slug: oakallow-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-partners-api-openapi.yml
- filename: oakallow-io-permissionrules-api-openapi.yml
  format: yaml
  label: oakallow Permission Rules API
  slug: oakallow-io-permissionrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissionrules-api-openapi.yml
- filename: oakallow-io-permissions-api-openapi.yml
  format: yaml
  label: oakallow Permissions API
  slug: oakallow-io-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissions-api-openapi.yml
- filename: oakallow-io-resources-api-openapi.yml
  format: yaml
  label: oakallow Resources API
  slug: oakallow-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-resources-api-openapi.yml
- filename: oakallow-io-status-api-openapi.yml
  format: yaml
  label: oakallow Status API
  slug: oakallow-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-status-api-openapi.yml
- filename: oakallow-io-tenants-api-openapi.yml
  format: yaml
  label: oakallow Tenants API
  slug: oakallow-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tenants-api-openapi.yml
- filename: oakallow-io-tokens-api-openapi.yml
  format: yaml
  label: oakallow Tokens API
  slug: oakallow-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tokens-api-openapi.yml
- filename: oakallow-io-tools-api-openapi.yml
  format: yaml
  label: oakallow Tools API
  slug: oakallow-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tools-api-openapi.yml
consequence_counts:
  physical: 3
  read: 45
  safety-critical: 2
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: oakallow Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /partner/v1/authorities/{authority_id}/servers/{server_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tools/{id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /oauth/federation-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/v1/authorities/{authority_id}/contacts/{contact}/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/internal/storage-charge
operation_count: 102
overview: 'oakallow exposes 102 API operations that an AI agent could call, of which 57 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 52 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: oakallow
provider_slug: oakallow-io
slug: oakallow-io-agentic-access
source_filename: oakallow-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/oakallow-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 102\n  by_action_class:\n    acting: 57\n    connected: 45\n  by_consequence:\n    write: 52\n    read: 45\n    safety-critical: 2\n    physical: 3\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/permissions/check\n  method: post\n  operationId: checkPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permissions/check/dry-run\n  method: post\n  operationId:\
  \ checkPermissionDryRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/request\n  method: post\n  operationId: requestApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/pending\n  method: get\n  operationId: listPendingApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/{id}\n  method: get\n  operationId: getApproval\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/approvals/{id}/decide\n  method: post\n  operationId: decideApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/{id}/external-decide\n  method: post\n  operationId: externalDecideApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/approvals/{id}/cancel\n  method: post\n  operationId: cancelApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokens/mint\n  method: post\n  operationId: mintRunToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions/log\n  method: post\n  operationId: logExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/executions\n  method: get\n  operationId: listExecutions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools\n  method: post\n  operationId: createTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/{id}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/{id}\n  method: put\n  operationId:\
  \ updateTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/{id}\n  method: delete\n  operationId: deleteTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/{id}/approve\n  method: post\n  operationId: approveTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/{id}/disable\n  method: post\n  operationId: disableTool\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tools/{id}/validate\n  method: post\n  operationId: validateToolParams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/bulk\n  method: post\n  operationId: bulkUpsertTools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/seed\n  method: post\n  operationId: seedTools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: post\n  operationId: createOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: get\n  operationId: listOrgs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}\n  method: get\n  operationId: getOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}\n  method: put\n  operationId: updateOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/webhook\n  method: get\n  operationId: getOrgWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/orgs/{org_id}/webhook\n  method: put\n  operationId: setOrgWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/tenants\n  method: post\n  operationId: createTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/tenants\n  method: get\n  operationId: listTenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/tenants/{tenant_id}\n  method: get\n  operationId: getTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/tenants/{tenant_id}\n  method: put\n  operationId: updateTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/tenants/{tenant_id}\n  method: delete\n  operationId: deleteTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/resources\n  method: post\n  operationId: createResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/resources\n  method: get\n  operationId: listResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/resources/{resource_id}\n  method: delete\n  operationId: deleteResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/resources/bulk\n  method: post\n  operationId: bulkCreateResources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/methods\n  method: post\n  operationId: createMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/methods\n  method: get\n  operationId: listMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/agents\n  method: get\n  operationId: listOrgAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/agents/{agent_id}/targets\n  method: get\n  operationId: getAgentTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/agents/{agent_id}/targets\n  method: put\n  operationId: setAgentTargets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/methods/bulk\n  method: post\n  operationId: bulkCreateMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/methods/{name}\n  method: delete\n  operationId: deleteMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permissions/rules\n  method:\
  \ post\n  operationId: createPermissionRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permissions/rules\n  method: get\n  operationId: listPermissionRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - oakallow:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/permissions/rules/{id}\n  method: delete\n  operationId: deletePermissionRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/permissions/rules/bulk\n  method: post\n  operationId: bulkUpsertPermissionRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/permissions/rules/sync\n  method: post\n  operationId: syncPermissionRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - oakallow:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/balance\n  method: get\n  operationId: getBillingBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/transactions\n  method: get\n  operationId: listBillingTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/statements\n  method: get\n  operationId: listBillingStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/statements/{period}\n  method: get\n  operationId: getBillingStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/usage\n  method: get\n  operationId: getBillingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity/summary\n\
  \  method: get\n  operationId: getActivitySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/internal/storage-charge\n  method: post\n  operationId: internalStorageCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/workload-token\n  method: post\n  operationId: exchangeWorkloadToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /federation/.well-known/openid-configuration\n\
  \  method: get\n  operationId: getFederationDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /federation/jwks.json\n  method: get\n  operationId: getFederationJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/federation-token\n  method: post\n  operationId: issueFederationToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status/{component}\n  method: get\n  operationId: getComponentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: readinessCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauthProtectedResourceMetadata\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oakguard/authorize\n  method: post\n  operationId: oakguardAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oakguard/complete\n  method: post\n  operationId: oakguardComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oakguard/status\n  method: post\n  operationId: oakguardStatus\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}\n  method: get\n  operationId: getAuthority\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}\n  method: patch\n  operationId: updateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/partner\n  method: get\n  operationId: getAuthorityPartner\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/customers\n  method: get\n  operationId: listAuthorityCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/events\n  method: get\n  operationId: listAuthorityEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/contacts\n  method: get\n  operationId: getAuthorityContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/contacts/{contact}\n  method: post\n  operationId: changeAuthorityContact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/contacts/{contact}\n  method: delete\n  operationId: cancelAuthorityContactChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/contacts/{contact}/confirm\n  method: post\n  operationId: confirmAuthorityContactChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/contacts/{contact}/resend\n  method: post\n  operationId: resendAuthorityContactCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/domain-verification\n  method: post\n  operationId: issueAuthorityDomainRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/domain-verification/check\n  method: post\n  operationId: checkAuthorityDomainRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/workloads\n  method: get\n  operationId: listAuthorityWorkloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/workloads\n  method: post\n  operationId: addAuthorityWorkload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/workloads/{workload_id}\n  method: patch\n  operationId: updateAuthorityWorkload\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/workloads/{workload_id}\n  method: delete\n  operationId: removeAuthorityWorkload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/servers\n  method: get\n  operationId: listPublishedServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/servers\n  method: post\n  operationId:\
  \ addPublishedServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}\n  method: get\n  operationId: getPublishedServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}\n  method: patch\n  operationId: updatePublishedServer\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /partner/v1/authorities/{authority_id}/servers/{server_id}\n  method: delete\n  operationId: removePublishedServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/impact\n  method: get\n  operationId: previewPublishedServerImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/sync\n  method: post\n  operationId: syncPublishedServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/sign-in\n  method: post\n  operationId: signInPublishedServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/hold\n  method: post\n  operationId: decidePublishedServerHold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/tools\n  method: get\n  operationId: listPublishedTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/servers/{server_id}/tools\n  method: patch\n  operationId: updatePublishedTools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/retire\n  method: get\n  operationId: previewRetireAuthority\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/grants\n  method: get\n  operationId: listAuthorityGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/v1/authorities/{authority_id}/grants\n  method:\
  \ put\n  operationId: replaceAuthorityGrants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/grants/remove\n  method: post\n  operationId: removeAuthorityGrants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/grants/email/{email}\n  method: put\n  operationId: putAuthorityGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/grants/email/{email}\n  method: delete\n  operationId: deleteAuthorityGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/v1/authorities/{authority_id}/credit-status\n  method: get\n  operationId: getCustomerCreditStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oakallow-io/agentic-access/oakallow-io-agentic-access.yml
summary_line: 102 operations · 57 acting · 2 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Security
- MCP
- Approvals
- Human-in-the-loop
- Authorization
- Audit
---
