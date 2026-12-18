---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 19
api_specs:
- filename: curvenote-blocks-api-openapi.yml
  format: yaml
  label: Curvenote Blocks API
  slug: curvenote-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-blocks-api-openapi.yml
- filename: curvenote-comments-api-openapi.yml
  format: yaml
  label: Curvenote Comments API
  slug: curvenote-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-comments-api-openapi.yml
- filename: curvenote-drafts-api-openapi.yml
  format: yaml
  label: Curvenote Drafts API
  slug: curvenote-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-drafts-api-openapi.yml
- filename: curvenote-project-access-api-openapi.yml
  format: yaml
  label: Curvenote Project Access API
  slug: curvenote-project-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-project-access-api-openapi.yml
- filename: curvenote-projects-api-openapi.yml
  format: yaml
  label: Curvenote Projects API
  slug: curvenote-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-projects-api-openapi.yml
- filename: curvenote-users-api-openapi.yml
  format: yaml
  label: Curvenote Users API
  slug: curvenote-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-users-api-openapi.yml
- filename: curvenote-versions-api-openapi.yml
  format: yaml
  label: Curvenote Versions API
  slug: curvenote-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curvenote/openapi/curvenote-versions-api-openapi.yml
consequence_counts:
  read: 19
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Curvenote Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Curvenote exposes 34 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Curvenote
provider_slug: curvenote
slug: curvenote-agentic-access
source_filename: curvenote-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/curvenote-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 19\n    acting: 15\n  by_consequence:\n    read: 19\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMyUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: patch\n  operationId: updateUserInformation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/@{username}\n  method: get\n  operationId: getUserByUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listPublicProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: newProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /my/projects\n  method: get\n  operationId: getUserProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/access/{userId}\n  method: get\n  operationId: getYourProjectAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/access\n  method: post\n  operationId: newProjectAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/access\n  method: get\n  operationId: getProjectAccessList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{otherUser}\n  method: get\n  operationId: getOtherUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/access/{otherUser}\n  method: patch\n  operationId: modifyProjectAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/access/{otherUser}\n  method: delete\n  operationId:\
  \ deleteProjectAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}\n  method: post\n  operationId: newBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}\n  method: get\n  operationId: getBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{projectId}/{blockId}\n  method: get\n  operationId: getBlock\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{projectId}/{blockId}\n  method: patch\n  operationId: patchBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}/{blockId}/versions\n  method: post\n  operationId: newBlocksVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}/{blockId}/versions\n  method: get\n  operationId: getBlockVersionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{projectId}/{blockId}/latest\n  method: get\n  operationId: getBlockVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{projectId}/{blockId}/{draftId}/steps\n  method: get\n  operationId: getBlockDraftSteps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{projectId}/{blockId}/{draftId}/steps\n  method: post\n  operationId: newBlockDraftSteps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{projectId}/{blockId}\n  method: post\n  operationId:\
  \ newBlockDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{projectId}/{blockId}\n  method: get\n  operationId: getBlockDraftsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{projectId}/{blockId}/{draftId}\n  method: get\n  operationId: getBlockDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{projectId}/{blockId}/{draftId}\n  method: patch\n  operationId: patchBlockDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{projectId}/{blockId}/{draftId}/content.html\n  method: get\n  operationId: getBlockDraftContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{projectId}/{blockId}/{draftId}/merge\n  method: post\n  operationId: mergeBlockDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}/{blockId}/comments\n  method: post\n  operationId: newBlockComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocks/{projectId}/{blockId}/comments\n  method: get\n  operationId: getBlockCommentsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{projectId}/{blockId}/comments/{commentId}\n  method: get\n  operationId: getBlockComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks/{projectId}/{blockId}/comments/{commentId}\n  method: patch\n  operationId: patchBlockComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /blocks/{projectId}/{blockId}/comments/{commentId}\n  method: delete\n  operationId: deleteBlockComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/curvenote/agentic-access/curvenote-agentic-access.yml
summary_line: 34 operations · 15 acting
tags:
- Company
- Scientific Publishing
- Research
- Content Management
- Open Science
- Publishing Infrastructure
- Collaboration
---
