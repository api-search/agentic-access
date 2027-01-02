---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 54
api_specs:
- filename: verifiedhandles-org-about-the-api-api-openapi.yml
  format: yaml
  label: Verified Handles About the API
  slug: verifiedhandles-org-about-the-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-about-the-api-api-openapi.yml
- filename: verifiedhandles-org-applying-for-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Applying for an entry API
  slug: verifiedhandles-org-applying-for-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-applying-for-an-entry-api-openapi.yml
- filename: verifiedhandles-org-claiming-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Claiming an entry API
  slug: verifiedhandles-org-claiming-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-claiming-an-entry-api-openapi.yml
- filename: verifiedhandles-org-connecting-an-app-api-openapi.yml
  format: yaml
  label: Verified Handles Connecting an app API
  slug: verifiedhandles-org-connecting-an-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-connecting-an-app-api-openapi.yml
- filename: verifiedhandles-org-contributing-api-openapi.yml
  format: yaml
  label: Verified Handles Contributing API
  slug: verifiedhandles-org-contributing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-contributing-api-openapi.yml
- filename: verifiedhandles-org-creating-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Creating entries API
  slug: verifiedhandles-org-creating-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-creating-entries-api-openapi.yml
- filename: verifiedhandles-org-drafts-api-openapi.yml
  format: yaml
  label: Verified Handles Drafts API
  slug: verifiedhandles-org-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-drafts-api-openapi.yml
- filename: verifiedhandles-org-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Entries API
  slug: verifiedhandles-org-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entries-api-openapi.yml
- filename: verifiedhandles-org-entry-manager-api-openapi.yml
  format: yaml
  label: Verified Handles Entry manager API
  slug: verifiedhandles-org-entry-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entry-manager-api-openapi.yml
- filename: verifiedhandles-org-history-api-openapi.yml
  format: yaml
  label: Verified Handles History API
  slug: verifiedhandles-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-history-api-openapi.yml
- filename: verifiedhandles-org-proposing-changes-api-openapi.yml
  format: yaml
  label: Verified Handles Proposing changes API
  slug: verifiedhandles-org-proposing-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-proposing-changes-api-openapi.yml
- filename: verifiedhandles-org-reporting-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Reporting an entry API
  slug: verifiedhandles-org-reporting-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-reporting-an-entry-api-openapi.yml
- filename: verifiedhandles-org-search-api-openapi.yml
  format: yaml
  label: Verified Handles Search API
  slug: verifiedhandles-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-search-api-openapi.yml
- filename: verifiedhandles-org-the-app-api-openapi.yml
  format: yaml
  label: Verified Handles The app API
  slug: verifiedhandles-org-the-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-the-app-api-openapi.yml
- filename: verifiedhandles-org-your-account-api-openapi.yml
  format: yaml
  label: Verified Handles Your account API
  slug: verifiedhandles-org-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-your-account-api-openapi.yml
consequence_counts:
  physical: 7
  read: 54
  safety-critical: 5
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Verified Handles Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/me/devices/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/me/sessions/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /my/settings/api-keys/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /my/settings/devices/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/editor/{vhid}/changes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/app/errors
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/app/errors/api/{project_id}/envelope/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/me/devices/{id}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/me/submissions/{id}/retract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /applications/{id}/retract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /my/submissions/{id}/retract
operation_count: 109
overview: 'Verified Handles exposes 109 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 43 write, 7 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Verified Handles
provider_slug: verifiedhandles-org
slug: verifiedhandles-org-agentic-access
source_filename: verifiedhandles-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verifiedhandles-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 109\n  by_action_class:\n    acting: 55\n    connected: 54\n  by_consequence:\n    write: 43\n    read: 54\n    physical: 7\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /api/entity/{vhid}/claims\n  method: post\n  operationId: startClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/claims/{id}/verify\n  method: post\n  operationId:\
  \ verifyClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/{vhid}/draft\n  method: put\n  operationId: putEntryDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/{vhid}/draft\n  method: get\n  operationId: getEntryDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity/{vhid}/draft\n  method: delete\n  operationId: deleteEntryDraft\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/drafts\n  method: get\n  operationId: listEntryDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity/{vhid}/draft/handoff\n  method: post\n  operationId: createDraftHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/{vhid}/draft/handoff/claim\n  method: post\n  operationId: claimDraftHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/editor/{vhid}\n  method: get\n  operationId: getEditorContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity/{vhid}/revisions/{ref}\n  method: get\n  operationId: getRevisionState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity/search\n  method: get\n  operationId: searchEntriesToLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entity/{vhid}/proposals\n  method: post\n  operationId: proposeChange\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity\n  method: post\n  operationId: proposeNewEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/batch\n  method: post\n  operationId: editEntriesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/entity/description-preview\n  method: post\n  operationId:\
  \ previewDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/editor/{vhid}/changes\n  method: post\n  operationId: showEditorChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/prefs\n  method: patch\n  operationId: updateMyAppPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/terms\n  method: post\n  operationId: acceptTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/sessions\n  method: get\n  operationId: listMyDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/sessions/{id}\n  method: delete\n  operationId: removeMyDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/sessions/revoke-all\n  method: post\n  operationId: signOutEverywhere\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/me/delete\n  method: post\n  operationId: deleteMyAccountFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/devices\n  method: post\n  operationId: registerPushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/devices/{id}\n  method: patch\n  operationId: updatePushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/devices/{id}\n  method: delete\n  operationId: deletePushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/me/devices/{id}/test\n  method: post\n  operationId:\
  \ testPushDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/saved\n  method: get\n  operationId: getMySaved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/saved/{vhid}\n  method: put\n  operationId: saveEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/saved/{vhid}\n  method: delete\n  operationId: unsaveEntry\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/saved/merge\n  method: post\n  operationId: mergeMySaved\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/library\n  method: get\n  operationId: searchImageLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/media/commons/search\n  method: get\n  operationId: searchCommons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/media/commons\n  method: post\n  operationId: pickCommonsImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user/prefs\n  method: get\n  operationId: getPrefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/prefs\n  method: patch\n  operationId: updatePrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{vhid}/edit-context\n\
  \  method: get\n  operationId: getAppEditContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/me\n  method: get\n  operationId: getMyStandingOnEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/proposals/preview\n  method: post\n  operationId: previewProposalFromApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/description/preview\n  method: post\n  operationId: previewAppDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/proposals\n  method: post\n  operationId:\
  \ proposeFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{vhid}/revisions/{revision_id}/undo\n  method: post\n  operationId: undoLiveSaveFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{vhid}/draft\n  method: put\n  operationId: keepDraftFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/entities/{vhid}/draft\n  method: get\n  operationId: getDraftFromApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/draft\n  method: delete\n  operationId: discardDraftFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities\n  method: post\n  operationId: proposeNewEntryFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/entities\n  method: get\n  operationId: getEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/claims\n  method: post\n  operationId: startClaimFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/claims/{id}/verify\n  method: post\n  operationId: verifyClaimFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/applications/check\n  method: get\n  operationId:\
  \ checkApplicationFromApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: post\n  operationId: applyFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/submissions\n  method: get\n  operationId: listMySubmissionsFromApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/submissions/{id}\n  method: get\n  operationId: getMySubmissionFromApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/me/submissions/{id}/comments\n  method: post\n  operationId: commentOnMySubmissionFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/submissions/{id}/retract\n  method: post\n  operationId: retractMySubmissionFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports\n  method: post\n  operationId: reportFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/media/upload-rules\n  method: get\n  operationId: getAppUploadRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/media\n  method: post\n  operationId: uploadMediaFromApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/entities/{vhid}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/handles\n\
  \  method: get\n  operationId: getEntityHandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/history\n  method: get\n  operationId: getEntityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entities/{vhid}/history/{ref_id}\n  method: get\n  operationId: getEntityRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suggest\n  method: get\n  operationId: suggest\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stamps\n  method: get\n  operationId: getStamps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/handles\n  method: get\n  operationId: findByHandle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lookup\n  method: get\n  operationId: lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId:\
  \ getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/app/contract.json\n  method: get\n  operationId: getAppContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/app/config\n  method: get\n  operationId: getAppConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/platforms\n  method: get\n  operationId: getPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wikidata/items/{qid}\n  method: get\n  operationId: getWikidataItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/app/errors\n  method: post\n  operationId: reportAppErrors\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/app/errors/api/{project_id}/envelope/\n  method: post\n  operationId: reportAppErrorsNative\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/check.json\n  method: get\n  operationId: checkApplication\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/wikidata.json\n  method: get\n  operationId: suggestFromWikidata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications\n  method: post\n  operationId: applyForEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/comments\n  method: post\n  operationId: replyToMyApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{id}/retract\n  method: post\n  operationId: retractMyApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/handoff\n  method: post\n  operationId: createApplicationHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/handoff/claim\n  method: post\n  operationId: claimApplicationHandoff\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my/settings/api-keys.json\n  method: get\n  operationId: listMyApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /my/settings/api-keys/{id}/revoke\n  method: post\n  operationId: revokeMyApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /my/settings/api-keys/{id}/activity.json\n  method: get\n  operationId: myApiKeyActivity\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/find\n  method: get\n  operationId: consoleFindEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/wikidata.json\n  method: get\n  operationId: consoleWikidataSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/wikidata/export.json\n  method: get\n  operationId: consoleWikidataSearchExportJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /my/submissions.json\n  method: get\n  operationId: listMySubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /my/submissions/{file}\n  method: get\n  operationId: getMySubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /my/submissions/{id}/comments\n  method: post\n  operationId: commentOnMySubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my/submissions/{id}/retract\n  method: post\n  operationId: retractMySubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /my/settings/prefs\n  method: post\n  operationId: setMyAccountPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my/settings/email-resume\n  method: post\n  operationId: resumeMyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my/settings/data.json\n  method: get\n  operationId: downloadMyData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /my/settings/devices/{id}/revoke\n\
  \  method: post\n  operationId: removeMyDeviceFromConsole\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /my/settings/sign-out-everywhere\n  method: post\n  operationId: signOutEverywhereFromConsole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /my/settings/delete\n  method: post\n  operationId: deleteMyAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{key}/freshness\n  method: get\n  operationId: getFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{key}/history.json\n  method: get\n  operationId: getEntityHistoryJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp/account\n  method: get\n  operationId: oauthProtectedResourceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: oauthProtectedResourceMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthAuthorizationServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: oauthRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /oauth/register\n  method: post\n  operationId: oauthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{key}.json\n  method: get\n  operationId: getEntityJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_data\n  method: get\n  operationId: typeahead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{key}/report\n  method: post\n  operationId: reportEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/verifiedhandles-org/agentic-access/verifiedhandles-org-agentic-access.yml
summary_line: 109 operations · 55 acting · 5 human-in-the-loop
tags:
- Directory
- Social Media
- Verification
- Open Data
- Non-Profit
---
