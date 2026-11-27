---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: empryo-com-blog-api-openapi.yml
  format: yaml
  label: Empryo Blog API
  slug: empryo-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-blog-api-openapi.yml
- filename: empryo-com-docs-api-openapi.yml
  format: yaml
  label: Empryo Docs API
  slug: empryo-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-docs-api-openapi.yml
- filename: empryo-com-glossary-api-openapi.yml
  format: yaml
  label: Empryo Glossary API
  slug: empryo-com-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-glossary-api-openapi.yml
- filename: empryo-com-health-api-openapi.yml
  format: yaml
  label: Empryo Health API
  slug: empryo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-health-api-openapi.yml
- filename: empryo-com-latest-json-api-openapi.yml
  format: yaml
  label: Empryo Latest.json API
  slug: empryo-com-latest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-latest-json-api-openapi.yml
- filename: empryo-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: Empryo Llms Full.txt API
  slug: empryo-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-llms-full-txt-api-openapi.yml
- filename: empryo-com-llms-txt-api-openapi.yml
  format: yaml
  label: Empryo Llms.txt API
  slug: empryo-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-llms-txt-api-openapi.yml
- filename: empryo-com-manifest-api-openapi.yml
  format: yaml
  label: Empryo Manifest API
  slug: empryo-com-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-manifest-api-openapi.yml
- filename: empryo-com-morphs-api-openapi.yml
  format: yaml
  label: Empryo Morphs API
  slug: empryo-com-morphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-morphs-api-openapi.yml
- filename: empryo-com-morphs-schema-json-api-openapi.yml
  format: yaml
  label: Empryo Morphs.schema.json API
  slug: empryo-com-morphs-schema-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-morphs-schema-json-api-openapi.yml
- filename: empryo-com-releases-api-openapi.yml
  format: yaml
  label: Empryo Releases API
  slug: empryo-com-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-releases-api-openapi.yml
- filename: empryo-com-version-api-openapi.yml
  format: yaml
  label: Empryo Version API
  slug: empryo-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-version-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Empryo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Empryo exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Empryo
provider_slug: empryo-com
slug: empryo-com-agentic-access
source_filename: empryo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/empryo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/version\n  method: get\n  operationId: getLatestRelease\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/releases\n  method: get\n  operationId: listReleases\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs\n  method: get\n  operationId: listDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog\n  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/glossary\n  method: get\n  operationId: getGlossary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest.json\n  method: get\n  operationId: getReleaseManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method:\
  \ get\n  operationId: getLlmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullCorpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/{slug}.md\n  method: get\n  operationId: getDocMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/{slug}.md\n  method: get\n  operationId: getBlogPostMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/sections\n  method: get\n  operationId: docsSections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/search\n  method: get\n  operationId: docsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /morphs.schema.json\n  method: get\n  operationId: cellSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/tools/morphs/llms.txt\n  method: get\n  operationId: cellsLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/manifest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/morphs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/section\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/empryo-com/agentic-access/empryo-com-agentic-access.yml
summary_line: 18 operations
tags:
- Artificial Intelligence
- Coding
- Automation
- Developer Tools
- Open Source
- Company
---
