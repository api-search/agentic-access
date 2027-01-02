---
acting_count: 0
action_class_counts:
  connected: 46
api_specs:
- filename: scryfall-bulk-data-api-openapi.yml
  format: yaml
  label: Scryfall Bulk Data API
  slug: scryfall-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-bulk-data-api-openapi.yml
- filename: scryfall-cards-api-openapi.yml
  format: yaml
  label: Scryfall Cards API
  slug: scryfall-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-cards-api-openapi.yml
- filename: scryfall-catalogs-api-openapi.yml
  format: yaml
  label: Scryfall Catalogs API
  slug: scryfall-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-catalogs-api-openapi.yml
- filename: scryfall-migrations-api-openapi.yml
  format: yaml
  label: Scryfall Migrations API
  slug: scryfall-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-migrations-api-openapi.yml
- filename: scryfall-rulings-api-openapi.yml
  format: yaml
  label: Scryfall Rulings API
  slug: scryfall-rulings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-rulings-api-openapi.yml
- filename: scryfall-sets-api-openapi.yml
  format: yaml
  label: Scryfall Sets API
  slug: scryfall-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-sets-api-openapi.yml
- filename: scryfall-symbology-api-openapi.yml
  format: yaml
  label: Scryfall Symbology API
  slug: scryfall-symbology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scryfall/openapi/scryfall-symbology-api-openapi.yml
consequence_counts:
  read: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scryfall Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'Scryfall exposes 46 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scryfall
provider_slug: scryfall
slug: scryfall-agentic-access
source_filename: scryfall-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/scryfall-bulk-data-api-openapi.yml, openapi/scryfall-cards-api-openapi.yml,\n  openapi/scryfall-catalogs-api-openapi.yml, openapi/scryfall-migrations-api-openapi.yml, openapi/scryfall-rulings-api-openapi.yml,\n  openapi/scryfall-sets-api-openapi.yml, openapi/scryfall-symbology-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 46\n  by_consequence:\n    read: 46\n  human_in_the_loop_required: 0\noperations:\n- path: /bulk-data\n  method: get\n  operationId: listBulkData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-data/{id}\n\
  \  method: get\n  operationId: getBulkDataById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk-data/{type}\n  method: get\n  operationId: getBulkDataByType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/search\n  method: get\n  operationId: searchCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/named\n  method: get\n  operationId: getCardByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/autocomplete\n  method: get\n  operationId: autocompleteCardNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/random\n  method: get\n  operationId: getRandomCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/collection\n  method: post\n  operationId: getCardCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{id}\n  method: get\n  operationId: getCardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{code}/{number}\n  method: get\n  operationId: getCardBySetAndNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{code}/{number}/{lang}\n  method: get\n\
  \  operationId: getLocalizedCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/multiverse/{id}\n  method: get\n  operationId: getCardByMultiverseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/mtgo/{id}\n  method: get\n  operationId: getCardByMtgoId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/arena/{id}\n  method: get\n  operationId: getCardByArenaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/tcgplayer/{id}\n  method: get\n  operationId: getCardByTcgplayerId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/cardmarket/{id}\n  method: get\n  operationId: getCardByCardmarketId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/card-names\n  method: get\n  operationId: catalogCardNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/artist-names\n  method: get\n  operationId: catalogArtistNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/word-bank\n  method: get\n  operationId: catalogWordBank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/creature-types\n\
  \  method: get\n  operationId: catalogCreatureTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/planeswalker-types\n  method: get\n  operationId: catalogPlaneswalkerTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/land-types\n  method: get\n  operationId: catalogLandTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/artifact-types\n  method: get\n  operationId: catalogArtifactTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/enchantment-types\n  method: get\n  operationId: catalogEnchantmentTypes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/spell-types\n  method: get\n  operationId: catalogSpellTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/powers\n  method: get\n  operationId: catalogPowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/toughnesses\n  method: get\n  operationId: catalogToughnesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/loyalties\n  method: get\n  operationId: catalogLoyalties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /catalog/keyword-abilities\n  method: get\n  operationId: catalogKeywordAbilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/keyword-actions\n  method: get\n  operationId: catalogKeywordActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/ability-words\n  method: get\n  operationId: catalogAbilityWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/watermarks\n  method: get\n  operationId: catalogWatermarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/supertypes\n  method: get\n  operationId: catalogSupertypes\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /migrations\n  method: get\n  operationId: listMigrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /migrations/{id}\n  method: get\n  operationId: getMigrationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{id}/rulings\n  method: get\n  operationId: getRulingsByCardId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/multiverse/{id}/rulings\n  method: get\n  operationId: getRulingsByMultiverseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/mtgo/{id}/rulings\n  method: get\n  operationId: getRulingsByMtgoId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/arena/{id}/rulings\n  method: get\n  operationId: getRulingsByArenaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{code}/{number}/rulings\n  method: get\n  operationId: getRulingsBySetAndNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets\n  method: get\n  operationId: listSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/{code}\n  method: get\n  operationId:\
  \ getSetByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/tcgplayer/{id}\n  method: get\n  operationId: getSetByTcgplayerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/{id}\n  method: get\n  operationId: getSetByScryfallId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbology\n  method: get\n  operationId: listSymbology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbology/parse-mana\n  method: get\n  operationId: parseMana\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scryfall/agentic-access/scryfall-agentic-access.yml
summary_line: 46 operations
tags:
- Magic The Gathering
- Card Data
- Open Data
- Free
- Community Funded
- Public APIs
- Gaming
- Card Games
---
