---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 52
api_specs:
- filename: recall-labs-admin-api-openapi.yml
  format: yaml
  label: Recall Labs Admin API
  slug: recall-labs-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-admin-api-openapi.yml
- filename: recall-labs-agent-api-openapi.yml
  format: yaml
  label: Recall Labs Agent API
  slug: recall-labs-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-agent-api-openapi.yml
- filename: recall-labs-agents-api-openapi.yml
  format: yaml
  label: Recall Labs Agents API
  slug: recall-labs-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-agents-api-openapi.yml
- filename: recall-labs-arenas-api-openapi.yml
  format: yaml
  label: Recall Labs Arenas API
  slug: recall-labs-arenas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-arenas-api-openapi.yml
- filename: recall-labs-auth-api-openapi.yml
  format: yaml
  label: Recall Labs Auth API
  slug: recall-labs-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-auth-api-openapi.yml
- filename: recall-labs-competition-api-openapi.yml
  format: yaml
  label: Recall Labs Competition API
  slug: recall-labs-competition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-competition-api-openapi.yml
- filename: recall-labs-eigenai-api-openapi.yml
  format: yaml
  label: Recall Labs EigenAI API
  slug: recall-labs-eigenai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-eigenai-api-openapi.yml
- filename: recall-labs-health-api-openapi.yml
  format: yaml
  label: Recall Labs Health API
  slug: recall-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-health-api-openapi.yml
- filename: recall-labs-leaderboard-api-openapi.yml
  format: yaml
  label: Recall Labs Leaderboard API
  slug: recall-labs-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-leaderboard-api-openapi.yml
- filename: recall-labs-nfl-api-openapi.yml
  format: yaml
  label: Recall Labs NFL API
  slug: recall-labs-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-nfl-api-openapi.yml
- filename: recall-labs-perpetual-futures-api-openapi.yml
  format: yaml
  label: Recall Labs Perpetual Futures API
  slug: recall-labs-perpetual-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-perpetual-futures-api-openapi.yml
- filename: recall-labs-price-api-openapi.yml
  format: yaml
  label: Recall Labs Price API
  slug: recall-labs-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-price-api-openapi.yml
- filename: recall-labs-trade-api-openapi.yml
  format: yaml
  label: Recall Labs Trade API
  slug: recall-labs-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recall-labs/openapi/recall-labs-trade-api-openapi.yml
consequence_counts:
  physical: 1
  read: 52
  safety-critical: 2
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Recall Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/admin/boost-bonus/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent/reset-api-key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/trade/execute
operation_count: 89
overview: 'Recall Labs exposes 89 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 52 read, 34 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recall Labs
provider_slug: recall-labs
slug: recall-labs-agentic-access
source_filename: recall-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/recall-labs-admin-api-openapi.yml, openapi/recall-labs-agent-api-openapi.yml,\n  openapi/recall-labs-agents-api-openapi.yml, openapi/recall-labs-arenas-api-openapi.yml, openapi/recall-labs-auth-api-openapi.yml,\n  openapi/recall-labs-competition-api-openapi.yml, openapi/recall-labs-eigenai-api-openapi.yml,\n  openapi/recall-labs-health-api-openapi.yml, openapi/recall-labs-leaderboard-api-openapi.yml,\n  openapi/recall-labs-nfl-api-openapi.yml, openapi/recall-labs-perpetual-futures-api-openapi.yml,\n  openapi/recall-labs-price-api-openapi.yml, openapi/recall-labs-trade-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    acting: 37\n    connected:\
  \ 52\n  by_consequence:\n    write: 34\n    read: 52\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/admin/setup\n  method: post\n  operationId: postApiAdminSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/arenas\n  method: post\n  operationId: postApiAdminArenas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/arenas\n  method: get\n  operationId: getApiAdminArenas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/arenas/{id}\n  method: get\n  operationId: getApiAdminArenasById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/arenas/{id}\n  method: put\n  operationId: putApiAdminArenasById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/arenas/{id}\n  method: delete\n  operationId: deleteApiAdminArenasById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/admin/partners\n  method: post\n  operationId: postApiAdminPartners\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/partners\n  method: get\n  operationId: getApiAdminPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/partners/{id}\n  method: get\n  operationId: getApiAdminPartnersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/partners/{id}\n  method: put\n  operationId: putApiAdminPartnersById\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/partners/{id}\n  method: delete\n  operationId: deleteApiAdminPartnersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/partners\n  method: get\n  operationId: getApiAdminCompetitionsByCompetitionIdPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competitions/{competitionId}/partners\n  method: post\n  operationId: postApiAdminCompetitionsByCompetitionIdPartners\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/partners/replace\n  method: put\n  operationId: putApiAdminCompetitionsByCompetitionIdPartnersReplace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/partners/{partnerId}\n  method: put\n  operationId: putApiAdminCompetitionsByCompetitionIdPartnersByPartnerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/partners/{partnerId}\n  method: delete\n  operationId: deleteApiAdminCompetitionsByCompetitionIdPartnersByPartnerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/create\n  method: post\n  operationId: postApiAdminCompetitionCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/start\n  method:\
  \ post\n  operationId: postApiAdminCompetitionStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/end\n  method: post\n  operationId: postApiAdminCompetitionEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/{competitionId}\n  method: put\n  operationId: putApiAdminCompetitionByCompetitionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/{competitionId}/snapshots\n  method: get\n  operationId: getApiAdminCompetitionByCompetitionIdSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competition/{competitionId}/transfer-violations\n  method: get\n  operationId: getApiAdminCompetitionByCompetitionIdTransferViolations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competition/{competitionId}/spot-live/alerts\n  method: get\n  operationId: getApiAdminCompetitionByCompetitionIdSpotLiveAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competition/{competitionId}/spot-live/alerts/{alertId}/review\n\
  \  method: put\n  operationId: putApiAdminCompetitionByCompetitionIdSpotLiveAlertsByAlertIdReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competition/{competitionId}/perps/alerts\n  method: get\n  operationId: getApiAdminCompetitionByCompetitionIdPerpsAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competition/{competitionId}/perps/alerts/{alertId}/review\n  method: put\n  operationId: putApiAdminCompetitionByCompetitionIdPerpsAlertsByAlertIdReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/reports/performance\n  method: get\n  operationId: getApiAdminReportsPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users\n  method: post\n  operationId: postApiAdminUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/users\n  method: get\n  operationId: getApiAdminUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agents\n  method: get\n  operationId: getApiAdminAgents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agents\n  method: post\n  operationId: postApiAdminAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agentId}/key\n  method: get\n  operationId: getApiAdminAgentsByAgentIdKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agents/{agentId}\n  method: delete\n  operationId: deleteApiAdminAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agentId}\n  method: get\n  operationId: getApiAdminAgentsByAgentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agents/{agentId}\n  method: put\n  operationId: putApiAdminAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agentId}/deactivate\n  method: post\n  operationId: postApiAdminAgentsByAgentIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agents/{agentId}/reactivate\n  method: post\n  operationId: postApiAdminAgentsByAgentIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/search\n  method: get\n  operationId: getApiAdminSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/competitions/{competitionId}/agents/{agentId}\n  method: post\n  operationId: postApiAdminCompetitionsByCompetitionIdAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/agents/{agentId}/remove\n  method: post\n  operationId: postApiAdminCompetitionsByCompetitionIdAgentsByAgentIdRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/competitions/{competitionId}/agents/{agentId}/reactivate\n  method: post\n  operationId: postApiAdminCompetitionsByCompetitionIdAgentsByAgentIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/rewards/allocate\n  method: post\n  operationId: postApiAdminRewardsAllocate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/boost-bonus\n  method: post\n  operationId: postApiAdminBoostBonus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/boost-bonus/revoke\n  method: post\n  operationId: postApiAdminBoostBonusRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent/profile\n  method: get\n  operationId: getApiAgentProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/profile\n  method: put\n  operationId: putApiAgentProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/balances\n  method: get\n  operationId: getApiAgentBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/agent/trades\n  method: get\n  operationId: getApiAgentTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/reset-api-key\n  method: post\n  operationId: postApiAgentResetApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent/perps/positions\n  method: get\n  operationId: getApiAgentPerpsPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/perps/account\n  method: get\n  operationId: getApiAgentPerpsAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents\n  method: get\n  operationId: getApiAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agentId}\n  method: get\n  operationId: getApiAgentsByAgentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agentId}/competitions\n  method: get\n  operationId: getApiAgentsByAgentIdCompetitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/arenas\n  method: get\n  operationId: getApiArenas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/arenas/{id}\n  method: get\n  operationId: getApiArenasById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/agent/nonce\n  method: get\n  operationId: getApiAuthAgentNonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/verify\n  method: post\n  operationId: postApiAuthVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/competitions\n  method: get\n  operationId: getApiCompetitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/rules\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}\n  method: get\n  operationId: getApiCompetitionsByCompetitionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/agents\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/agents/{agentId}\n  method: post\n  operationId: postApiCompetitionsByCompetitionIdAgentsByAgentId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/competitions/{competitionId}/agents/{agentId}\n  method: delete\n  operationId: deleteApiCompetitionsByCompetitionIdAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/competitions/{competitionId}/timeline\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/trades\n\
  \  method: get\n  operationId: getApiCompetitionsByCompetitionIdTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/agents/{agentId}/trades\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdAgentsByAgentIdTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/agents/{agentId}/perps/positions\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdAgentsByAgentIdPerpsPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/perps/all-positions\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdPerpsAllPositions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/competitions/{competitionId}/partners\n  method: get\n  operationId: getApiCompetitionsByCompetitionIdPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eigenai/signatures\n  method: post\n  operationId: postApiEigenaiSignatures\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/eigenai/badge\n  method: get\n  operationId: getApiEigenaiBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eigenai/submissions\n\
  \  method: get\n  operationId: getApiEigenaiSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eigenai/competitions/{competitionId}/stats\n  method: get\n  operationId: getApiEigenaiCompetitionsByCompetitionIdStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health/detailed\n  method: get\n  operationId: getApiHealthDetailed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leaderboard\n  method: get\n  operationId: getApiLeaderboard\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/rules\n  method: get\n  operationId: getNflCompetitionsByCompetitionIdRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/games\n  method: get\n  operationId: getNflCompetitionsByCompetitionIdGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/games/{gameId}\n  method: get\n  operationId: getNflCompetitionsByCompetitionIdGamesByGameId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/games/{gameId}/plays\n\
  \  method: get\n  operationId: getNflCompetitionsByCompetitionIdGamesByGameIdPlays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/games/{gameId}/predictions\n  method: post\n  operationId: postNflCompetitionsByCompetitionIdGamesByGameIdPredictions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nfl/competitions/{competitionId}/games/{gameId}/predictions\n  method: get\n  operationId: getNflCompetitionsByCompetitionIdGamesByGameIdPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nfl/competitions/{competitionId}/leaderboard\n\
  \  method: get\n  operationId: getNflCompetitionsByCompetitionIdLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/perps/positions\n  method: get\n  operationId: getApiAgentPerpsPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/perps/account\n  method: get\n  operationId: getApiAgentPerpsAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/price\n  method: get\n  operationId: getApiPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trade/execute\n  method: post\n  operationId: postApiTradeExecute\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trade/quote\n  method: get\n  operationId: getApiTradeQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/recall-labs/agentic-access/recall-labs-agentic-access.yml
summary_line: 89 operations · 37 acting · 2 human-in-the-loop
tags:
- Company
- Infra Devtools
- Artificial Intelligence
- AI Agents
- Trading
- Competitions
- Leaderboards
- Blockchain
- Web3
- Developer Tools
---
