---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: bump-sh-branches-api-openapi.yml
  format: yaml
  label: Bump.sh Branches API
  slug: bump-sh-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-branches-api-openapi.yml
- filename: bump-sh-diffs-api-openapi.yml
  format: yaml
  label: Bump.sh Diffs API
  slug: bump-sh-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-diffs-api-openapi.yml
- filename: bump-sh-hubs-api-openapi.yml
  format: yaml
  label: Bump.sh Hubs API
  slug: bump-sh-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-hubs-api-openapi.yml
- filename: bump-sh-mcp-servers-api-openapi.yml
  format: yaml
  label: Bump.sh MCP servers API
  slug: bump-sh-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-mcp-servers-api-openapi.yml
- filename: bump-sh-ping-api-openapi.yml
  format: yaml
  label: Bump.sh Ping API
  slug: bump-sh-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-ping-api-openapi.yml
- filename: bump-sh-previews-api-openapi.yml
  format: yaml
  label: Bump.sh Previews API
  slug: bump-sh-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-previews-api-openapi.yml
- filename: bump-sh-validations-api-openapi.yml
  format: yaml
  label: Bump.sh Validations API
  slug: bump-sh-validations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-validations-api-openapi.yml
- filename: bump-sh-versions-api-openapi.yml
  format: yaml
  label: Bump.sh Versions API
  slug: bump-sh-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-versions-api-openapi.yml
- filename: bump-sh-documentation-change-api-openapi.yml
  format: yaml
  label: Bump.sh Documentation change API
  slug: bump-sh-documentation-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bump-sh/openapi/bump-sh-documentation-change-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bump.sh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp-servers/{mcp_server_id_or_slug}/deploy
operation_count: 17
overview: 'Bump.sh exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bump.sh
provider_slug: bump-sh
slug: bump-sh-agentic-access
source_filename: bump-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bump-sh-branches-api-openapi.yml, openapi/bump-sh-diffs-api-openapi.yml, openapi/bump-sh-hubs-api-openapi.yml,\n  openapi/bump-sh-mcp-servers-api-openapi.yml, openapi/bump-sh-ping-api-openapi.yml, openapi/bump-sh-previews-api-openapi.yml,\n  openapi/bump-sh-validations-api-openapi.yml, openapi/bump-sh-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 10\n    connected: 7\n  by_consequence:\n    write: 9\n    read: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /docs/{doc_id_or_slug}/branches/{slug}/set_default\n  method: patch\n  operationId: patchDocsByDocIdOrSlugBranchesBySlugSetDefault\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/{doc_id_or_slug}/branches/{slug}\n  method: delete\n  operationId: deleteDocsByDocIdOrSlugBranchesBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/{doc_id_or_slug}/branches\n  method: get\n  operationId: getDocsByDocIdOrSlugBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/{doc_id_or_slug}/branches\n  method: post\n  operationId: postDocsByDocIdOrSlugBranches\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /diffs\n  method: post\n  operationId: postDiffs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /diffs/{id}\n  method: get\n  operationId: getDiffsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hubs\n  method: get\n  operationId: listHubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /hubs/{hub_id_or_slug}\n  method: get\n  operationId: getHubsByHubIdOrSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-servers/{mcp_server_id_or_slug}/deploy\n  method: post\n  operationId: MCPServerDeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId: getPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /previews\n  method: post\n  operationId: postPreviews\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /previews/{preview_id}\n  method: put\n  operationId: putPreviewsByPreviewId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validations\n  method: post\n  operationId: postValidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /versions\n  method: post\n  operationId: postVersions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /versions/{version_id}\n  method: get\n  operationId: getVersionsByVersionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /versions/{version_id}/release\n  method: post\n  operationId: postVersionsByVersionIdRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /versions/{version_id}/unrelease\n  method: post\n  operationId: postVersionsByVersionIdUnrelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bump-sh/agentic-access/bump-sh-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- API Changelog
- API Documentation
- API Hub
- API Governance
- Arazzo
- AsyncAPI
- CI/CD
- Flower
- MCP
- OpenAPI
- Workflows
- Developer Tools
- Documentation
- Developer Portal
---
