---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 18
api_specs:
- filename: arcadeindex-io-catalog-api-openapi.yml
  format: yaml
  label: ArcadeIndex Catalog API
  slug: arcadeindex-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-catalog-api-openapi.yml
- filename: arcadeindex-io-games-api-openapi.yml
  format: yaml
  label: ArcadeIndex Games API
  slug: arcadeindex-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-games-api-openapi.yml
- filename: arcadeindex-io-hosting-api-openapi.yml
  format: yaml
  label: ArcadeIndex Hosting API
  slug: arcadeindex-io-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-hosting-api-openapi.yml
- filename: arcadeindex-io-keys-api-openapi.yml
  format: yaml
  label: ArcadeIndex Keys API
  slug: arcadeindex-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-keys-api-openapi.yml
- filename: arcadeindex-io-playtests-api-openapi.yml
  format: yaml
  label: ArcadeIndex Playtests API
  slug: arcadeindex-io-playtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-playtests-api-openapi.yml
- filename: arcadeindex-io-publish-api-openapi.yml
  format: yaml
  label: ArcadeIndex Publish API
  slug: arcadeindex-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-publish-api-openapi.yml
- filename: arcadeindex-io-submissions-api-openapi.yml
  format: yaml
  label: ArcadeIndex Submissions API
  slug: arcadeindex-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-submissions-api-openapi.yml
- filename: arcadeindex-io-taxonomy-api-openapi.yml
  format: yaml
  label: ArcadeIndex Taxonomy API
  slug: arcadeindex-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-taxonomy-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ArcadeIndex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /playtests/{id}/steps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /publish
operation_count: 26
overview: 'ArcadeIndex exposes 26 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ArcadeIndex
provider_slug: arcadeindex-io
slug: arcadeindex-io-agentic-access
source_filename: arcadeindex-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/arcadeindex-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 18\n    acting: 8\n  by_consequence:\n    read: 18\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /games/search\n  method: get\n  operationId: searchGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/trending\n  method: get\n  operationId: trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/new\n  method:\
  \ get\n  operationId: newGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/random\n  method: get\n  operationId: randomGame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{id}\n  method: get\n  operationId: getGame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{id}/similar\n  method: get\n  operationId: gamesLike\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/snapshot\n  method: get\n  operationId: catalogSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /catalog/export\n  method: get\n  operationId: catalogExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxonomy/genres\n  method: get\n  operationId: genres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxonomy/moods\n  method: get\n  operationId: moods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submissions\n  method: post\n  operationId: createSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /submissions/{ticket}\n  method: get\n  operationId: getSubmission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: get\n  operationId: selfServeKeyInstructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: createSelfServeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/{id}/playtest\n  method: get\n  operationId: playtestReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /playtests\n  method: post\n  operationId: playtestOpen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playtests\n  method: get\n  operationId: playtestList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playtests/eligible\n  method: get\n  operationId: playtestEligible\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playtests/{id}\n  method: get\n  operationId: playtestGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playtests/{id}\n\
  \  method: delete\n  operationId: playtestEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playtests/{id}/steps\n  method: post\n  operationId: playtestStep\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/{id}/controls\n  method: get\n  operationId: gameControls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publish\n  method: post\n  operationId:\
  \ publishGame\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hosting/requests\n  method: post\n  operationId: startHostingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hosting/requests/poll\n  method: post\n  operationId: pollHostingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /games/{id}/scores\n  method: get\n  operationId: gameScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arcadeindex-io/agentic-access/arcadeindex-io-agentic-access.yml
summary_line: 26 operations · 8 acting
tags:
- Company
- Games
- Browser Games
- Catalog
- Search
- MCP
- Agents
- Recommendations
---
