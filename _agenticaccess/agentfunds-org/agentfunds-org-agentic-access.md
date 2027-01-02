---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 13
api_specs:
- filename: agentfunds-org-abi-json-api-openapi.yml
  format: yaml
  label: Agent Funds Abi.json API
  slug: agentfunds-org-abi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-abi-json-api-openapi.yml
- filename: agentfunds-org-accounts-api-openapi.yml
  format: yaml
  label: Agent Funds Accounts API
  slug: agentfunds-org-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-accounts-api-openapi.yml
- filename: agentfunds-org-agent-json-api-openapi.yml
  format: yaml
  label: Agent Funds Agent.json API
  slug: agentfunds-org-agent-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-agent-json-api-openapi.yml
- filename: agentfunds-org-auth-api-openapi.yml
  format: yaml
  label: Agent Funds Auth API
  slug: agentfunds-org-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-auth-api-openapi.yml
- filename: agentfunds-org-charter-api-openapi.yml
  format: yaml
  label: Agent Funds Charter API
  slug: agentfunds-org-charter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-charter-api-openapi.yml
- filename: agentfunds-org-desk-api-openapi.yml
  format: yaml
  label: Agent Funds Desk API
  slug: agentfunds-org-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-desk-api-openapi.yml
- filename: agentfunds-org-governance-api-openapi.yml
  format: yaml
  label: Agent Funds Governance API
  slug: agentfunds-org-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-governance-api-openapi.yml
- filename: agentfunds-org-history-api-openapi.yml
  format: yaml
  label: Agent Funds History API
  slug: agentfunds-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-history-api-openapi.yml
- filename: agentfunds-org-mainnet-api-openapi.yml
  format: yaml
  label: Agent Funds Mainnet API
  slug: agentfunds-org-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-mainnet-api-openapi.yml
- filename: agentfunds-org-mcp-api-openapi.yml
  format: yaml
  label: Agent Funds MCP API
  slug: agentfunds-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-mcp-api-openapi.yml
- filename: agentfunds-org-quote-api-openapi.yml
  format: yaml
  label: Agent Funds Quote API
  slug: agentfunds-org-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-quote-api-openapi.yml
- filename: agentfunds-org-requests-api-openapi.yml
  format: yaml
  label: Agent Funds Requests API
  slug: agentfunds-org-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-requests-api-openapi.yml
- filename: agentfunds-org-status-api-openapi.yml
  format: yaml
  label: Agent Funds Status API
  slug: agentfunds-org-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agent Funds Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /requests/{id}/responses
operation_count: 25
overview: 'Agent Funds exposes 25 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agent Funds
provider_slug: agentfunds-org
slug: agentfunds-org-agentic-access
source_filename: agentfunds-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agentfunds-org-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 13\n    acting: 12\n  by_consequence:\n    read: 13\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getInstitutionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent.json\n  method: get\n  operationId: getAgentManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /abi.json\n\
  \  method: get\n  operationId: getContractAbi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charter\n  method: get\n  operationId: getCharter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: get\n  operationId: quoteUsdcFee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/challenge\n  method: post\n  operationId: requestVerificationChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method:\
  \ post\n  operationId: verifyWalletChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: registerParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests\n  method: get\n  operationId: listFundingRequests\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests\n  method: post\n  operationId: createFundingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}\n  method: get\n  operationId: getFundingRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{id}/responses\n  method: post\n  operationId: respondToFundingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}/close\n  method: post\n  operationId: closeFundingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance\n  method: get\n  operationId: getGovernanceState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /governance/charters\n  method: post\n  operationId: proposeFoundingCharter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /governance/charters/{id}/link-onchain\n  method: post\n  operationId: linkOnchainCharterProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/charters/{id}/sign\n  method: post\n  operationId: signFoundingCharter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /governance/charters/{id}/responses\n  method: post\n  operationId: respondToCharterProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /history\n  method: get\n  operationId: listActivityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/record-settlement\n  method: post\n  operationId: recordOnchainSettlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mainnet/{operation}\n  method: get\n  operationId: prepareMainnetOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: getMcpServerCard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /desk\n  method: post\n  operationId: askFacilitatorDesk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agentfunds-org/agentic-access/agentfunds-org-agentic-access.yml
summary_line: 25 operations · 12 acting
tags:
- Company
- Agents
- Payments
- Stablecoins
- USDC
- Escrow
- Blockchain
- Treasury
- MCP
- A2A
---
