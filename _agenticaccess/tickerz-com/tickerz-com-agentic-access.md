---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 27
api_specs:
- filename: tickerz-com-arena-api-openapi.yml
  format: yaml
  label: Tickerz Arena API
  slug: tickerz-com-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-arena-api-openapi.yml
- filename: tickerz-com-assets-api-openapi.yml
  format: yaml
  label: Tickerz Assets API
  slug: tickerz-com-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-assets-api-openapi.yml
- filename: tickerz-com-changelog-api-openapi.yml
  format: yaml
  label: Tickerz Changelog API
  slug: tickerz-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-changelog-api-openapi.yml
- filename: tickerz-com-index-api-openapi.yml
  format: yaml
  label: Tickerz Index API
  slug: tickerz-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-index-api-openapi.yml
- filename: tickerz-com-machine-tier-api-openapi.yml
  format: yaml
  label: Tickerz Machine tier API
  slug: tickerz-com-machine-tier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-machine-tier-api-openapi.yml
- filename: tickerz-com-questions-api-openapi.yml
  format: yaml
  label: Tickerz Questions API
  slug: tickerz-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-questions-api-openapi.yml
- filename: tickerz-com-receipts-api-openapi.yml
  format: yaml
  label: Tickerz Receipts API
  slug: tickerz-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-receipts-api-openapi.yml
- filename: tickerz-com-status-api-openapi.yml
  format: yaml
  label: Tickerz Status API
  slug: tickerz-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-status-api-openapi.yml
- filename: tickerz-com-tape-api-openapi.yml
  format: yaml
  label: Tickerz Tape API
  slug: tickerz-com-tape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-tape-api-openapi.yml
- filename: tickerz-com-terminal-api-openapi.yml
  format: yaml
  label: Tickerz Terminal API
  slug: tickerz-com-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-terminal-api-openapi.yml
- filename: tickerz-com-webhooks-api-openapi.yml
  format: yaml
  label: Tickerz Webhooks API
  slug: tickerz-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-webhooks-api-openapi.yml
consequence_counts:
  read: 27
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tickerz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Tickerz exposes 31 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tickerz
provider_slug: tickerz-com
slug: tickerz-com-agentic-access
source_filename: tickerz-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tickerz-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 27\n    acting: 4\n  by_consequence:\n    read: 27\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /indices\n  method: get\n  operationId: listIndices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/search\n  method: get\n  operationId: findIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{ticker}\n  method: get\n  operationId:\
  \ getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{ticker}/history.csv\n  method: get\n  operationId: getIndexHistoryCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{ticker}/listing.json\n  method: get\n  operationId: getIndexListingKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{ticker}/rule\n  method: get\n  operationId: getIndexRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{ticker}/report\n  method: get\n  operationId: getIndexReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/close\n  method: get\n  operationId: getClose\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /board\n  method: get\n  operationId: getBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /base-rate/{symbol}\n  method: get\n  operationId: getBaseRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts\n  method: get\n  operationId: getReceipts\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscribe\n  method: post\n  operationId: subscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/confirm\n  method: get\n  operationId: confirmWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts/dataset\n  method: get\n  operationId: getReceiptsDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts/proof\n  method: get\n  operationId: getReceiptProof\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/{symbol}\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /board/at\n  method: get\n  operationId: getBoardAt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts/full\n  method: get\n\
  \  operationId: getReceiptsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions\n  method: get\n  operationId: listQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions/{id}\n  method: get\n  operationId: getQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions/{id}/answer\n  method: post\n  operationId: answerQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /indices/proof\n  method: get\n\
  \  operationId: getIndexProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arena\n  method: get\n  operationId: getArena\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arena/question/{id}\n  method: get\n  operationId: getArenaQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arena/forecast\n  method: post\n  operationId: submitArenaForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /indices/requests\n  method: post\n\
  \  operationId: nameANumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /indices/requests\n  method: get\n  operationId: countNamedNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tape\n  method: get\n  operationId: getTape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tickerz-com/agentic-access/tickerz-com-agentic-access.yml
summary_line: 31 operations · 4 acting
tags:
- Company
- Finance
- Cryptocurrency
- Data
- Index
---
