---
acting_count: 44
action_class_counts:
  acting: 44
  connected: 26
api_specs:
- filename: portamora-app-admin-api-openapi.yml
  format: yaml
  label: Portamora Admin API
  slug: portamora-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-admin-api-openapi.yml
- filename: portamora-app-auth-api-openapi.yml
  format: yaml
  label: Portamora Auth API
  slug: portamora-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-auth-api-openapi.yml
- filename: portamora-app-comments-api-openapi.yml
  format: yaml
  label: Portamora Comments API
  slug: portamora-app-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-comments-api-openapi.yml
- filename: portamora-app-community-api-openapi.yml
  format: yaml
  label: Portamora Community API
  slug: portamora-app-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-community-api-openapi.yml
- filename: portamora-app-dashboard-api-openapi.yml
  format: yaml
  label: Portamora Dashboard API
  slug: portamora-app-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-dashboard-api-openapi.yml
- filename: portamora-app-images-api-openapi.yml
  format: yaml
  label: Portamora Images API
  slug: portamora-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-images-api-openapi.yml
- filename: portamora-app-me-api-openapi.yml
  format: yaml
  label: Portamora Me API
  slug: portamora-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-me-api-openapi.yml
- filename: portamora-app-mod-api-openapi.yml
  format: yaml
  label: Portamora Mod API
  slug: portamora-app-mod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-mod-api-openapi.yml
- filename: portamora-app-notices-api-openapi.yml
  format: yaml
  label: Portamora Notices API
  slug: portamora-app-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-notices-api-openapi.yml
- filename: portamora-app-reports-api-openapi.yml
  format: yaml
  label: Portamora Reports API
  slug: portamora-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-reports-api-openapi.yml
- filename: portamora-app-uploads-api-openapi.yml
  format: yaml
  label: Portamora Uploads API
  slug: portamora-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-uploads-api-openapi.yml
- filename: portamora-app-users-api-openapi.yml
  format: yaml
  label: Portamora Users API
  slug: portamora-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-users-api-openapi.yml
- filename: portamora-app-versions-api-openapi.yml
  format: yaml
  label: Portamora Versions API
  slug: portamora-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-versions-api-openapi.yml
- filename: portamora-app-worlds-api-openapi.yml
  format: yaml
  label: Portamora Worlds API
  slug: portamora-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-worlds-api-openapi.yml
consequence_counts:
  physical: 2
  read: 26
  safety-critical: 5
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Portamora Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/signout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/me/account/delete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/me/sessions/{sessionId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/me/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/worlds/{worldId}/plays/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/uploads/{uploadId}/files
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/uploads/{uploadId}/parts
operation_count: 70
overview: 'Portamora exposes 70 API operations that an AI agent could call, of which 44 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 37 write, 2 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Portamora
provider_slug: portamora-app
slug: portamora-app-agentic-access
source_filename: portamora-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/portamora-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 26\n    acting: 44\n  by_consequence:\n    read: 26\n    write: 37\n    physical: 2\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /api/v1/worlds\n  method: get\n  operationId: worlds.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/worlds/{worldId}\n  method: get\n  operationId: worlds.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/v1/worlds/{worldId}\n  method: patch\n  operationId: patch..worlds.worldId.\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}\n  method: delete\n  operationId: delete..worlds.worldId.\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/versions/{versionId}\n  method: get\n  operationId: versions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{handle}\n\
  \  method: get\n  operationId: users.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/handle-availability\n  method: get\n  operationId: get.me.handleAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/versions/{versionId}/screenshots/{index}\n  method: get\n  operationId: versions.screenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads/{uploadId}/parts\n  method: post\n  operationId: uploads.part\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{uploadId}/files\n  method: post\n  operationId: uploads.file\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{uploadId}/complete\n  method: post\n  operationId: uploads.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/signin\n  method: post\n  operationId: post..auth.signin\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify\n  method: post\n  operationId: post..auth.verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify-code\n  method: post\n  operationId: post..auth.verify.code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/signout\n\
  \  method: post\n  operationId: post..auth.signout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: get..me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: patch\n  operationId: patch..me\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/onboard\n  method: post\n  operationId: post..me.onboard\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/email\n  method: post\n  operationId: post..me.email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/sessions\n  method: get\n  operationId: get..me.sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/sessions/{sessionId}\n  method: delete\n  operationId: delete..me.sessions.sessionId.\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/me/tokens\n  method: get\n  operationId: get..me.tokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/tokens\n  method: post\n  operationId: post..me.tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/tokens/{tokenId}\n  method: delete\n  operationId: delete..me.tokens.tokenId.\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/uploads\n  method: post\n  operationId: post..uploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images\n  method: post\n  operationId: post..images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{uploadId}\n  method: get\n  operationId: get..uploads.uploadId.\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads/{uploadId}/presign\n  method: post\n  operationId: post..uploads.uploadId.presign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dashboard\n  method: get\n  operationId: get..dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/worlds/{worldId}\n  method: get\n  operationId: get..me.worlds.worldId.\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/worlds/{worldId}/versions\n\
  \  method: get\n  operationId: get..me.worlds.worldId.versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/versions/{versionId}\n  method: get\n  operationId: get..me.versions.versionId.\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/versions/{versionId}/preview\n  method: post\n  operationId: post..versions.versionId.preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/publish\n  method: post\n  operationId: post..worlds.worldId.publish\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/offline\n  method: post\n  operationId: post..worlds.worldId.offline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/delete\n  method: post\n  operationId: post..worlds.worldId.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/export\n\
  \  method: post\n  operationId: post..me.export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/account\n  method: delete\n  operationId: delete..me.account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/account/delete\n  method: post\n  operationId: post..me.account.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/community\n  method: get\n  operationId: community.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/favorites\n  method: get\n  operationId: favorites.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/following\n  method: get\n  operationId: following.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/followed-creators\n  method: get\n  operationId: follows.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/worlds/{worldId}/comments\n\
  \  method: get\n  operationId: comments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/worlds/{worldId}/comments\n  method: post\n  operationId: comments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comments/{commentId}\n  method: patch\n  operationId: comments.edit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comments/{commentId}\n  method: delete\n  operationId: comments.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/plays/start\n  method: post\n  operationId: plays.start\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/worlds/{worldId}/plays\n  method: post\n  operationId: plays.count\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/like\n  method: put\n  operationId: likes.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/like\n  method: delete\n  operationId: likes.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/dislike\n  method: put\n  operationId: dislikes.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/dislike\n  method: delete\n  operationId: dislikes.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/favorite\n  method: put\n  operationId: favorites.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/worlds/{worldId}/favorite\n  method: delete\n  operationId: favorites.remove\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{creatorId}/follow\n  method: put\n  operationId: follows.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{creatorId}/follow\n  method: delete\n  operationId: follows.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports\n  method: post\n  operationId:\
  \ reports.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notices\n  method: get\n  operationId: notices.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notices/{noticeId}/read\n  method: post\n  operationId: notices.read\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mod/reports\n  method: get\n  operationId: moderation.queue\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mod/reports/{reportId}\n  method: get\n  operationId: moderation.report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mod/reports/{reportId}/actions\n  method: post\n  operationId: moderation.act\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/users\n  method: get\n  operationId: admin.users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/users/{userId}/role\n  method: put\n  operationId: admin.roles.set\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/flags\n  method: get\n  operationId: admin.flags.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/flags\n  method: put\n  operationId: admin.flags.save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/flags/{key}\n  method: delete\n  operationId: admin.flags.delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/audit\n  method: get\n  operationId: admin.audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mod/reports/{reportId}/assets/{index}\n  method: get\n  operationId: moderation.evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/portamora-app/agentic-access/portamora-app-agentic-access.yml
summary_line: 70 operations · 44 acting · 5 human-in-the-loop
tags:
- 3D
- Artificial Intelligence
- Immersive
- Platform
- Visualization
---
