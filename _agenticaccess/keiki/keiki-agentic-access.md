---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 19
api_specs:
- filename: keiki-anthropic-compatibility-api-openapi.yml
  format: yaml
  label: Keiki Anthropic compatibility API
  slug: keiki-anthropic-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-anthropic-compatibility-api-openapi.yml
- filename: keiki-developer-api-openapi.yml
  format: yaml
  label: Keiki Developer API
  slug: keiki-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-developer-api-openapi.yml
- filename: keiki-messaging-api-openapi.yml
  format: yaml
  label: Keiki Messaging API
  slug: keiki-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-messaging-api-openapi.yml
- filename: keiki-openai-compatibility-api-openapi.yml
  format: yaml
  label: Keiki OpenAI compatibility API
  slug: keiki-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-openai-compatibility-api-openapi.yml
- filename: keiki-partner-deployments-api-openapi.yml
  format: yaml
  label: Keiki Partner deployments API
  slug: keiki-partner-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-partner-deployments-api-openapi.yml
- filename: keiki-skills-api-openapi.yml
  format: yaml
  label: Keiki Skills API
  slug: keiki-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-skills-api-openapi.yml
consequence_counts:
  physical: 18
  read: 19
  safety-critical: 2
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Keiki Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/developer/deployments/{external_ref}/mcp-senders
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/developer/slack-apps/{id}/install-links/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/agents/{agentId}/conversations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/agents/{agentId}/conversations/{conversationId}/memories
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/agents/{agentId}/notice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/developer/deployments/{external_ref}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/developer/deployments/{external_ref}/mcp-senders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/messaging/files
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/messaging/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/messaging/reactions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/slack-apps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/developer/slack-apps/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/developer/slack-apps/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/developer/slack-apps/{id}/teams/{team_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/developer/slack-apps/{id}/teams/{team_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/developer/slack-apps/{id}/teams/{team_id}/operators/{slack_user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/developer/slack-apps/{id}/teams/{team_id}/operators/{slack_user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/developer/trace-exporters/{id}/agents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/developer/trace-exporters/{id}/agents/{agent_id}
operation_count: 47
overview: 'Keiki exposes 47 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 8 write, 18 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Keiki
provider_slug: keiki
slug: keiki-agentic-access
source_filename: keiki-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/keiki-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 19\n    acting: 28\n  by_consequence:\n    read: 19\n    physical: 18\n    write: 8\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/developer/messaging/connections\n  method: get\n  operationId: listMessagingConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/messaging/connections/{connectionId}/destinations\n  method: get\n  operationId: listMessagingDestinations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/messaging/connections/{connectionId}/available-destinations\n  method: get\n  operationId: discoverMessagingDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/messaging/teams/{teamId}/channels\n  method: get\n  operationId: listMessagingTeamChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/messaging/conversations/{conversationId}/messages\n  method: get\n  operationId: listMessagingMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/messaging/messages\n  method: post\n  operationId:\
  \ sendMessagingMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/messaging/reactions\n  method: post\n  operationId: sendMessagingReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/messaging/background\n  method: post\n  operationId: setMessagingBackground\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/messaging/files\n  method: post\n  operationId: sendMessagingFile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/openai/models\n  method: get\n  operationId: listKeikiAgentModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openai/chat/completions\n  method: post\n  operationId: createKeikiChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/anthropic/v1/messages\n  method: post\n  operationId: createKeikiAnthropicMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/anthropic/v1/messages/count_tokens\n  method: post\n  operationId: countKeikiAnthropicMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/skills\n  method:\
  \ get\n  operationId: listDeveloperSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/skills\n  method: post\n  operationId: createDeveloperSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/skills/{id}\n  method: get\n  operationId: getDeveloperSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/skills/{id}\n  method: patch\n  operationId: updateDeveloperSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/skills/{id}\n  method: delete\n  operationId: deleteDeveloperSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/deployments\n  method: post\n  operationId: createDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps\n  method: get\n  operationId:\
  \ listDeveloperSlackApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/slack-apps\n  method: post\n  operationId: registerDeveloperSlackApp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}\n  method: get\n  operationId: getDeveloperSlackApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/slack-apps/{id}\n  method: patch\n  operationId: updateDeveloperSlackApp\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}\n  method: delete\n  operationId: deleteDeveloperSlackApp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/install-links/revoke\n  method: post\n  operationId: revokeDeveloperSlackInstallLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/teams\n  method: get\n  operationId: listDeveloperSlackAppTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/slack-apps/{id}/teams/{team_id}\n  method: put\n  operationId: bindDeveloperSlackAppTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/teams/{team_id}\n  method: delete\n  operationId: unbindDeveloperSlackAppTeam\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/teams/{team_id}/operators\n  method: get\n  operationId: listDeveloperSlackTeamOperators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/slack-apps/{id}/teams/{team_id}/operators/{slack_user_id}\n  method: put\n  operationId: addDeveloperSlackTeamOperator\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/teams/{team_id}/operators/{slack_user_id}\n  method: delete\n  operationId: removeDeveloperSlackTeamOperator\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/slack-apps/{id}/install-link\n  method: get\n  operationId: createDeveloperSlackInstallLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/trace-exporters\n  method: get\n  operationId: listDeveloperTraceExporters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/agents/{agentId}/channels\n  method: get\n  operationId: getDeveloperAgentChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/agents/{ref}/tools/manifest\n  method: get\n  operationId: getDeveloperAgentToolManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/agents/{agentId}/tools/{name}/invoke\n  method: post\n  operationId: invokeDeveloperAgentTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/agents/{agentId}/conversations\n\
  \  method: post\n  operationId: startDeveloperAgentConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/agents/{agentId}/conversations/{conversationId}/memories\n  method: get\n  operationId: getDeveloperConversationMemories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/agents/{agentId}/conversations/{conversationId}/memories\n  method: post\n  operationId: importDeveloperConversationMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/agents/{agentId}/notice\n  method: post\n  operationId: sendDeveloperAgentNotice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/trace-exporters/{id}/agents\n  method: post\n  operationId: attachDeveloperTraceExporterAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/trace-exporters/{id}/agents/{agent_id}\n  method: delete\n  operationId: detachDeveloperTraceExporterAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/deployments/{external_ref}\n  method: get\n  operationId: getDeployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/deployments/{external_ref}\n  method: delete\n  operationId: deleteDeployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/deployments/{external_ref}/mcp-senders\n  method: get\n  operationId: listDeploymentMcpSenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/deployments/{external_ref}/mcp-senders\n  method: put\n  operationId: setDeploymentMcpSender\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/deployments/{external_ref}/mcp-senders\n  method:\
  \ delete\n  operationId: deleteDeploymentMcpSender\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/keiki/agentic-access/keiki-agentic-access.yml
summary_line: 47 operations · 28 acting · 2 human-in-the-loop
tags:
- Messaging
- Agents
- Automation
- Payments
- iOS
---
