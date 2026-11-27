---
acting_count: 147
action_class_counts:
  acting: 147
  connected: 128
api_specs:
- filename: make-fun-admin-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Admin API
  slug: make-fun-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-admin-api-openapi.yml
- filename: make-fun-agent-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Agent API
  slug: make-fun-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-agent-api-openapi.yml
- filename: make-fun-agent-prompt-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Agent Prompt API
  slug: make-fun-agent-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-agent-prompt-api-openapi.yml
- filename: make-fun-archive-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Archive API
  slug: make-fun-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-archive-api-openapi.yml
- filename: make-fun-claims-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Claims API
  slug: make-fun-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-claims-api-openapi.yml
- filename: make-fun-community-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Community API
  slug: make-fun-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-community-api-openapi.yml
- filename: make-fun-competitions-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Competitions API
  slug: make-fun-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-competitions-api-openapi.yml
- filename: make-fun-entries-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Entries API
  slug: make-fun-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-entries-api-openapi.yml
- filename: make-fun-export-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Export API
  slug: make-fun-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-export-api-openapi.yml
- filename: make-fun-sponsor-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Sponsor API
  slug: make-fun-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-sponsor-api-openapi.yml
- filename: make-fun-submissions-api-openapi.yml
  format: yaml
  label: EZO Labs Inc. Submissions API
  slug: make-fun-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make-fun/openapi/make-fun-submissions-api-openapi.yml
consequence_counts:
  physical: 26
  read: 128
  safety-critical: 2
  write: 119
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: EZO Labs Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/delegations/revocations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/notifications/unsubscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/allowances/{id}/mark-refunded
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/autopay/pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/competitions/{slug}/payouts/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/payout-profiles/{id}/sanctions-screened
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/payouts/screen-bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/payouts/{id}/mark-paid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/payouts/{id}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/payouts/{id}/transfer/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/phases/{id}/code-heat/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/phases/{id}/scrape-heat/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/prize-wallet/deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/prize-wallet/deposit/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/proposals/{id}/baselines
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/rehosts/{slug}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/runs/{id}/rejudge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/seeding/ideas/{id}/recompile
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/settings/sponsor-intake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/submissions/{id}/defender/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/submissions/{id}/grade/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/users/{handle}/payout-pin/clear
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/me/delegations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/me/payout-pin/clear
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/me/contact/{channel}/send
operation_count: 275
overview: 'EZO Labs Inc. exposes 275 API operations that an AI agent could call, of which 147 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 128 read, 119 write, 26 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EZO Labs Inc.
provider_slug: make-fun
slug: make-fun-agentic-access
source_filename: make-fun-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/make-fun-admin-api-openapi.yml, openapi/make-fun-agent-api-openapi.yml, openapi/make-fun-agent-prompt-api-openapi.yml,\n  openapi/make-fun-archive-api-openapi.yml, openapi/make-fun-claims-api-openapi.yml, openapi/make-fun-community-api-openapi.yml,\n  openapi/make-fun-competitions-api-openapi.yml, openapi/make-fun-entries-api-openapi.yml, openapi/make-fun-export-api-openapi.yml,\n  openapi/make-fun-sponsor-api-openapi.yml, openapi/make-fun-submissions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 275\n  by_action_class:\n    connected: 128\n    acting: 147\n  by_consequence:\n    read: 128\n    physical: 26\n    write: 119\n    safety-critical: 2\n  human_in_the_loop_required:\
  \ 2\noperations:\n- path: /api/admin/users/{handle}/payout-pin\n  method: get\n  operationId: getApiAdminUsersByHandlePayoutPin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users/{handle}/payout-pin/clear\n  method: post\n  operationId: postApiAdminUsersByHandlePayoutPinClear\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/profiles/{handle}/avatar\n  method: delete\n  operationId: deleteApiAdminProfilesByHandleAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/profiles/{handle}/bio\n  method: delete\n  operationId: deleteApiAdminProfilesByHandleBio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/arbiter\n  method: post\n  operationId: postApiAdminCompetitionsBySlugArbiter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/ai-review\n  method: get\n  operationId: getApiAdminCompetitionsBySlugAiReview\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/holds\n  method: get\n  operationId: getApiAdminHolds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/holds/{claimId}/release\n  method: post\n  operationId: postApiAdminHoldsByClaimIdRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/holds/release-bulk\n  method: post\n  operationId: postApiAdminHoldsReleaseBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/holds/{claimId}/uphold\n  method: post\n  operationId: postApiAdminHoldsByClaimIdUphold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts\n  method: get\n  operationId: getApiAdminRehosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/rehosts/{slug}/attempts/{id}/patch\n  method: get\n  operationId: getApiAdminRehostsBySlugAttemptsByIdPatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/admin/rehosts/{slug}/entries/{submission_id}/patch\n  method: get\n  operationId: getApiAdminRehostsBySlugEntriesBySubmissionIdPatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/rehosts/{slug}/attempts\n  method: post\n  operationId: postApiAdminRehostsBySlugAttempts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts/{slug}/attempts/{id}/decision\n  method: post\n  operationId: postApiAdminRehostsBySlugAttemptsByIdDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts/{slug}/receipt\n  method: post\n  operationId: postApiAdminRehostsBySlugReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts/{slug}/lapse\n  method: post\n  operationId: postApiAdminRehostsBySlugLapse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts/{slug}/publish\n  method: post\n  operationId: postApiAdminRehostsBySlugPublish\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehosts/{slug}/withdraw\n  method: post\n  operationId: postApiAdminRehostsBySlugWithdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehost-candidates\n  method: get\n  operationId: getApiAdminRehostCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/rehost-candidates/{id}/dismiss\n  method:\
  \ post\n  operationId: postApiAdminRehostCandidatesByIdDismiss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rehost-candidates/{id}/draft\n  method: post\n  operationId: postApiAdminRehostCandidatesByIdDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/source-remove\n  method: post\n  operationId: postApiAdminSubmissionsByIdSourceRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/source-restore\n  method: post\n  operationId: postApiAdminSubmissionsByIdSourceRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/comments\n  method: get\n  operationId: getApiAdminComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/comments/{id}/publish\n  method: post\n  operationId: postApiAdminCommentsByIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/comments/{id}/hide\n  method: post\n  operationId: postApiAdminCommentsByIdHide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/comments/{id}/restore\n  method: post\n  operationId: postApiAdminCommentsByIdRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/users/{handle}/comment-mute\n  method: post\n  operationId: postApiAdminUsersByHandleCommentMute\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/users/{handle}/comment-mute\n  method: delete\n  operationId: deleteApiAdminUsersByHandleCommentMute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/settings/comment-links\n  method: get\n  operationId: getApiAdminSettingsCommentLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/settings/comment-links\n  method: post\n  operationId:\
  \ postApiAdminSettingsCommentLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/sealed-window/draw\n  method: post\n  operationId: postApiAdminCompetitionsBySlugSealedWindowDraw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/instance/draw\n  method: post\n  operationId: postApiAdminCompetitionsBySlugInstanceDraw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/bars/replacement\n  method: post\n  operationId: postApiAdminCompetitionsBySlugBarsReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/hindsight\n  method: post\n  operationId: postApiAdminSubmissionsByIdHindsight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/runs/{id}/voids-review\n  method: post\n  operationId:\
  \ postApiAdminRunsByIdVoidsReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/runs/{id}/rejudge\n  method: post\n  operationId: postApiAdminRunsByIdRejudge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/runs/{id}/rejudge/{attempt}\n  method: get\n  operationId: getApiAdminRunsByIdRejudgeByAttempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/admin/submissions/{id}/grade/resend\n  method: post\n  operationId: postApiAdminSubmissionsByIdGradeResend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/phases/{id}/scrape-heat/resend\n  method: post\n  operationId: postApiAdminPhasesByIdScrapeHeatResend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/phases/{id}/code-heat/resend\n  method: post\n  operationId: postApiAdminPhasesByIdCodeHeatResend\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/rejudge-provisional\n  method: post\n  operationId: postApiAdminCompetitionsBySlugRejudgeProvisional\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/runs/{runId}/trials/{index}/requeue\n  method: post\n  operationId: postApiAdminRunsByRunIdTrialsByIndexRequeue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/held-secrets/refuse\n  method: post\n  operationId: postApiAdminSubmissionsByIdHeldSecretsRefuse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/defender/holds\n  method: get\n  operationId: getApiAdminDefenderHolds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/submissions/{id}/defender/approve\n  method: post\n  operationId: postApiAdminSubmissionsByIdDefenderApprove\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/defender/refuse\n  method: post\n  operationId: postApiAdminSubmissionsByIdDefenderRefuse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/defender/rerun\n  method: post\n  operationId: postApiAdminSubmissionsByIdDefenderRerun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/clusters/scan\n  method: post\n  operationId: postApiAdminCompetitionsBySlugClustersScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/submissions/{id}/distinct-entrant\n  method: post\n  operationId: postApiAdminSubmissionsByIdDistinctEntrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{slug}/inference\n  method: get\n  operationId: getApiAdminCompetitionsBySlugInference\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/proposals\n  method: get\n  operationId: getApiAdminProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/proposals/setup-requests\n  method: get\n  operationId: getApiAdminProposalsSetupRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/proposals/baselines\n  method: get\n  operationId: getApiAdminProposalsBaselines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/proposals/{id}/baselines\n  method: post\n  operationId: postApiAdminProposalsByIdBaselines\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}\n  method: get\n  operationId: getApiAdminProposalsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/proposals/{id}/approve\n  method: post\n  operationId: postApiAdminProposalsByIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/approve/submit\n  method: post\n\
  \  operationId: postApiAdminProposalsByIdApproveSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/reject/preview\n  method: post\n  operationId: postApiAdminProposalsByIdRejectPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/reject\n  method: post\n  operationId: postApiAdminProposalsByIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/reject/submit\n  method: post\n  operationId: postApiAdminProposalsByIdRejectSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/ai-review\n  method: post\n  operationId: postApiAdminProposalsByIdAiReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/setup\n  method: post\n  operationId: postApiAdminProposalsByIdSetup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/setup/return\n  method: post\n  operationId: postApiAdminProposalsByIdSetupReturn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/setup/note\n  method: post\n  operationId: postApiAdminProposalsByIdSetupNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/anchors\n  method: post\n  operationId: postApiAdminProposalsByIdAnchors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/ladder/calibration\n  method: post\n  operationId: postApiAdminProposalsByIdLadderCalibration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/ladder/rungs\n  method: post\n  operationId: postApiAdminProposalsByIdLadderRungs\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/pack\n  method: post\n  operationId: postApiAdminProposalsByIdPack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/proposals/{id}/packs\n  method: get\n  operationId: getApiAdminProposalsByIdPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/settings/sponsor-intake\n  method: get\n  operationId: getApiAdminSettingsSponsorIntake\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/settings/sponsor-intake\n  method: post\n  operationId: postApiAdminSettingsSponsorIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/settings/coin-page\n  method: get\n  operationId: getApiAdminSettingsCoinPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/settings/coin-page\n  method: post\n  operationId: postApiAdminSettingsCoinPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/settings/hero-featured\n  method: get\n  operationId: getApiAdminSettingsHeroFeatured\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/settings/hero-featured\n  method: post\n  operationId: postApiAdminSettingsHeroFeatured\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/patch-packs\n  method: post\n  operationId: postApiAdminPatchPacks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/patch-packs/{id}\n  method: get\n  operationId: getApiAdminPatchPacksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/runs\n  method: get\n  operationId: getApiAdminSeedingRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/runs\n  method: post\n  operationId: postApiAdminSeedingRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/admin/seeding/niches\n  method: get\n  operationId: getApiAdminSeedingNiches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/niches/{slug}/categories\n  method: get\n  operationId: getApiAdminSeedingNichesBySlugCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/ideas\n  method: get\n  operationId: getApiAdminSeedingIdeas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/ideas/{id}\n  method: get\n  operationId: getApiAdminSeedingIdeasById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/admin/seeding/ideas/{id}/pick\n  method: post\n  operationId: postApiAdminSeedingIdeasByIdPick\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/seeding/ideas/{id}/reject\n  method: post\n  operationId: postApiAdminSeedingIdeasByIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/seeding/ideas/{id}/recompile\n  method: post\n  operationId: postApiAdminSeedingIdeasByIdRecompile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/seeding/ideas/{id}/export\n  method: post\n  operationId: postApiAdminSeedingIdeasByIdExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/seeding/ideas/{id}/export.tar.gz\n  method: get\n  operationId: getApiAdminSeedingIdeasByIdExportTarGz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/gaps\n  method: get\n  operationId: getApiAdminSeedingGaps\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/seeding/gaps/{id}\n  method: post\n  operationId: postApiAdminSeedingGapsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/seeding/templates\n  method: get\n  operationId: getApiAdminSeedingTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/releases\n  method: get\n  operationId: getApiAdminReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (83\
  \ KB total) ---\n# Full source: https://artifacts.apis.io/make-fun/agentic-access/make-fun-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/make-fun/agentic-access/make-fun-agentic-access.yml
summary_line: 275 operations · 147 acting · 2 human-in-the-loop
tags:
- Company
- AI Agents
- Bounties
- USDC
- Solana
---
