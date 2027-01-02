---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 41
api_specs:
- filename: ada-anvil-io-analytics-api-openapi.yml
  format: yaml
  label: Anvil Analytics API
  slug: ada-anvil-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-analytics-api-openapi.yml
- filename: ada-anvil-io-blueprints-api-openapi.yml
  format: yaml
  label: Anvil Blueprints API
  slug: ada-anvil-io-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-blueprints-api-openapi.yml
- filename: ada-anvil-io-marketplace-api-openapi.yml
  format: yaml
  label: Anvil Marketplace API
  slug: ada-anvil-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-marketplace-api-openapi.yml
- filename: ada-anvil-io-otc-api-openapi.yml
  format: yaml
  label: Anvil OTC API
  slug: ada-anvil-io-otc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-otc-api-openapi.yml
- filename: ada-anvil-io-schemas-api-openapi.yml
  format: yaml
  label: Anvil Schemas API
  slug: ada-anvil-io-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-schemas-api-openapi.yml
- filename: ada-anvil-io-tournaments-api-openapi.yml
  format: yaml
  label: Anvil Tournaments API
  slug: ada-anvil-io-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-tournaments-api-openapi.yml
- filename: ada-anvil-io-transactions-api-openapi.yml
  format: yaml
  label: Anvil Transactions API
  slug: ada-anvil-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-transactions-api-openapi.yml
- filename: ada-anvil-io-utils-api-openapi.yml
  format: yaml
  label: Anvil Utils API
  slug: ada-anvil-io-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-utils-api-openapi.yml
- filename: ada-anvil-io-validators-api-openapi.yml
  format: yaml
  label: Anvil Validators API
  slug: ada-anvil-io-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-validators-api-openapi.yml
- filename: ada-anvil-io-vestings-api-openapi.yml
  format: yaml
  label: Anvil Vestings API
  slug: ada-anvil-io-vestings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-vestings-api-openapi.yml
- filename: ada-anvil-io-wallets-api-openapi.yml
  format: yaml
  label: Anvil Wallets API
  slug: ada-anvil-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada-anvil-io/openapi/ada-anvil-io-wallets-api-openapi.yml
consequence_counts:
  physical: 6
  read: 41
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Anvil Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /marketplace/wallets/{address}/trades/{outputRef}/decline
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /otc/orders/make
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /otc/orders/match
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /otc/orders/{outputId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /otc/orders/{outputId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /otc/orders/{outputId}/take
operation_count: 78
overview: 'Anvil exposes 78 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 31 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anvil
provider_slug: ada-anvil-io
slug: ada-anvil-io-agentic-access
source_filename: ada-anvil-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/ada-anvil-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 78\n  by_action_class:\n    connected: 41\n    acting: 37\n  by_consequence:\n    read: 41\n    write: 31\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics/transactions\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/build\n  method: post\n  operationId: build\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/parse\n  method: post\n  operationId: parse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/submit\n  method: post\n  operationId: submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validators/{hash}/apply-params\n  method: post\n  operationId: applyParams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validators/{hash}/address\n  method: get\n  operationId: getAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validators/{hash}/parse\n  method: post\n  operationId: parse1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validators/{hash}/serialize\n  method: post\n  operationId: serialize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validators/{hash}/update-ref\n  method: post\n  operationId: updateRef\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utils/addresses/info\n  method: post\n  operationId: getAddressInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utils/addresses/parse\n  method: post\n  operationId: parseAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /utils/native-scripts/parse\n  method: post\n  operationId: parseNativeScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utils/native-scripts/serialize\n  method: post\n  operationId: serializeNativeScript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utils/network/slot-to-time\n  method: post\n  operationId: slotToTime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utils/network/time-to-slot\n  method: post\n  operationId: timeToSlot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schemas/parse\n  method: post\n  operationId: parse2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schemas/serialize\n  method: post\n  operationId: serialize1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprints/apply-params\n  method: post\n  operationId: applyParams1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprints/\n  method: get\n  operationId: find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blueprints/\n  method: delete\n  operationId: remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /blueprints/\n  method: post\n  operationId: upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blueprints/{blueprintId}/validators\n  method: patch\n  operationId: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallets/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/balance/json\n\
  \  method: get\n  operationId: getBalanceJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/utxos\n  method: get\n  operationId: getUtxos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vestings/claim\n  method: post\n  operationId: claim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vestings/cancel\n  method: post\n  operationId: cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vestings/create\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vestings/\n  method: get\n  operationId: getAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vestings/tokens\n  method: get\n  operationId: getTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vestings/submit\n  method: post\n  operationId: submit1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/orders/{outputId}\n  method: delete\n  operationId: cancel1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/orders/{outputId}\n  method: put\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/orders\n\
  \  method: get\n  operationId: getAll1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /otc/orders/make\n  method: post\n  operationId: make\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/orders/match\n  method: post\n  operationId: match\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/submit\n\
  \  method: post\n  operationId: submit2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/orders/{outputId}/take\n  method: post\n  operationId: take\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /otc/stats/overview\n  method: get\n  operationId: overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /otc/stats/largest-order-filled\n  method: get\n  operationId:\
  \ largestOrderFilled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /otc/stats/most-traded-tokens\n  method: get\n  operationId: mostTradedTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments/{tournamentId}/participants\n  method: post\n  operationId: addParticipants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tournaments/submit-tx\n  method: post\n  operationId: submitTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tournaments/\n  method: post\n  operationId: create1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tournaments/\n  method: get\n  operationId: getTournaments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments/{tournamentId}/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /tournaments/{tournamentId}/unregister\n  method: post\n  operationId: unregister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tournaments/{tournamentId}/registrations\n  method: get\n  operationId: getRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments/{tournamentId}\n  method: get\n  operationId: getTournament\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments/{tournamentId}/settle\n  method: patch\n  operationId: settle\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets/{assetName}/activity\n  method: get\n  operationId: assets-getAssetActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets/{assetName}/attributes\n  method: get\n  operationId: assets-getAssetAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /marketplace/collections/{identifier}/assets/{assetName}/files\n  method: get\n  operationId: assets-getAssetFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets/{assetName}\n  method: get\n  operationId: assets-getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets/{assetName}/listing\n  method: get\n  operationId: assets-getAssetListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets/{assetName}/offer\n  method: get\n  operationId: assets-getAssetOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/activity\n  method: get\n  operationId: collections-getCollectionActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/assets\n  method: get\n  operationId: collections-getCollectionAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}\n  method: get\n  operationId: collections-getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/filters\n  method: get\n  operationId: collections-getCollectionFilters\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/collections/{identifier}/offers\n  method: get\n  operationId: collections-getCollectionOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/trades/{initialOutputRef}\n  method: get\n  operationId: trades-getTrade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/transactions/build\n  method: post\n  operationId: transactions-buildTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /marketplace/transactions/check\n  method: post\n  operationId: transactions-checkTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/wallets/{address}/activity\n  method: get\n  operationId: wallets-getWalletActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/assets\n  method: get\n  operationId: wallets-getWalletAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/counts\n  method: get\n  operationId: wallets-getWalletCounts\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/offers\n  method: get\n  operationId: wallets-getWalletOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/trades\n  method: get\n  operationId: wallets-getWalletTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/collection-offers\n  method: get\n  operationId: wallets-getWalletCollectionOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/listings\n  method: get\n  operationId: wallets-getWalletListings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/migration-estimate\n  method: get\n  operationId: wallets-getWalletMigrationEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/trades/counts\n  method: get\n  operationId: wallets-getWalletTradesCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/trades/{initialOutputRef}/activity\n  method: get\n  operationId: wallets-getWalletTradeActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/wallets/{address}/trades/{outputRef}/decline\n\
  \  method: post\n  operationId: wallets-declineWalletTrade\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/wallets/{address}/owned-count\n  method: get\n  operationId: wallets-getWalletOwnedCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/listings/{outputRef}/assets\n  method: get\n  operationId: listings-getListingAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ada-anvil-io/agentic-access/ada-anvil-io-agentic-access.yml
summary_line: 78 operations · 37 acting
tags:
- Company
- Blockchain
- Cardano
- Web3
- NFT
- Smart Contracts
- Transactions
- Wallets
---
