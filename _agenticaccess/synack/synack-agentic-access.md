---
acting_count: 76
action_class_counts:
  acting: 76
  connected: 68
api_specs:
- filename: synack-assessment-groups-api-openapi.yml
  format: yaml
  label: Synack Assessment Groups API
  slug: synack-assessment-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-assessment-groups-api-openapi.yml
- filename: synack-assessment-lifecycle-api-openapi.yml
  format: yaml
  label: Synack Assessment Lifecycle API
  slug: synack-assessment-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-assessment-lifecycle-api-openapi.yml
- filename: synack-assessments-api-openapi.yml
  format: yaml
  label: Synack Assessments API
  slug: synack-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-assessments-api-openapi.yml
- filename: synack-asset-relationships-api-openapi.yml
  format: yaml
  label: Synack Asset Relationships API
  slug: synack-asset-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-asset-relationships-api-openapi.yml
- filename: synack-assetproviders-api-openapi.yml
  format: yaml
  label: Synack Assetproviders API
  slug: synack-assetproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-assetproviders-api-openapi.yml
- filename: synack-assets-api-openapi.yml
  format: yaml
  label: Synack Assets API
  slug: synack-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-assets-api-openapi.yml
- filename: synack-comments-api-openapi.yml
  format: yaml
  label: Synack Comments API
  slug: synack-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-comments-api-openapi.yml
- filename: synack-credentials-api-openapi.yml
  format: yaml
  label: Synack Credentials API
  slug: synack-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-credentials-api-openapi.yml
- filename: synack-external-relationships-api-openapi.yml
  format: yaml
  label: Synack External Relationships API
  slug: synack-external-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-external-relationships-api-openapi.yml
- filename: synack-health-api-openapi.yml
  format: yaml
  label: Synack Health API
  slug: synack-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-health-api-openapi.yml
- filename: synack-hosts-api-openapi.yml
  format: yaml
  label: Synack Hosts API
  slug: synack-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-hosts-api-openapi.yml
- filename: synack-missions-api-openapi.yml
  format: yaml
  label: Synack Missions API
  slug: synack-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-missions-api-openapi.yml
- filename: synack-patch-verifications-api-openapi.yml
  format: yaml
  label: Synack Patch Verifications API
  slug: synack-patch-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-patch-verifications-api-openapi.yml
- filename: synack-seeds-api-openapi.yml
  format: yaml
  label: Synack Seeds API
  slug: synack-seeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-seeds-api-openapi.yml
- filename: synack-suspected-vulnerabilities-api-openapi.yml
  format: yaml
  label: Synack Suspected Vulnerabilities API
  slug: synack-suspected-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-suspected-vulnerabilities-api-openapi.yml
- filename: synack-tags-api-openapi.yml
  format: yaml
  label: Synack Tags API
  slug: synack-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-tags-api-openapi.yml
- filename: synack-tests-api-openapi.yml
  format: yaml
  label: Synack Tests API
  slug: synack-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-tests-api-openapi.yml
- filename: synack-users-api-openapi.yml
  format: yaml
  label: Synack Users API
  slug: synack-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-users-api-openapi.yml
- filename: synack-vulnerabilities-api-openapi.yml
  format: yaml
  label: Synack Vulnerabilities API
  slug: synack-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-vulnerabilities-api-openapi.yml
- filename: synack-vulnerability-statuses-api-openapi.yml
  format: yaml
  label: Synack Vulnerability Statuses API
  slug: synack-vulnerability-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-vulnerability-statuses-api-openapi.yml
- filename: synack-mobile-apps-api-openapi.yml
  format: yaml
  label: Synack Mobile Apps API
  slug: synack-mobile-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-mobile-apps-api-openapi.yml
- filename: synack-web-apps-api-openapi.yml
  format: yaml
  label: Synack Web Apps API
  slug: synack-web-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synack/openapi/synack-web-apps-api-openapi.yml
consequence_counts:
  read: 68
  safety-critical: 1
  write: 75
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Synack Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/listings/{listingUid}/reset-scope-rules
operation_count: 144
overview: 'Synack exposes 144 API operations that an AI agent could call, of which 76 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 68 read, 75 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Synack
provider_slug: synack
slug: synack-agentic-access
source_filename: synack-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/synack-assessment-groups-api-openapi.yml, openapi/synack-assessment-lifecycle-api-openapi.yml,\n  openapi/synack-assessments-api-openapi.yml, openapi/synack-asset-relationships-api-openapi.yml,\n  openapi/synack-assetproviders-api-openapi.yml, openapi/synack-assets-api-openapi.yml, openapi/synack-comments-api-openapi.yml,\n  openapi/synack-credentials-api-openapi.yml, openapi/synack-external-relationships-api-openapi.yml,\n  openapi/synack-health-api-openapi.yml, openapi/synack-hosts-api-openapi.yml, openapi/synack-missions-api-openapi.yml,\n  openapi/synack-mobile-apps-api-openapi.yml, openapi/synack-patch-verifications-api-openapi.yml,\n  openapi/synack-seeds-api-openapi.yml, openapi/synack-suspected-vulnerabilities-api-openapi.yml,\n  openapi/synack-tags-api-openapi.yml, openapi/synack-tests-api-openapi.yml, openapi/synack-users-api-openapi.yml,\n  openapi/synack-vulnerabilities-api-openapi.yml, openapi/synack-vulnerability-statuses-api-openapi.yml,\n\
  \  openapi/synack-web-apps-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 144\n  by_action_class:\n    connected: 68\n    acting: 76\n  by_consequence:\n    read: 68\n    write: 75\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/assessment-groups/{assessmentGroupId}/members\n  method: get\n  operationId: listAssessmentGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assessment-groups/{assessmentGroupId}/members/batchAdd\n  method: post\n  operationId: batchAddAssessmentGroupMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assessment-groups/{assessmentGroupId}/members/batchRemove\n  method: post\n  operationId: batchRemoveAssessmentGroupMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assessment_groups\n  method: get\n  operationId: getAssessmentGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assessment_groups/{id}\n  method: get\n  operationId: getAssessmentGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationUid}/assessments/{assessmentUid}/pause\n  method: post\n  operationId: pauseAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationUid}/assessments/{assessmentUid}/resume\n  method: post\n  operationId: resumeAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{listingUid}/assets/{assetUid}\n  method: put\n  operationId: putListingAsset\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{listingUid}/assets/{assetUid}\n  method: delete\n  operationId: deleteListingAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{listingUid}/assets\n  method: patch\n  operationId: patchListingAssets\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{listingUid}/assets\n  method: delete\n  operationId: deleteListingAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/organizations/{organizationUid}/listings/{listingUid}/gateways\n  method: patch\n  operationId: patchListingGateways\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{listingUid}/reset-scope-rules\n  method: put\n  operationId: putListingAssetsResetScopeRules\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/assessments\n  method: get\n  operationId: getAssessments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assessments/{id}\n  method: get\n  operationId: getAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assessments/{id}/testing_hours\n  method: get\n  operationId: getAssessmentTestingHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assessments/{id}/updates\n  method: post\n  operationId: postV1AssessmentsByIdUpdates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/organizations/{organizationUid}/assessments\n  method: get\n  operationId: getOrganizationAssessments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/organizations/{organizationUid}/assessments\n  method: post\n  operationId: createOrganizationAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/organizations/{organizationUid}/assessments/{assessmentUid}/stats\n  method: get\n  operationId: getAssessmentStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/asset-relationships\n  method: post\n  operationId: postAssetRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/asset-relationships/{assetRelationshipUid}\n  method: patch\n  operationId: patchAssetRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/asset-relationships/{assetRelationshipUid}\n  method: delete\n  operationId: deleteAssetRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{org_uid}/assets/providers\n  method: get\n  operationId: getAssetProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bulk/assets\n  method: post\n  operationId: postAssetBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v2/bulk/assets/lifecycle-state:update\n  method: post\n  operationId: bulkUpdateAssetLifecycleState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bulk/assets/criticality:update\n  method: post\n  operationId: bulkUpdateAssetCriticality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v2/assets\n  method: get\n  operationId: getAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_scan_gr\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets\n  method: post\n  operationId: postAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/whois\n  method: get\n  operationId: getWHOIS\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n\
  \    - asset_scan_gr\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/whois\n  method: put\n  operationId: putWHOIS\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_scan_gr\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}\n  method: patch\n  operationId: patchAsset\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/related-assets\n  method: get\n  operationId: getRelatedAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_scan_gr\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/tools/burp/target-scope.json\n  method: get\n  operationId: getBurpTargetScopeForAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/ports/{portNumber}/{portProtocol}\n  method: get\n  operationId: getHostPort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/asset-stats\n  method: get\n  operationId: getAssetStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n\
  \    - asset_lr\n    - asset_or\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/organizations/{organizationUid}/discovered-assets\n  method: get\n  operationId: getDiscoveredAssetSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_scan_gr\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/{asset_uid}/ports\n  method: get\n  operationId: getAssetPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/{asset_uid}/whois\n  method: get\n  operationId: getAssetWhois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/detail/{asset_uid}\n  method: get\n  operationId:\
  \ getAssetDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/list\n  method: get\n  operationId: getAssetList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/ports\n  method: get\n  operationId: getAssetPortsByOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/assets/count\n  method: get\n  operationId: getAssetsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/assets/any_scan\n  method: get\n  operationId: getLastAssetsScan\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/assets/last_tested\n  method: get\n  operationId: getLastTestedCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/assets/latest\n  method: get\n  operationId: getMostRecentlyAddedAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/ips/vulnerable\n  method: get\n  operationId: getTopVulnerableIPs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/ports/unique\n  method: get\n  operationId: getTopUniquePorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/metrics/ports/vulnerable\n  method: get\n  operationId: getTopVulnerablePorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{org_uid}/assets/gateways\n  method: get\n  operationId: getAssetGateways\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vulnerabilities/{vulnerability_id}/comments\n  method: get\n  operationId: getVulnerabilityComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vulnerabilities/{vulnerability_id}/comments\n  method: post\n  operationId: createVulnerabilityComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-role-credentials/{credentialUid}\n  method: patch\n  operationId: patchUserRoleCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-role-credentials/{credentialUid}/assigned-users/{userUid}\n  method: put\n  operationId: putUserRoleCredentialUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n\
  \    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-role-credentials/{credentialUid}/assigned-users/{userUid}\n  method: delete\n  operationId: deleteUserRoleCredentialUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/external-relationships\n  method: post\n  operationId: postExternalRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n   \
  \ - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/external-relationships/{assetRelationshipUid}\n  method: patch\n  operationId: patchExternalRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/external-relationships/{assetRelationshipUid}\n  method: delete\n  operationId: deleteExternalRelationship\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n\
  \    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/ports/{portNumber}/{portProtocol}\n  method: put\n  operationId: putHostPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/ports/{portNumber}/{portProtocol}\n\
  \  method: patch\n  operationId: patchHostPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/ports/{portNumber}/{portProtocol}\n  method: delete\n  operationId: deleteHostPort\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/scope-rules\n  method:\
  \ get\n  operationId: getScopeRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_or\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/scope-rules\n  method: post\n  operationId: postScopeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/scope-rules/{scopeRuleUid}\n  method: get\n  operationId: getScopeRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/scope-rules/{scopeRuleUid}\n  method: patch\n  operationId: patchScopeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/scope-rules/{scopeRuleUid}\n  method: delete\n  operationId: deleteScopeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/campaigns/\n\
  \  method: get\n  operationId: GetCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/campaigns/{campaignID}\n  method: get\n  operationId: GetCampaignByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/campaigns/stats\n  method: get\n  operationId: GetCampaignsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/tasks\n  method: get\n  operationId: GetTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/scripts/{scriptUid}\n  method: get\n  operationId: getAssetScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_scan_gr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/scripts/{scriptUid}\n  method: delete\n  operationId: deleteAssetScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/scripts/{scriptUid}\n  method: patch\n  operationId: patchAssetScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/scripts/{scriptUid}/script-data\n  method: get\n  operationId: getAssetScriptData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/binaries/{version}\n  method: put\n  operationId: putApplicationBinary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/binaries/{version}\n  method: delete\n  operationId: deleteApplicationBinary\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assets/{assetUid}/user-roles\n  method: get\n  operationId: getUserRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/assets/{assetUid}/user-roles\n  method: post\n  operationId: postUserRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-roles/{userRoleUid}\n  method: get\n  operationId: getUserRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/user-roles/{userRoleUid}\n  method: patch\n  operationId: patchUserRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-roles/{userRoleUid}\n\
  \  method: delete\n  operationId: deleteUserRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-roles/{userRoleUid}/scripts/{scriptUid}\n  method: patch\n  operationId: patchUserRoleScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/user-roles/{userRoleUid}/user-role-credentials\n\
  \  method: get\n  operationId: getUserRoleCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asset_gr\n    - asset_lr\n    - asset_or\n    - asset_srt_lr\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/user-roles/{userRoleUid}/user-role-credentials\n  method: post\n  operationId: postUserRoleCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asset_boss_lw\n    - asset_boss_ow\n    - asset_client_lw\n    - asset_client_ow\n    - asset_gw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (50 KB total) ---\n# Full source: https://artifacts.apis.io/synack/agentic-access/synack-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/synack/agentic-access/synack-agentic-access.yml
summary_line: 144 operations · 76 acting · 1 human-in-the-loop
tags:
- Company
- Security
- Penetration Testing
- Vulnerability Management
- Attack Surface Management
- Crowdsourced Security
- Compliance
---
