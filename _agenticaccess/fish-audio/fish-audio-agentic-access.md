---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 30
api_specs:
- filename: fish-audio-model-api-openapi.yml
  format: yaml
  label: Fish Audio Model API
  slug: fish-audio-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-model-api-openapi.yml
- filename: fish-audio-wallet-api-openapi.yml
  format: yaml
  label: Fish Audio Wallet API
  slug: fish-audio-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-wallet-api-openapi.yml
- filename: fish-audio-agent-sessions-api-openapi.yml
  format: yaml
  label: Fish Audio Agent Sessions API
  slug: fish-audio-agent-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agent-sessions-api-openapi.yml
- filename: fish-audio-agent-tests-api-openapi.yml
  format: yaml
  label: Fish Audio Agent Tests API
  slug: fish-audio-agent-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agent-tests-api-openapi.yml
- filename: fish-audio-agent-tools-api-openapi.yml
  format: yaml
  label: Fish Audio Agent Tools API
  slug: fish-audio-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agent-tools-api-openapi.yml
- filename: fish-audio-agents-api-openapi.yml
  format: yaml
  label: Fish Audio Agents API
  slug: fish-audio-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agents-api-openapi.yml
- filename: fish-audio-knowledge-sources-api-openapi.yml
  format: yaml
  label: Fish Audio Knowledge Sources API
  slug: fish-audio-knowledge-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-knowledge-sources-api-openapi.yml
- filename: fish-audio-openapi-v1-api-openapi.yml
  format: yaml
  label: Fish Audio OpenAPI v1 API
  slug: fish-audio-openapi-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-openapi-v1-api-openapi.yml
- filename: fish-audio-phone-calls-api-openapi.yml
  format: yaml
  label: Fish Audio Phone Calls API
  slug: fish-audio-phone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-phone-calls-api-openapi.yml
- filename: fish-audio-phone-numbers-api-openapi.yml
  format: yaml
  label: Fish Audio Phone Numbers API
  slug: fish-audio-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-phone-numbers-api-openapi.yml
- filename: fish-audio-agent-background-sounds-api-openapi.yml
  format: yaml
  label: Fish Audio Agent Background Sounds API
  slug: fish-audio-agent-background-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agent-background-sounds-api-openapi.yml
- filename: fish-audio-agent-llm-models-api-openapi.yml
  format: yaml
  label: Fish Audio Agent LLM Models API
  slug: fish-audio-agent-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-agent-llm-models-api-openapi.yml
- filename: fish-audio-audit-logs-api-openapi.yml
  format: yaml
  label: Fish Audio Audit Logs API
  slug: fish-audio-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-audit-logs-api-openapi.yml
- filename: fish-audio-auth-api-openapi.yml
  format: yaml
  label: Fish Audio Auth API
  slug: fish-audio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-auth-api-openapi.yml
- filename: fish-audio-integrations-api-openapi.yml
  format: yaml
  label: Fish Audio Integrations API
  slug: fish-audio-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-integrations-api-openapi.yml
- filename: fish-audio-knowledge-folders-api-openapi.yml
  format: yaml
  label: Fish Audio Knowledge Folders API
  slug: fish-audio-knowledge-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-knowledge-folders-api-openapi.yml
- filename: fish-audio-pronunciation-dictionaries-api-openapi.yml
  format: yaml
  label: Fish Audio Pronunciation Dictionaries API
  slug: fish-audio-pronunciation-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-pronunciation-dictionaries-api-openapi.yml
- filename: fish-audio-templates-api-openapi.yml
  format: yaml
  label: Fish Audio Templates API
  slug: fish-audio-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-templates-api-openapi.yml
- filename: fish-audio-open-api-api-openapi.yml
  format: yaml
  label: Fish Audio Open API
  slug: fish-audio-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-open-api-api-openapi.yml
- filename: fish-audio-asr-api-openapi.yml
  format: yaml
  label: Fish Audio ASR API
  slug: fish-audio-asr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-asr-api-openapi.yml
- filename: fish-audio-tts-api-openapi.yml
  format: yaml
  label: Fish Audio TTS API
  slug: fish-audio-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fish-audio/openapi/fish-audio-tts-api-openapi.yml
consequence_counts:
  physical: 1
  read: 30
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fish Audio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent/phone-numbers
operation_count: 63
overview: 'Fish Audio exposes 63 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 32 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fish Audio
provider_slug: fish-audio
slug: fish-audio-agentic-access
source_filename: fish-audio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fish-audio-agent-sessions-api-openapi.yml, openapi/fish-audio-agent-tests-api-openapi.yml,\n  openapi/fish-audio-agent-tools-api-openapi.yml, openapi/fish-audio-agents-api-openapi.yml,\n  openapi/fish-audio-asr-api-openapi.yml, openapi/fish-audio-knowledge-sources-api-openapi.yml,\n  openapi/fish-audio-model-api-openapi.yml, openapi/fish-audio-openapi-v1-api-openapi.yml, openapi/fish-audio-phone-calls-api-openapi.yml,\n  openapi/fish-audio-phone-numbers-api-openapi.yml, openapi/fish-audio-tts-api-openapi.yml,\n  openapi/fish-audio-wallet-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 30\n    acting: 33\n  by_consequence:\n    read:\
  \ 30\n    write: 32\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent/sessions\n  method: get\n  operationId: getV1AgentSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions\n  method: post\n  operationId: postV1AgentSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/sessions/{session_id}\n  method: get\n  operationId: getV1AgentSessionsBySessionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}/recording\n  method: get\n  operationId: getV1AgentSessionsBySessionIdRecording\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/sessions/{session_id}/end\n  method: post\n  operationId: postV1AgentSessionsBySessionIdEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/tests/{test_id}\n  method: put\n  operationId: putV1AgentAgentsByAgentIdTestsByTestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/tests/{test_id}\n  method: delete\n\
  \  operationId: deleteV1AgentAgentsByAgentIdTestsByTestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/tests/run\n  method: post\n  operationId: postV1AgentAgentsByAgentIdTestsRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/test-tools\n  method: get\n  operationId: getV1AgentAgentsByAgentIdTestTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}/test-batches\n\
  \  method: get\n  operationId: getV1AgentAgentsByAgentIdTestBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}/test-batches/{batch_id}\n  method: get\n  operationId: getV1AgentAgentsByAgentIdTestBatchesByBatchId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tests\n  method: get\n  operationId: getV1AgentTests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tests\n  method: post\n  operationId: postV1AgentTests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tests/{test_id}\n  method: get\n  operationId: getV1AgentTestsByTestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tests/{test_id}\n  method: patch\n  operationId: patchV1AgentTestsByTestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tests/{test_id}\n  method: delete\n  operationId: deleteV1AgentTestsByTestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/agent/test-runs\n  method: get\n  operationId: getV1AgentTestRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/test-runs/{run_id}\n  method: get\n  operationId: getV1AgentTestRunsByRunId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tools\n  method: get\n  operationId: getV1AgentTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tools\n  method: post\n  operationId: postV1AgentTools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tools/{tool_id}\n  method: get\n  operationId: getV1AgentToolsByToolId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/tools/{tool_id}\n  method: patch\n  operationId: patchV1AgentToolsByToolId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tools/{tool_id}\n  method: delete\n  operationId: deleteV1AgentToolsByToolId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/tools/{tool_id}/agents\n  method: get\n  operationId: getV1AgentToolsByToolIdAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents\n  method: get\n  operationId: getV1AgentAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents\n  method: post\n  operationId: postV1AgentAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}\n  method: get\n  operationId: getV1AgentAgentsByAgentId\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}\n  method: patch\n  operationId: patchV1AgentAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}\n  method: delete\n  operationId: deleteV1AgentAgentsByAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/widget\n  method: get\n  operationId: getV1AgentAgentsByAgentIdWidget\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}/config\n  method: get\n  operationId: getV1AgentAgentsByAgentIdConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}/config\n  method: patch\n  operationId: patchV1AgentAgentsByAgentIdConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/publish\n  method: post\n  operationId: postV1AgentAgentsByAgentIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/agents/{agent_id}/versions\n  method: get\n  operationId: getV1AgentAgentsByAgentIdVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/agents/{agent_id}/versions/{version_number}\n  method: get\n  operationId: getV1AgentAgentsByAgentIdVersionsByVersionNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/asr\n  method: post\n  operationId: speechToText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/agent/knowledge-sources\n  method: get\n  operationId: getV1AgentKnowledgeSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/knowledge-sources\n  method: post\n  operationId: postV1AgentKnowledgeSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/knowledge-sources/{source_id}\n  method: get\n  operationId: getV1AgentKnowledgeSourcesBySourceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/knowledge-sources/{source_id}\n  method: patch\n  operationId: patchV1AgentKnowledgeSourcesBySourceId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/knowledge-sources/{source_id}\n  method: delete\n  operationId: deleteV1AgentKnowledgeSourcesBySourceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/knowledge-sources/{source_id}/agents\n  method: get\n  operationId: getV1AgentKnowledgeSourcesBySourceIdAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model\n  method: get\n  operationId:\
  \ listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model\n  method: post\n  operationId: createModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /model/{id}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model/{id}\n  method: patch\n  operationId: updateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /model/{id}\n  method: delete\n  operationId: deleteModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/asr\n  method: post\n  operationId: postV1Asr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tts\n  method: post\n  operationId: postV1Tts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tts/stream/with-timestamp\n  method: post\n  operationId: postV1TtsStreamWithTimestamp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tts/live/with-timestamp\n  method: get\n  operationId: getV1TtsLiveWithTimestamp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voice-design\n  method: post\n  operationId: postV1VoiceDesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/agent/phone-calls\n  method: post\n  operationId: postV1AgentPhoneCalls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/available-phone-numbers\n  method: get\n  operationId: getV1AgentAvailablePhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/phone-numbers\n  method: get\n  operationId: getV1AgentPhoneNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/phone-numbers\n  method: post\n  operationId: postV1AgentPhoneNumbers\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/phone-numbers/{phone_number_id}\n  method: get\n  operationId: getV1AgentPhoneNumbersByPhoneNumberId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/phone-numbers/{phone_number_id}\n  method: patch\n  operationId: patchV1AgentPhoneNumbersByPhoneNumberId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/phone-numbers/{phone_number_id}\n\
  \  method: delete\n  operationId: deleteV1AgentPhoneNumbersByPhoneNumberId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tts\n  method: post\n  operationId: textToSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tts/stream/with-timestamp\n  method: post\n  operationId: textToSpeechStreamWithTimestamp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet/{user_id}/package\n  method: get\n  operationId: getUserPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet/{user_id}/api-credit\n  method: get\n  operationId: getApiCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fish-audio/agentic-access/fish-audio-agentic-access.yml
summary_line: 63 operations · 33 acting
tags:
- Voice
- Text-to-Speech
- Speech-to-Text
- Voice Cloning
- Audio
- Generative AI
- Multilingual
- Streaming
- SDK
- Open Source
---
