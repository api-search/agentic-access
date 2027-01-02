---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: unicodekit-com-blocks-api-openapi.yml
  format: yaml
  label: UnicodeKit Blocks API
  slug: unicodekit-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-blocks-api-openapi.yml
- filename: unicodekit-com-characters-api-openapi.yml
  format: yaml
  label: UnicodeKit Characters API
  slug: unicodekit-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-characters-api-openapi.yml
- filename: unicodekit-com-collections-api-openapi.yml
  format: yaml
  label: UnicodeKit Collections API
  slug: unicodekit-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-collections-api-openapi.yml
- filename: unicodekit-com-emoji-api-openapi.yml
  format: yaml
  label: UnicodeKit Emoji API
  slug: unicodekit-com-emoji-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-emoji-api-openapi.yml
- filename: unicodekit-com-random-api-openapi.yml
  format: yaml
  label: UnicodeKit Random API
  slug: unicodekit-com-random-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-random-api-openapi.yml
- filename: unicodekit-com-related-api-openapi.yml
  format: yaml
  label: UnicodeKit Related API
  slug: unicodekit-com-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-related-api-openapi.yml
- filename: unicodekit-com-scripts-api-openapi.yml
  format: yaml
  label: UnicodeKit Scripts API
  slug: unicodekit-com-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-scripts-api-openapi.yml
- filename: unicodekit-com-search-api-openapi.yml
  format: yaml
  label: UnicodeKit Search API
  slug: unicodekit-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicodekit-com/openapi/unicodekit-com-search-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UnicodeKit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'UnicodeKit exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UnicodeKit
provider_slug: unicodekit-com
slug: unicodekit-com-agentic-access
source_filename: unicodekit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/unicodekit-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchCharacters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /characters\n  method: get\n  operationId: listCharacters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /characters/{codepoint}\n  method: get\n  operationId: getCharacter\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /related/{codepoint}\n  method: get\n  operationId: relatedCharacters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /random\n  method: get\n  operationId: randomCharacter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emoji\n  method: get\n  operationId: listEmoji\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocks\n  method: get\n  operationId: listBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scripts\n\
  \  method: get\n  operationId: listScripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/unicodekit-com/agentic-access/unicodekit-com-agentic-access.yml
summary_line: 9 operations
tags:
- Unicode
- Symbols
- Emojis
- Text Tools
- Developer Resources
---
