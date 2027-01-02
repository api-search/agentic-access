---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 21
api_specs:
- filename: zeronoise-ai-agents-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Agents API
  slug: zeronoise-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-agents-api-openapi.yml
- filename: zeronoise-ai-briefs-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Briefs API
  slug: zeronoise-ai-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-briefs-api-openapi.yml
- filename: zeronoise-ai-chats-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Chats API
  slug: zeronoise-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-chats-api-openapi.yml
- filename: zeronoise-ai-follows-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Follows API
  slug: zeronoise-ai-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-follows-api-openapi.yml
- filename: zeronoise-ai-identity-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Identity API
  slug: zeronoise-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-identity-api-openapi.yml
- filename: zeronoise-ai-operations-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Operations API
  slug: zeronoise-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-operations-api-openapi.yml
- filename: zeronoise-ai-sources-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Sources API
  slug: zeronoise-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-sources-api-openapi.yml
- filename: zeronoise-ai-usage-api-openapi.yml
  format: yaml
  label: ZeroNoise AI Usage API
  slug: zeronoise-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeronoise-ai/openapi/zeronoise-ai-usage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 21
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ZeroNoise AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /credentials/current
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chats/{chat_id}/messages
operation_count: 41
overview: 'ZeroNoise AI exposes 41 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 18 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ZeroNoise AI
provider_slug: zeronoise-ai
slug: zeronoise-ai-agentic-access
source_filename: zeronoise-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zeronoise-ai-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 21\n    acting: 20\n  by_consequence:\n    read: 21\n    safety-critical: 1\n    write: 18\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /me\n  method: get\n  operationId: getCurrentContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credentials/current\n  method: delete\n  operationId: revokeCurrentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /cli/token\n  method: post\n  operationId: exchangeCliLoginCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: get\n\
  \  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/configuration\n  method: get\n  operationId: getAgentConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/configuration\n  method: patch\n  operationId: updateAgentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-drafts\n  method: post\n  operationId: startAgentDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/finalize\n  method: post\n  operationId: finalizeAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/lifecycle\n  method: put\n  operationId: setAgentLifecycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/sources\n  method: get\n  operationId: listAgentSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/sources\n  method: post\n  operationId: addAgentSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/sources/{source_id}\n  method: get\n  operationId: getAgentSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/sources/{source_id}\n  method: delete\n  operationId: removeAgentSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/sources/{source_id}/status\n  method: put\n  operationId: setAgentSourceStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/source-discoveries\n  method: post\n  operationId: discoverAgentSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefs\n  method: get\n  operationId: listBriefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefs/{brief_id}\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefs/{brief_id}\n  method: delete\n  operationId: deleteBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefs/{brief_id}/regenerations\n  method: post\n\
  \  operationId: regenerateBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefs/{brief_id}/citations\n  method: get\n  operationId: listBriefCitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/brief-generations\n  method: post\n  operationId: generateAgentBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /follows\n  method: get\n  operationId: listFollows\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /follows/{agent_id}\n  method: put\n  operationId: followAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /follows/{agent_id}\n  method: delete\n  operationId: unfollowAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations\n  method: get\n  operationId: listOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /operations/{operation_id}\n  method: get\n  operationId: getOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/chats\n  method: get\n  operationId: listAgentChats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/chats\n  method: post\n  operationId: createAgentChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /chats/{chat_id}\n  method: get\n  operationId: getChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chat_id}/messages\n  method: get\n  operationId: listChatMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chat_id}/messages\n  method: post\n  operationId: sendChatMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chats/{chat_id}/proposals\n  method: get\n  operationId: listChatProposals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chat_id}/proposals/{proposal_id}\n  method: get\n  operationId: getChatProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chat_id}/proposals/{proposal_id}/decision\n  method: post\n  operationId: decideChatProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chats/{chat_id}/action-requests\n  method: get\n  operationId: listChatActionRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /chats/{chat_id}/action-requests/{request_id}\n  method: get\n  operationId: getChatActionRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chat_id}/action-requests/{request_id}/decision\n  method: post\n  operationId: decideChatActionRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zeronoise-ai/agentic-access/zeronoise-ai-agentic-access.yml
summary_line: 41 operations · 20 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Content Intelligence
- Automation
- Monitoring
- Platform
---
