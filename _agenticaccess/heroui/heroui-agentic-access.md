---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 48
api_specs:
- filename: heroui-agents-api-openapi.yml
  format: yaml
  label: HeroUI Agents API
  slug: heroui-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-agents-api-openapi.yml
- filename: heroui-components-api-openapi.yml
  format: yaml
  label: HeroUI Components API
  slug: heroui-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-components-api-openapi.yml
- filename: heroui-connection-api-openapi.yml
  format: yaml
  label: HeroUI Connection API
  slug: heroui-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-connection-api-openapi.yml
- filename: heroui-conversations-api-openapi.yml
  format: yaml
  label: HeroUI Conversations API
  slug: heroui-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-conversations-api-openapi.yml
- filename: heroui-docs-api-openapi.yml
  format: yaml
  label: HeroUI Docs API
  slug: heroui-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-docs-api-openapi.yml
- filename: heroui-integration-api-openapi.yml
  format: yaml
  label: HeroUI Integration API
  slug: heroui-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-integration-api-openapi.yml
- filename: heroui-knowledge-api-openapi.yml
  format: yaml
  label: HeroUI Knowledge API
  slug: heroui-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-knowledge-api-openapi.yml
- filename: heroui-mcp-connections-api-openapi.yml
  format: yaml
  label: HeroUI MCP connections API
  slug: heroui-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-mcp-connections-api-openapi.yml
- filename: heroui-page-api-openapi.yml
  format: yaml
  label: HeroUI Page API
  slug: heroui-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-page-api-openapi.yml
- filename: heroui-runs-api-openapi.yml
  format: yaml
  label: HeroUI Runs API
  slug: heroui-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-runs-api-openapi.yml
- filename: heroui-search-api-openapi.yml
  format: yaml
  label: HeroUI Search API
  slug: heroui-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-search-api-openapi.yml
- filename: heroui-skills-api-openapi.yml
  format: yaml
  label: HeroUI Skills API
  slug: heroui-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-skills-api-openapi.yml
- filename: heroui-themes-api-openapi.yml
  format: yaml
  label: HeroUI Themes API
  slug: heroui-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-themes-api-openapi.yml
- filename: heroui-users-api-openapi.yml
  format: yaml
  label: HeroUI Users API
  slug: heroui-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-users-api-openapi.yml
- filename: heroui-webhooks-api-openapi.yml
  format: yaml
  label: HeroUI Webhooks API
  slug: heroui-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-webhooks-api-openapi.yml
- filename: heroui-workspaces-api-openapi.yml
  format: yaml
  label: HeroUI Workspaces API
  slug: heroui-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-workspaces-api-openapi.yml
- filename: heroui-health-api-openapi.yml
  format: yaml
  label: HeroUI Health API
  slug: heroui-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-health-api-openapi.yml
consequence_counts:
  physical: 1
  read: 48
  safety-critical: 1
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: HeroUI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /agents/{agentId}/skills/{skillId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /agents/{agentId}
operation_count: 83
overview: 'HeroUI exposes 83 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 33 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HeroUI
provider_slug: heroui
slug: heroui-agentic-access
source_filename: heroui-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/heroui-agents-openapi.yml, openapi/heroui-docs-agent-openapi.yml, openapi/heroui-native-mcp-data-openapi.yml,\n  openapi/heroui-pro-docs-agent-openapi.yml, openapi/heroui-react-mcp-data-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    acting: 35\n    connected: 48\n  by_consequence:\n    write: 33\n    read: 48\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agents/{agentId}/knowledge/folders/{folderId}\n  method: delete\n  operationId: deleteKnowledgeFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/folders/{folderId}\n  method: patch\n  operationId: updateKnowledgeFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/folders\n  method: get\n  operationId: listKnowledgeFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/folders\n  method: post\n  operationId: createKnowledgeFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/items/{itemId}\n  method: patch\n  operationId: updateKnowledgeSourceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources/files\n  method: post\n  operationId: uploadKnowledgeSourceFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources/{sourceId}\n  method: delete\n  operationId:\
  \ deleteKnowledgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources/{sourceId}\n  method: get\n  operationId: retrieveKnowledgeSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/sources/{sourceId}\n  method: patch\n  operationId: updateKnowledgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources/{sourceId}/sync\n\
  \  method: post\n  operationId: syncKnowledgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources/{sourceId}/preview\n  method: post\n  operationId: previewKnowledgeSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/sources/{sourceId}/items\n  method: get\n  operationId: listKnowledgeSourceItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/sources/{sourceId}/runs\n  method: get\n  operationId: listKnowledgeSourceRuns\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/sources/{sourceId}/rules/test\n  method: post\n  operationId: testKnowledgeSourceRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/sources\n  method: get\n  operationId: listKnowledgeSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/sources\n  method: post\n  operationId: createKnowledgeSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/items/{itemId}/retry\n  method: post\n  operationId: retryKnowledgeSourceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/items/{itemId}/content\n  method: get\n  operationId: retrieveKnowledgeSourceItemContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/runs/{runId}/cancel\n  method: post\n  operationId: cancelKnowledgeSourceRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/runs/{runId}/preview\n  method: get\n  operationId: retrieveKnowledgeSourcePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connection\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/usage\n  method: get\n  operationId: getWorkspaceUsage\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}\n  method: patch\n  operationId: updateAgent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/archive\n  method: post\n  operationId: archiveAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/restore\n  method: post\n  operationId: restoreAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/integration-keys\n  method: post\n  operationId: createIntegrationKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/mcp-servers\n  method: get\n  operationId: listMcpServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/mcp-servers\n  method: post\n  operationId: createMcpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /agents/{agentId}/skills\n  method: get\n  operationId: listAgentSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/skills/{skillId}\n  method: get\n  operationId: getAgentSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/skills/{skillId}\n  method: patch\n  operationId: updateAgentSkill\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agents/{agentId}/mcp-servers/discover\n  method: post\n  operationId: discoverMcpTools\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/mcp-servers/{serverId}\n  method: get\n  operationId: getMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/mcp-servers/{serverId}\n  method: patch\n  operationId: updateMcpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/mcp-servers/{serverId}\n  method: delete\n  operationId: deleteMcpServer\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/mcp-servers/{serverId}/refresh\n  method: post\n  operationId: refreshMcpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/webhook\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/webhook/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/webhook/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/webhook/deliveries/{deliveryId}\n  method: get\n  operationId: getWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/webhook/deliveries/{deliveryId}/retry\n  method: post\n  operationId: retryWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/uploads\n  method: post\n  operationId: createKnowledgeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/auth-tokens\n  method: post\n  operationId: createBrowserAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/uploads/{uploadId}\n  method: put\n  operationId: uploadKnowledgeBytes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/conversations/{id}\n  method: get\n  operationId: retrieveConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/conversations/{id}/messages\n  method: get\n  operationId: listConversationMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge\n  method: get\n  operationId: listKnowledgeDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/files\n  method: post\n  operationId: uploadKnowledgeFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/urls\n  method: post\n  operationId:\
  \ createKnowledgeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/{id}\n  method: delete\n  operationId: deleteKnowledgeDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/{id}\n  method: get\n  operationId: retrieveKnowledgeDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/{id}\n  method: patch\n  operationId: updateKnowledgeDocument\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/{id}/content\n  method: get\n  operationId: retrieveKnowledgeDocumentContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge/{id}/refresh\n  method: post\n  operationId: refreshKnowledgeDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge/{id}/schedule\n  method: patch\n  operationId:\
  \ updateKnowledgeDocumentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/runs/{id}\n  method: get\n  operationId: retrieveRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/users/{id}\n\
  \  method: get\n  operationId: retrieveUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getAgentApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page\n  method: get\n  operationId: getHeroUIDocPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchHeroUIDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/components\n  method: get\n  operationId: listComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/components/docs\n  method: post\n  operationId: getComponentDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs/{path}\n  method: get\n  operationId: getDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes/variables\n  method: get\n  operationId: getThemeVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getAgentApiHealth\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /page\n  method: get\n  operationId: getHeroUIProDocPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchHeroUIProDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/components\n  method: get\n  operationId: listComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/components/docs\n\
  \  method: post\n  operationId: getComponentDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/components/source\n  method: post\n  operationId: getComponentSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/components/styles\n  method: post\n  operationId: getComponentStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs/{path}\n  method: get\n  operationId: getDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes/variables\n  method: get\n  operationId: getThemeVariables\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/heroui/agentic-access/heroui-agentic-access.yml
summary_line: 83 operations · 35 acting · 1 human-in-the-loop
tags:
- Company
- UI Components
- React
- React Native
- Tailwind CSS
- Design Systems
- Open Source
- Generative UI
- AI Agents
---
