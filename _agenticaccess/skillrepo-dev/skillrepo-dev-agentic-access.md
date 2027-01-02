---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 14
api_specs:
- filename: skillrepo-dev-auth-api-openapi.yml
  format: yaml
  label: SkillRepo Auth API
  slug: skillrepo-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-auth-api-openapi.yml
- filename: skillrepo-dev-catalog-api-openapi.yml
  format: yaml
  label: SkillRepo Catalog API
  slug: skillrepo-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-catalog-api-openapi.yml
- filename: skillrepo-dev-content-api-openapi.yml
  format: yaml
  label: SkillRepo Content API
  slug: skillrepo-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-content-api-openapi.yml
- filename: skillrepo-dev-library-api-openapi.yml
  format: yaml
  label: SkillRepo Library API
  slug: skillrepo-dev-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-library-api-openapi.yml
- filename: skillrepo-dev-skills-api-openapi.yml
  format: yaml
  label: SkillRepo Skills API
  slug: skillrepo-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-skills-api-openapi.yml
- filename: skillrepo-dev-system-api-openapi.yml
  format: yaml
  label: SkillRepo System API
  slug: skillrepo-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-system-api-openapi.yml
consequence_counts:
  read: 14
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SkillRepo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'SkillRepo exposes 21 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SkillRepo
provider_slug: skillrepo-dev
slug: skillrepo-dev-agentic-access
source_filename: skillrepo-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/skillrepo-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 14\n    acting: 7\n  by_consequence:\n    read: 14\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/library\n  method: get\n  operationId: syncLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/library\n  method: post\n  operationId: pushLibrarySkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skill-content\n  method: get\n  operationId: getSkillContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/validate\n  method: post\n  operationId: validateAccessKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/health\n  method: get\n  operationId: catalogHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/skills\n  method: get\n  operationId: listCatalogSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/library/refs\n  method: post\n  operationId: addLibraryRef\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/library/sync-receipts\n  method: post\n  operationId: postSyncReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/registry/health\n  method: get\n  operationId: registryHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/skills/search\n  method: get\n  operationId: searchSkills\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/library/{owner}/{name}\n  method: get\n  operationId: getLibraryEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/library/{owner}/{name}\n  method: delete\n  operationId: removeFromLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skills/{owner}/{name}\n  method: get\n  operationId: getSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/skills/{owner}/{name}\n\
  \  method: get\n  operationId: getCatalogSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/library/{owner}/{name}/publish\n  method: post\n  operationId: publishLibrarySkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/library/{owner}/{name}/unpublish\n  method: post\n  operationId: unpublishLibrarySkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/library/{owner}/{name}/versions\n\
  \  method: post\n  operationId: releaseLibraryVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/skills/{owner}/{name}/analysis\n  method: get\n  operationId: getCatalogSkillAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/skills/{owner}/{name}/content\n  method: get\n  operationId: getCatalogSkillContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/skills/{owner}/{name}/reviews\n  method: get\n  operationId: listCatalogSkillReviews\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/skills/{owner}/{name}/files/{path}\n  method: get\n  operationId: getCatalogSkillFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skillrepo-dev/agentic-access/skillrepo-dev-agentic-access.yml
summary_line: 21 operations · 7 acting
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Governance
- Registry
---
