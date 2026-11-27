---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 42
api_specs:
- filename: aquanode-io-api-keys-api-openapi.yml
  format: yaml
  label: Aquanode API Keys API
  slug: aquanode-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-api-keys-api-openapi.yml
- filename: aquanode-io-audit-log-api-openapi.yml
  format: yaml
  label: Aquanode Audit Log API
  slug: aquanode-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-audit-log-api-openapi.yml
- filename: aquanode-io-billing-api-openapi.yml
  format: yaml
  label: Aquanode Billing API
  slug: aquanode-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-billing-api-openapi.yml
- filename: aquanode-io-credits-api-openapi.yml
  format: yaml
  label: Aquanode Credits API
  slug: aquanode-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-credits-api-openapi.yml
- filename: aquanode-io-deployments-api-openapi.yml
  format: yaml
  label: Aquanode Deployments API
  slug: aquanode-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-deployments-api-openapi.yml
- filename: aquanode-io-feedback-api-openapi.yml
  format: yaml
  label: Aquanode Feedback API
  slug: aquanode-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-feedback-api-openapi.yml
- filename: aquanode-io-jobs-api-openapi.yml
  format: yaml
  label: Aquanode Jobs API
  slug: aquanode-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-jobs-api-openapi.yml
- filename: aquanode-io-marketplace-api-openapi.yml
  format: yaml
  label: Aquanode Marketplace API
  slug: aquanode-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-marketplace-api-openapi.yml
- filename: aquanode-io-referrals-api-openapi.yml
  format: yaml
  label: Aquanode Referrals API
  slug: aquanode-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-referrals-api-openapi.yml
- filename: aquanode-io-setups-api-openapi.yml
  format: yaml
  label: Aquanode Setups API
  slug: aquanode-io-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-setups-api-openapi.yml
- filename: aquanode-io-snapshots-api-openapi.yml
  format: yaml
  label: Aquanode Snapshots API
  slug: aquanode-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-snapshots-api-openapi.yml
- filename: aquanode-io-teams-api-openapi.yml
  format: yaml
  label: Aquanode Teams API
  slug: aquanode-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-teams-api-openapi.yml
- filename: aquanode-io-user-settings-api-openapi.yml
  format: yaml
  label: Aquanode User Settings API
  slug: aquanode-io-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquanode-io/openapi/aquanode-io-user-settings-api-openapi.yml
consequence_counts:
  physical: 7
  read: 42
  safety-critical: 3
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Aquanode Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/teams/{teamId}/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /setups/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /snapshots/share/{token}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/plans/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/purchase/usd
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/close
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deployments/up
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /snapshots/{deploymentId}/create
operation_count: 79
overview: 'Aquanode exposes 79 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 27 write, 7 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aquanode
provider_slug: aquanode-io
slug: aquanode-io-agentic-access
source_filename: aquanode-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aquanode-io-api-keys-api-openapi.yml, openapi/aquanode-io-audit-log-api-openapi.yml,\n  openapi/aquanode-io-billing-api-openapi.yml, openapi/aquanode-io-credits-api-openapi.yml,\n  openapi/aquanode-io-deployments-api-openapi.yml, openapi/aquanode-io-feedback-api-openapi.yml,\n  openapi/aquanode-io-jobs-api-openapi.yml, openapi/aquanode-io-marketplace-api-openapi.yml,\n  openapi/aquanode-io-referrals-api-openapi.yml, openapi/aquanode-io-setups-api-openapi.yml,\n  openapi/aquanode-io-snapshots-api-openapi.yml, openapi/aquanode-io-teams-api-openapi.yml,\n  openapi/aquanode-io-user-settings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 79\n  by_action_class:\n    acting:\
  \ 37\n    connected: 42\n  by_consequence:\n    write: 27\n    read: 42\n    safety-critical: 3\n    physical: 7\n  human_in_the_loop_required: 3\noperations:\n- path: /api-keys/teams/{teamId}\n  method: post\n  operationId: postApiKeysTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/teams/{teamId}\n  method: get\n  operationId: getApiKeysTeamsByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/teams/{teamId}/{keyId}\n  method: delete\n  operationId: deleteApiKeysTeamsByTeamIdByKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api-keys/device/start\n  method: post\n  operationId: postApiKeysDeviceStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/device/token\n  method: post\n  operationId: postApiKeysDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/device/{userCode}\n  method: get\n  operationId: getApiKeysDeviceByUserCode\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/device/approve\n  method: post\n  operationId: postApiKeysDeviceApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/device/deny\n  method: post\n  operationId: postApiKeysDeviceDeny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit-log\n  method: get\n  operationId: getAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/history\n  method: get\n  operationId: getBillingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/details\n  method: get\n  operationId: getCreditsDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/purchase\n  method: post\n  operationId: postCreditsPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits/purchase/usd\n  method: post\n  operationId: postCreditsPurchaseUsd\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits/plans/checkout\n  method: post\n  operationId: postCreditsPlansCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits/plans/portal\n\
  \  method: get\n  operationId: getCreditsPlansPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments\n  method: get\n  operationId: getDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/{deploymentId}\n  method: get\n  operationId: getDeploymentsByDeploymentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/deploy\n  method: post\n  operationId: postDeploymentsDeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/up\n  method: post\n  operationId: postDeploymentsUp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/{deploymentId}/status\n  method: get\n  operationId: getDeploymentsByDeploymentIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deployments/close\n  method: post\n  operationId: postDeploymentsClose\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deployments/analytics\n  method: get\n  operationId: getDeploymentsAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: postFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  operationId: postJobs\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/runs\n  method: post\n  operationId: postJobsByIdRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}/runs/{runId}\n  method: get\n  operationId: getJobsByIdRunsByRunId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/cost-preview\n  method: get\n  operationId: getJobsCostPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/hardware-availability\n  method: get\n  operationId: getJobsHardwareAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace\n  method: get\n  operationId: getMarketplace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/cached\n  method: get\n  operationId: getMarketplaceCached\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/breakdown\n  method: get\n  operationId: getMarketplaceBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/provider-status\n\
  \  method: get\n  operationId: getMarketplaceProviderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/quick-picks\n  method: get\n  operationId: getMarketplaceQuickPicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/code\n  method: get\n  operationId: getReferralsCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/stats\n  method: get\n  operationId: getReferralsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/history\n  method: get\n  operationId: getReferralsHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/apply\n  method: post\n  operationId: postReferralsApply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setups/versions\n  method: get\n  operationId: getSetupsVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups/versions/public\n  method: get\n  operationId: getSetupsVersionsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups/versions/{id}\n  method: get\n  operationId: getSetupsVersionsById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups/versions/{id}\n  method: patch\n  operationId: patchSetupsVersionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setups/versions/{id}/deployments\n  method: get\n  operationId: getSetupsVersionsByIdDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups\n  method: get\n  operationId: getSetups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups\n  method: post\n\
  \  operationId: postSetups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setups/{id}\n  method: get\n  operationId: getSetupsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setups/{id}/start\n  method: post\n  operationId: postSetupsByIdStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setups/{id}/stop\n  method: post\n  operationId: postSetupsByIdStop\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /snapshots/deployments\n  method: get\n  operationId: getSnapshotsDeployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshots/history\n  method: get\n  operationId: getSnapshotsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshots/external\n  method: post\n  operationId: postSnapshotsExternal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/{deploymentId}/create\n  method: post\n  operationId: postSnapshotsByDeploymentIdCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/share\n  method: post\n  operationId: postSnapshotsShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/share/{token}\n  method: get\n  operationId: getSnapshotsShareByToken\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshots/shares\n  method: get\n  operationId: getSnapshotsShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshots/share/{token}/revoke\n  method: post\n  operationId: postSnapshotsShareByTokenRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /snapshots/webhook\n  method: post\n  operationId: postSnapshotsWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /snapshots/{source}/visibility\n  method: patch\n  operationId: patchSnapshotsBySourceVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: post\n  operationId: postTeams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /teams/default\n  method: get\n  operationId: getTeamsDefault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teamId}\n  method: get\n  operationId: getTeamsByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teamId}\n  method: delete\n  operationId: deleteTeamsByTeamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /settings\n  method: post\n  operationId: postSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: patch\n  operationId: patchSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/ssh-keys\n  method: get\n  operationId: getSettingsSshKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/ssh-keys\n  method: post\n  operationId: postSettingsSshKeys\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/ssh-keys/{keyId}\n  method: patch\n  operationId: patchSettingsSshKeysByKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/ssh-keys/{keyId}\n  method: delete\n  operationId: deleteSettingsSshKeysByKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /settings/ssh-keys/{keyId}/share\n  method: patch\n  operationId: patchSettingsSshKeysByKeyIdShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/connections\n  method: get\n  operationId: getSettingsConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/connections\n  method: post\n  operationId: postSettingsConnections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /settings/integration-configs\n  method: get\n  operationId: getSettingsIntegrationConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/integration-configs\n  method: post\n  operationId: postSettingsIntegrationConfigs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/integration-configs/managed-storage\n  method: get\n  operationId: getSettingsIntegrationConfigsManagedStorage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/preset-scripts\n  method: get\n  operationId: getSettingsPresetScripts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/preset-scripts\n  method: post\n  operationId: postSettingsPresetScripts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aquanode-io/agentic-access/aquanode-io-agentic-access.yml
summary_line: 79 operations · 37 acting · 3 human-in-the-loop
tags:
- GPU Hosting
- AI Cloud Platform
- Machine Learning Infrastructure
- AI Model Training
---
