---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 38
api_specs:
- filename: curse-categories-api-openapi.yml
  format: yaml
  label: Curse Categories API
  slug: curse-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-categories-api-openapi.yml
- filename: curse-files-api-openapi.yml
  format: yaml
  label: Curse Files API
  slug: curse-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-files-api-openapi.yml
- filename: curse-games-api-openapi.yml
  format: yaml
  label: Curse Games API
  slug: curse-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-games-api-openapi.yml
- filename: curse-minecraft-api-openapi.yml
  format: yaml
  label: Curse Minecraft API
  slug: curse-minecraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-minecraft-api-openapi.yml
- filename: curse-mods-api-openapi.yml
  format: yaml
  label: Curse Mods API
  slug: curse-mods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-mods-api-openapi.yml
- filename: curse-subscriptions-api-openapi.yml
  format: yaml
  label: Curse Subscriptions API
  slug: curse-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-subscriptions-api-openapi.yml
- filename: curse-usermods-api-openapi.yml
  format: yaml
  label: Curse User Mods API
  slug: curse-usermods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curse/openapi/curse-usermods-api-openapi.yml
consequence_counts:
  read: 38
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Curse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Curse exposes 44 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Curse
provider_slug: curse
slug: curse-agentic-access
source_filename: curse-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/curse-categories-api-openapi.yml, openapi/curse-files-api-openapi.yml, openapi/curse-games-api-openapi.yml,\n  openapi/curse-minecraft-api-openapi.yml, openapi/curse-mods-api-openapi.yml, openapi/curse-subscriptions-api-openapi.yml,\n  openapi/curse-usermods-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 38\n    acting: 6\n  by_consequence:\n    read: 38\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/categories\n  method: get\n  operationId: GetCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/mods/{modId}/files/{fileId}\n  method: get\n  operationId: GetModFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/files\n  method: get\n  operationId: GetModFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/files\n  method: post\n  operationId: GetFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/files/{fileId}/changelog\n  method: get\n  operationId: GetModFileChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/files/{fileId}/download-url\n  method: get\n  operationId: GetModFileDownloadURL\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/files/{fileId}/download-info\n  method: get\n  operationId: GetModFileDownloadURL2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/files/{newFileId}/deltas/{oldFileId}\n  method: get\n  operationId: GetModFile2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games\n  method: get\n  operationId: GetGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{gameId}\n  method: get\n  operationId: GetGame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{gameId}/versions\n  method: get\n  operationId: GetVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{gameId}/version-types\n  method: get\n  operationId: GetVersionTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/games/{gameId}/versions\n  method: get\n  operationId: GetVersions-V2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/games/{gameId}/additional-client-featured-projects\n  method: get\n  operationId: GetAdditionalClientFeaturedProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/minecraft/version\n  method: get\n  operationId: GetMinecraftVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/minecraft/version/{gameVersionString}\n  method: get\n  operationId: GetSpecificMinecraftVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/minecraft/modloader\n  method: get\n  operationId: GetMinecraftModLoaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/minecraft/modloader/{modLoaderName}\n  method: get\n  operationId: GetSpecificMinecraftModLoader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/mods/search\n  method: get\n  operationId: SearchMods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/app-search\n  method: post\n  operationId: AppModsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mods/{modId}\n  method: get\n  operationId: GetMod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/get-mods-by-ids\n  method: post\n  operationId: GetMods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/mods\n  method: post\n  operationId: GetMods2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/featured\n  method: post\n  operationId: GetFeaturedMods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/{modId}/description\n  method: get\n  operationId: GetModDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/app-highlights\n  method: get\n  operationId: Mods_GetAppModHighlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mods/highlights\n  method: post\n  operationId: GetModHighlights\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/mods/highlights\n  method: post\n  operationId: GetModHighlights2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/mods\n  method: get\n  operationId: Mods_GetById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mods/app-highlights\n  method: get\n  operationId: Mods_GetAppModHighlights2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mods/highlights\n  method: post\n  operationId: GetModHighlights22\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/mods/search\n  method: get\n  operationId: SearchMods2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mods/community-picks-candidates\n  method: post\n  operationId: Mods_GetCommunityPicksCandidates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/mods/app-search\n  method: post\n  operationId: AppModsSearch2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/mods/{modId}\n \
  \ method: get\n  operationId: GetMod2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mods/get-mods-by-ids\n  method: post\n  operationId: GetMods22\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mods/featured\n  method: post\n  operationId: GetFeaturedMods2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/mods/subscriptions\n  method: get\n  operationId: GetModsSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/mods/subscriptions/ids\n  method: get\n  operationId: GetModsSubscriptions2\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/mods/subscriptions/subscribe\n  method: post\n  operationId: AddAListOfModIdsToTheUser'sSubscribedMods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/mods/subscriptions/subscribe/{modId}\n  method: post\n  operationId: AddAModIdToTheUser'sSubscribedMods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/mods/subscriptions/unsubscribe/{modId}\n  method: post\n  operationId:\
  \ RemoveAModIdFromTheUser'sSubscribedMods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/mods\n  method: get\n  operationId: GetUserMods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/my-library/search\n  method: get\n  operationId: SearchUserLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/curse/agentic-access/curse-agentic-access.yml
summary_line: 44 operations · 6 acting
tags:
- Company
- Gaming
- MODS
- Minecraft
- Game Content
- Developer Platform
- Catalog
---
