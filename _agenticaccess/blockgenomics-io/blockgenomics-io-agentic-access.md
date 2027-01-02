---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 20
api_specs:
- filename: blockgenomics-io-agents-api-openapi.yml
  format: yaml
  label: Block Genomics Agents API
  slug: blockgenomics-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-agents-api-openapi.yml
- filename: blockgenomics-io-auth-api-openapi.yml
  format: yaml
  label: Block Genomics Auth API
  slug: blockgenomics-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-auth-api-openapi.yml
- filename: blockgenomics-io-block-api-openapi.yml
  format: yaml
  label: Block Genomics Block API
  slug: blockgenomics-io-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-block-api-openapi.yml
- filename: blockgenomics-io-discovery-api-openapi.yml
  format: yaml
  label: Block Genomics Discovery API
  slug: blockgenomics-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-discovery-api-openapi.yml
- filename: blockgenomics-io-experiences-api-openapi.yml
  format: yaml
  label: Block Genomics Experiences API
  slug: blockgenomics-io-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-experiences-api-openapi.yml
- filename: blockgenomics-io-identity-api-openapi.yml
  format: yaml
  label: Block Genomics Identity API
  slug: blockgenomics-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-identity-api-openapi.yml
- filename: blockgenomics-io-sandbox-api-openapi.yml
  format: yaml
  label: Block Genomics Sandbox API
  slug: blockgenomics-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-sandbox-api-openapi.yml
- filename: blockgenomics-io-world-api-openapi.yml
  format: yaml
  label: Block Genomics World API
  slug: blockgenomics-io-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-world-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 2
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Block Genomics Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/agents/{agentId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/agents/{agentId}/token
operation_count: 41
overview: 'Block Genomics exposes 41 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 19 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Block Genomics
provider_slug: blockgenomics-io
slug: blockgenomics-io-agentic-access
source_filename: blockgenomics-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/blockgenomics-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 21\n    connected: 20\n  by_consequence:\n    write: 19\n    read: 20\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/sandbox/key\n  method: post\n  operationId: createSandboxKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/whoami\n  method: get\n  operationId: getSandboxWhoami\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/verify\n  method: get\n  operationId: getOwnership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/{height}\n  method: get\n  operationId: getOwnershipByHeight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/ownership/sync\n  method: post\n  operationId: syncOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/blocks/{height}\n  method: get\n  operationId: getBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks/{height}/market\n  method: get\n  operationId: getBlockMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks/{height}/parcels\n  method: get\n  operationId: listBlockParcels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks/{height}/parcels/{txIndex}/customize\n  method: post\n  operationId: customizeParcel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/world\n  method: get\n  operationId: getWorld\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/world\n  method: post\n  operationId: createWorldObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/world/batch\n  method: post\n  operationId: batchWorldOps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/world/{id}\n  method: patch\n  operationId: updateWorldObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/world/{id}\n  method: delete\n  operationId: deleteWorldObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/world/terrain\n  method: get\n  operationId: getBlockTerrain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/world/terrain\n  method: post\n  operationId: updateBlockTerrain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/by-wallet/{address}\n  method: get\n  operationId: getIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/profiles/by-wallet/{address}\n  method: get\n  operationId: getProfiles\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/profiles/by-block/{height}\n  method: get\n  operationId: getProfilesByBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/challenge\n  method: post\n  operationId: requestChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify\n  method: post\n  operationId: claimBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify\n  method: get\n  operationId: checkHandleAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}\n  method: patch\n  operationId: updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/agents/{agentId}\n  method: delete\n  operationId: revokeAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agents/{agentId}/heartbeat\n  method: post\n  operationId: agentHeartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/events\n  method: get\n  operationId: pollAgentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/brief\n\
  \  method: post\n  operationId: postAgentBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/token\n  method: post\n  operationId: rotateAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/token\n  method: delete\n  operationId: revokeAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agents/{agentId}/briefs\n  method: get\n  operationId: listAgentBriefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/block/{blockHeight}\n  method: get\n  operationId: listAgentsOnBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences\n  method: get\n  operationId: listExperiences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences\n  method: post\n  operationId: registerExperience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiences/{id}\n  method: get\n  operationId: getExperience\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences/{id}\n  method: patch\n  operationId: updateExperience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiences/{id}\n  method: delete\n  operationId: deleteExperience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiences/{id}/probe\n  method: post\n  operationId: probeExperience\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiences/{id}/verify\n  method: get\n  operationId: verifyExperience\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blockgenomics-io/agentic-access/blockgenomics-io-agentic-access.yml
summary_line: 41 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- Bitcoin
- Ordinals
- AI Agents
- Identity
- MCP
- Blockchain
- Agent Identity
---
