---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 58
api_specs:
- filename: heyresearch-xyz-agents-api-openapi.yml
  format: yaml
  label: HEY Research Lab Agents API
  slug: heyresearch-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-agents-api-openapi.yml
- filename: heyresearch-xyz-contracts-api-openapi.yml
  format: yaml
  label: HEY Research Lab Contracts API
  slug: heyresearch-xyz-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-contracts-api-openapi.yml
- filename: heyresearch-xyz-evidence-api-openapi.yml
  format: yaml
  label: HEY Research Lab Evidence API
  slug: heyresearch-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-evidence-api-openapi.yml
- filename: heyresearch-xyz-hey-api-openapi.yml
  format: yaml
  label: HEY Research Lab Hey API
  slug: heyresearch-xyz-hey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-hey-api-openapi.yml
- filename: heyresearch-xyz-market-api-openapi.yml
  format: yaml
  label: HEY Research Lab Market API
  slug: heyresearch-xyz-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-market-api-openapi.yml
- filename: heyresearch-xyz-partners-api-openapi.yml
  format: yaml
  label: HEY Research Lab Partners API
  slug: heyresearch-xyz-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-partners-api-openapi.yml
- filename: heyresearch-xyz-projects-api-openapi.yml
  format: yaml
  label: HEY Research Lab Projects API
  slug: heyresearch-xyz-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-projects-api-openapi.yml
- filename: heyresearch-xyz-research-api-openapi.yml
  format: yaml
  label: HEY Research Lab Research API
  slug: heyresearch-xyz-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-research-api-openapi.yml
- filename: heyresearch-xyz-status-api-openapi.yml
  format: yaml
  label: HEY Research Lab Status API
  slug: heyresearch-xyz-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyresearch-xyz/openapi/heyresearch-xyz-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 58
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HEY Research Lab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
operation_count: 59
overview: 'HEY Research Lab exposes 59 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 58 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HEY Research Lab
provider_slug: heyresearch-xyz
slug: heyresearch-xyz-agentic-access
source_filename: heyresearch-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/heyresearch-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 58\n    acting: 1\n  by_consequence:\n    read: 58\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/suggest\n  method: get\n  operationId: suggestProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}\n\
  \  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/snapshot\n  method: get\n  operationId: getProjectSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/coverage\n  method: get\n  operationId: getProjectCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/explain\n  method: get\n  operationId: explainProjectFact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/timeline\n  method: get\n  operationId: getProjectTimeline\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/history\n  method: get\n  operationId: getProjectHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/diff\n  method: get\n  operationId: getProjectDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/market\n  method: get\n  operationId: getProjectMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/relationships\n  method: get\n  operationId: getProjectRelationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/built-on\n  method: get\n  operationId: getProjectBuiltOn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/contracts\n  method: get\n  operationId: getProjectContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: get\n  operationId: compareProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/evidence/{id}\n  method: get\n\
  \  operationId: getEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contracts/{chainId}/{address}\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/{chainId}/{address}\n  method: get\n  operationId: lookupToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/builder\n  method: get\n  operationId: getPartnerBuilderCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scan\n  method: get\n  operationId: getPartnerScanCard\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proof-of-ship/attestation\n  method: get\n  operationId: getProofOfShipAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proof-of-ship/tie\n  method: get\n  operationId: getProofOfShipTie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proof-of-ship/ships\n  method: get\n  operationId: getProofOfShipShips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ships\n  method: get\n  operationId: listShips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/builders\n  method: get\n  operationId: listBuilders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hey/profile\n  method: get\n  operationId: getHeyProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent\n  method: get\n  operationId: describeAgentContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/{capability}\n  method: get\n  operationId: getAgentAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/receipts/validate\n  method: post\n  operationId: validateAgentResearchReceipt\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a\n  method: post\n  operationId: a2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/usage\n  method: get\n  operationId: getProjectUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/around/{eventId}\n  method: get\n\
  \  operationId: getProjectAroundEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/intelligence\n  method: get\n  operationId: getProjectIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/ask\n  method: get\n  operationId: askProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/market-moves\n  method: get\n  operationId: getProjectMarketMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{slug}/market-integrity\n  method: get\n  operationId: getProjectMarketIntegrity\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals/{id}\n  method: get\n  operationId: getSignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain\n  method: get\n  operationId: getChainDays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain/accelerating\n  method: get\n  operationId: listAcceleratingBuilders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/chain/build-market\n  method: get\n  operationId: getBuildMarketMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain/comebacks\n  method: get\n  operationId: listComebacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain/silence\n  method: get\n  operationId: listShippingInSilence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain/contract-changes\n  method: get\n  operationId: listContractChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chain/unlocks\n  method: get\n  operationId: listUpcomingUnlocks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4-hooks\n  method: get\n  operationId: listV4Hooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4-hooks/{address}\n  method: get\n  operationId: getV4Hook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/this-week\n  method: get\n  operationId: getThisWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/weekly\n  method: get\n  operationId: listWeeklyReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/reports/weekly/{week}\n  method: get\n  operationId: getWeeklyReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snapshots\n  method: get\n  operationId: getProjectSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/{chainId}\n  method: get\n  operationId: lookupTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/monthly\n  method: get\n  operationId: listMonthlyReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/monthly/{month}\n  method: get\n  operationId: getMonthlyReport\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/stats\n  method: get\n  operationId: getAgentStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export/projects\n  method: get\n  operationId: exportProjectsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/export/ships\n  method: get\n  operationId: exportShipsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/share/chain-day\n  method: get\n  operationId: getChainDayLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/heyresearch-xyz/agentic-access/heyresearch-xyz-agentic-access.yml
summary_line: 59 operations · 1 acting
tags:
- Blockchain
- Data
- Decentralized Finance
- Community
---
