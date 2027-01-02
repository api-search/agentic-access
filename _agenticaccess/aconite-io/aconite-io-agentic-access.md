---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 36
api_specs:
- filename: aconite-io-account-api-openapi.yml
  format: yaml
  label: Plinth Account API
  slug: aconite-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-account-api-openapi.yml
- filename: aconite-io-admin-api-openapi.yml
  format: yaml
  label: Plinth Admin API
  slug: aconite-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-admin-api-openapi.yml
- filename: aconite-io-artifacts-api-openapi.yml
  format: yaml
  label: Plinth Artifacts API
  slug: aconite-io-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-artifacts-api-openapi.yml
- filename: aconite-io-auth-api-openapi.yml
  format: yaml
  label: Plinth Auth API
  slug: aconite-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-auth-api-openapi.yml
- filename: aconite-io-comments-api-openapi.yml
  format: yaml
  label: Plinth Comments API
  slug: aconite-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-comments-api-openapi.yml
- filename: aconite-io-connections-api-openapi.yml
  format: yaml
  label: Plinth Connections API
  slug: aconite-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-connections-api-openapi.yml
- filename: aconite-io-live-editing-api-openapi.yml
  format: yaml
  label: Plinth Live editing API
  slug: aconite-io-live-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-live-editing-api-openapi.yml
- filename: aconite-io-reports-api-openapi.yml
  format: yaml
  label: Plinth Reports API
  slug: aconite-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-reports-api-openapi.yml
- filename: aconite-io-shared-data-api-openapi.yml
  format: yaml
  label: Plinth Shared data API
  slug: aconite-io-shared-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-shared-data-api-openapi.yml
- filename: aconite-io-sharing-api-openapi.yml
  format: yaml
  label: Plinth Sharing API
  slug: aconite-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-sharing-api-openapi.yml
- filename: aconite-io-viewing-api-openapi.yml
  format: yaml
  label: Plinth Viewing API
  slug: aconite-io-viewing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-viewing-api-openapi.yml
consequence_counts:
  physical: 1
  read: 36
  safety-critical: 3
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Plinth Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /artifacts/{ref}/default-design-system
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /category-shares/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /connections/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /uploads/{id}/bundle
operation_count: 83
overview: 'Plinth exposes 83 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 43 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plinth
provider_slug: aconite-io
slug: aconite-io-agentic-access
source_filename: aconite-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/aconite-io-plinth-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 36\n    acting: 47\n  by_consequence:\n    read: 36\n    write: 43\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /config\n  method: get\n  operationId: getConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method:\
  \ patch\n  operationId: updateMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: requestLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify-code\n  method: post\n  operationId: verifyLoginCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /auth/verify-link\n  method: post\n  operationId: verifyMagicLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/review-login\n  method: post\n  operationId: reviewLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /__dev/outbox\n  method: get\n  operationId: devOutbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}\n  method: patch\n  operationId: renameConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}\n  method: delete\n  operationId: revokeConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/requests/{id}\n  method: get\n  operationId: getOAuthRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n  method: post\n  operationId: oauthConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts\n  method: get\n  operationId: listArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts\n  method: post\n  operationId: publishArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}\n  method: get\n  operationId: getArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}\n\
  \  method: put\n  operationId: updateArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}\n  method: patch\n  operationId: renameArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}\n  method: delete\n  operationId: deleteArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/rename\n  method: post\n  operationId: renameCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/thumbnail\n  method: get\n  operationId: getArtifactThumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /artifacts/{ref}/versions\n  method: get\n  operationId: listVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/versions/{n}\n  method: get\n  operationId: getArtifactVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/versions/{n}/restore\n  method: post\n  operationId: restoreVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/copy\n  method: post\n  operationId: copyArtifact\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: startUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/bundle\n  method: post\n  operationId: uploadBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}\n  method: get\n  operationId: uploadStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/design-system\n  method: get\n  operationId: getDesignSystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/default-design-system\n  method: put\n  operationId: setDefaultDesignSystem\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /artifacts/{ref}/sheet\n  method: get\n\
  \  operationId: readSheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/sheet/edits\n  method: post\n  operationId: editSheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/visibility\n  method: put\n  operationId: setVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /artifacts/{ref}/sharing\n  method: get\n  operationId: getSharing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/sharing\n  method: put\n  operationId: replaceGrants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /view/{ref}\n  method: get\n  operationId: viewGate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /view/{ref}/password\n  method: post\n  operationId: viewPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /view/{ref}/email\n  method: post\n  operationId: viewEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /view/{ref}/code\n  method: post\n  operationId: viewCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/comments\n  method: get\n  operationId: listComments\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/comments\n  method: post\n  operationId: createComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{id}\n  method: patch\n  operationId: updateComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mentions\n  method: get\n  operationId: listMentions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - mentions\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions/{id}/claim\n  method: post\n  operationId: claimMention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mention-watches\n  method: post\n  operationId: createMentionWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions:watch\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mention-watches/poll\n  method: post\n  operationId: pollMentionWatches\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions:watch\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mention-watches/{id}\n  method: delete\n  operationId: deleteMentionWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions:watch\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comments/{id}/reply\n  method: post\n  operationId: replyComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - mentions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/report\n  method: post\n  operationId: reportArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/reports/{id}\n  method: post\n  operationId: decideReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/stats\n\
  \  method: get\n  operationId: getAdminStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/stats\n  method: get\n  operationId: getArtifactStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/artifacts\n  method: get\n  operationId: getArtifactStatsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/data\n  method: get\n  operationId: getArtifactDataSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/data\n\
  \  method: post\n  operationId: writeArtifactData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artifacts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/data\n  method: delete\n  operationId: clearArtifactData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/data/{collection}\n  method: get\n  operationId: listArtifactData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /artifacts/{ref}/data/{collection}/{doc}\n  method: get\n  operationId: getArtifactDataDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/people\n  method: get\n  operationId: listArtifactPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/live\n  method: get\n  operationId: getLiveInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/live/checkpoint\n  method: post\n  operationId: liveCheckpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/live/draft\n  method: delete\n  operationId: discardLiveDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/my-category\n  method: put\n  operationId: setMyCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /category-shares\n  method: get\n  operationId: listCategoryShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category-shares\n  method: post\n  operationId: createCategoryShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /category-shares/preview\n  method: get\n  operationId: previewCategoryShare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category-shares/{id}\n  method: get\n  operationId: getCategoryShare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /category-shares/{id}\n  method: patch\n  operationId: updateCategoryShare\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /category-shares/{id}\n  method: delete\n  operationId: deleteCategoryShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /category-shares/{id}/review\n  method: post\n  operationId: reviewCategoryShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /portals\n  method: get\n  operationId: listPortals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portals/{id}\n  method: get\n  operationId: getPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portals/{id}/email\n  method: post\n  operationId: portalEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portals/{id}/code\n  method: post\n  operationId: portalCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /view/{ref}/watch\n  method: get\n  operationId: viewWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/invitation-emails\n  method: get\n  operationId: getInvitationEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/invitation-emails\n  method: put\n  operationId: setInvitationEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{ref}/export/options\n  method: get\n  operationId: getDesignExportOptions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts/{ref}/export\n  method: get\n  operationId: exportDesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artifacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aconite-io/agentic-access/aconite-io-agentic-access.yml
summary_line: 83 operations · 47 acting · 3 human-in-the-loop
tags:
- Company
- AI Agents
- MCP
- Artifact Hosting
- HTML Publishing
- Open Source
- Collaboration
- Developer Tools
---
