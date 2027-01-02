---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 23
api_specs:
- filename: typeship-dev-api-keys-api-openapi.yml
  format: yaml
  label: Typeship API Keys API
  slug: typeship-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-api-keys-api-openapi.yml
- filename: typeship-dev-deliveries-api-openapi.yml
  format: yaml
  label: Typeship Deliveries API
  slug: typeship-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-deliveries-api-openapi.yml
- filename: typeship-dev-drafts-api-openapi.yml
  format: yaml
  label: Typeship Drafts API
  slug: typeship-dev-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-drafts-api-openapi.yml
- filename: typeship-dev-files-api-openapi.yml
  format: yaml
  label: Typeship Files API
  slug: typeship-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-files-api-openapi.yml
- filename: typeship-dev-generations-api-openapi.yml
  format: yaml
  label: Typeship Generations API
  slug: typeship-dev-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-generations-api-openapi.yml
- filename: typeship-dev-organization-api-openapi.yml
  format: yaml
  label: Typeship Organization API
  slug: typeship-dev-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-organization-api-openapi.yml
- filename: typeship-dev-packages-api-openapi.yml
  format: yaml
  label: Typeship Packages API
  slug: typeship-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-packages-api-openapi.yml
- filename: typeship-dev-projects-api-openapi.yml
  format: yaml
  label: Typeship Projects API
  slug: typeship-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-projects-api-openapi.yml
- filename: typeship-dev-releases-api-openapi.yml
  format: yaml
  label: Typeship Releases API
  slug: typeship-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-releases-api-openapi.yml
- filename: typeship-dev-spec-revisions-api-openapi.yml
  format: yaml
  label: Typeship Spec Revisions API
  slug: typeship-dev-spec-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-spec-revisions-api-openapi.yml
- filename: typeship-dev-specs-api-openapi.yml
  format: yaml
  label: Typeship Specs API
  slug: typeship-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-specs-api-openapi.yml
- filename: typeship-dev-targets-api-openapi.yml
  format: yaml
  label: Typeship Targets API
  slug: typeship-dev-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-targets-api-openapi.yml
consequence_counts:
  read: 23
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Typeship Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api-keys/{api_key_id}/revoke
operation_count: 42
overview: 'Typeship exposes 42 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 18 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Typeship
provider_slug: typeship-dev
slug: typeship-dev-agentic-access
source_filename: typeship-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/typeship-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    acting: 19\n    connected: 23\n  by_consequence:\n    write: 18\n    read: 23\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{project_id}/generate\n  method: post\n  operationId: generateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specs/{spec_id}\n  method: get\n  operationId: getSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specs/{spec_id}\n  method: patch\n  operationId: updateSpec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /specs/{spec_id}/refresh\n\
  \  method: post\n  operationId: refreshSpec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spec-revisions\n  method: get\n  operationId: listSpecRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spec-revisions/{spec_revision_id}\n  method: get\n  operationId: getSpecRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spec-revisions/{spec_revision_id}/files\n  method: get\n  operationId: listSpecRevisionFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /targets\n  method: post\n  operationId: createTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /targets\n  method: get\n  operationId: listTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{target_id}\n  method: get\n  operationId: getTarget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{target_id}\n  method: patch\n  operationId: updateTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /targets/{target_id}\n  method: delete\n  operationId: deleteTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /targets/{target_id}/adopt\n  method: post\n  operationId: adoptTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries\n  method: post\n  operationId: createDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries\n  method: get\n  operationId: listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries/{delivery_id}\n  method: get\n  operationId: getDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries/{delivery_id}\n  method: patch\n  operationId: updateDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /deliveries/{delivery_id}\n  method: delete\n  operationId: deleteDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations/{generation_id}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generations\n  method: get\n  operationId: listGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generations/{generation_id}/files\n  method: get\n  operationId: listGenerationFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /drafts\n  method: get\n  operationId: listDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{draft_id}\n  method: get\n  operationId: getDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafts/{draft_id}\n  method: patch\n  operationId: updateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}/files\n  method: get\n  operationId: listDraftFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /drafts/{draft_id}/resolve\n  method: post\n  operationId: resolveDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts/{draft_id}/recover\n  method: post\n  operationId: recoverDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases\n  method: get\n  operationId: listReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{release_id}\n  method:\
  \ get\n  operationId: getRelease\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{release_id}/retry\n  method: post\n  operationId: retryRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate\n  method: post\n  operationId: generatePackage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate/download\n  method: get\n  operationId: downloadPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{api_key_id}\n  method: get\n  operationId: getApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{api_key_id}/revoke\n  method:\
  \ post\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/typeship-dev/agentic-access/typeship-dev-agentic-access.yml
summary_line: 42 operations · 19 acting · 1 human-in-the-loop
tags:
- Agent Experience
- API Generation
- SDK
- CLI
- MCP
---
