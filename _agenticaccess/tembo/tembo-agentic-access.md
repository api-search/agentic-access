---
acting_count: 75
action_class_counts:
  acting: 75
  connected: 77
api_specs:
- filename: tembo-agents-api-openapi.yml
  format: yaml
  label: Tembo Agents API
  slug: tembo-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-agents-api-openapi.yml
- filename: tembo-api-keys-api-openapi.yml
  format: yaml
  label: Tembo API Keys API
  slug: tembo-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-api-keys-api-openapi.yml
- filename: tembo-artifacts-api-openapi.yml
  format: yaml
  label: Tembo Artifacts API
  slug: tembo-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-artifacts-api-openapi.yml
- filename: tembo-authentication-api-openapi.yml
  format: yaml
  label: Tembo Authentication API
  slug: tembo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-authentication-api-openapi.yml
- filename: tembo-billing-api-openapi.yml
  format: yaml
  label: Tembo Billing API
  slug: tembo-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-billing-api-openapi.yml
- filename: tembo-insights-api-openapi.yml
  format: yaml
  label: Tembo Insights API
  slug: tembo-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-insights-api-openapi.yml
- filename: tembo-integrations-api-openapi.yml
  format: yaml
  label: Tembo Integrations API
  slug: tembo-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-integrations-api-openapi.yml
- filename: tembo-mcp-connections-api-openapi.yml
  format: yaml
  label: Tembo MCP Connections API
  slug: tembo-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-mcp-connections-api-openapi.yml
- filename: tembo-messages-api-openapi.yml
  format: yaml
  label: Tembo Messages API
  slug: tembo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-messages-api-openapi.yml
- filename: tembo-models-api-openapi.yml
  format: yaml
  label: Tembo Models API
  slug: tembo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-models-api-openapi.yml
- filename: tembo-oauth-api-openapi.yml
  format: yaml
  label: Tembo OAuth API
  slug: tembo-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-oauth-api-openapi.yml
- filename: tembo-organizations-api-openapi.yml
  format: yaml
  label: Tembo Organizations API
  slug: tembo-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-organizations-api-openapi.yml
- filename: tembo-projects-api-openapi.yml
  format: yaml
  label: Tembo Projects API
  slug: tembo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-projects-api-openapi.yml
- filename: tembo-pull-requests-api-openapi.yml
  format: yaml
  label: Tembo Pull requests API
  slug: tembo-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-pull-requests-api-openapi.yml
- filename: tembo-repositories-api-openapi.yml
  format: yaml
  label: Tembo Repositories API
  slug: tembo-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-repositories-api-openapi.yml
- filename: tembo-runtimes-api-openapi.yml
  format: yaml
  label: Tembo Runtimes API
  slug: tembo-runtimes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-runtimes-api-openapi.yml
- filename: tembo-sessions-api-openapi.yml
  format: yaml
  label: Tembo Sessions API
  slug: tembo-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-sessions-api-openapi.yml
- filename: tembo-skills-api-openapi.yml
  format: yaml
  label: Tembo Skills API
  slug: tembo-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-skills-api-openapi.yml
- filename: tembo-users-api-openapi.yml
  format: yaml
  label: Tembo Users API
  slug: tembo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembo/openapi/tembo-users-api-openapi.yml
consequence_counts:
  read: 77
  safety-critical: 3
  write: 72
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Tembo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/organizations/{organizationId}/subscriptions/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sessions/{sessionId}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/users/{userId}/subscriptions/reset
operation_count: 152
overview: 'Tembo exposes 152 API operations that an AI agent could call, of which 75 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 77 read, 72 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tembo
provider_slug: tembo
slug: tembo-agentic-access
source_filename: tembo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tembo-agents-api-openapi.yml, openapi/tembo-api-keys-api-openapi.yml, openapi/tembo-artifacts-api-openapi.yml,\n  openapi/tembo-authentication-api-openapi.yml, openapi/tembo-billing-api-openapi.yml, openapi/tembo-insights-api-openapi.yml,\n  openapi/tembo-integrations-api-openapi.yml, openapi/tembo-mcp-connections-api-openapi.yml,\n  openapi/tembo-messages-api-openapi.yml, openapi/tembo-models-api-openapi.yml, openapi/tembo-oauth-api-openapi.yml,\n  openapi/tembo-organizations-api-openapi.yml, openapi/tembo-projects-api-openapi.yml, openapi/tembo-pull-requests-api-openapi.yml,\n  openapi/tembo-repositories-api-openapi.yml, openapi/tembo-runtimes-api-openapi.yml, openapi/tembo-sessions-api-openapi.yml,\n  openapi/tembo-skills-api-openapi.yml, openapi/tembo-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for\
  \ exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 152\n  by_action_class:\n    connected: 77\n    acting: 75\n  by_consequence:\n    read: 77\n    write: 72\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/templates\n  method: get\n  operationId: listAgentTemplates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/templates/{templateName}\n  method: get\n  operationId: retrieveAgentTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}\n  method: get\n  operationId: retrieveAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}\n  method: patch\n  operationId: updateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}\n  method: delete\n  operationId: deleteAgent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/content-revisions\n  method: get\n  operationId: listAgentContentRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}/content-revisions/{version}\n  method: get\n  operationId: retrieveAgentContentRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}/content-revisions/{version}/restore\n  method: post\n  operationId: restoreAgentContentRevision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/schedules\n  method: get\n  operationId: listAgentSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}/schedules\n  method: post\n  operationId: createAgentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/schedules/{scheduleId}\n  method: get\n  operationId: retrieveAgentSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/agents/{agentId}/schedules/{scheduleId}\n  method: patch\n  operationId: updateAgentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/schedules/{scheduleId}\n  method: delete\n  operationId: deleteAgentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/triggers\n  method: get\n  operationId: listAgentTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/agents/{agentId}/triggers\n  method: post\n  operationId: createAgentTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/triggers/{triggerId}\n  method: get\n  operationId: retrieveAgentTrigger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}/triggers/{triggerId}\n  method: patch\n  operationId: updateAgentTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/agents/{agentId}/triggers/{triggerId}\n  method: delete\n  operationId: deleteAgentTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/runs\n  method: get\n  operationId: listAgentRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agentId}/runs\n  method: post\n  operationId: createAgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agentId}/runs/{runId}\n\
  \  method: get\n  operationId: retrieveAgentRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{apiKeyId}\n  method: get\n  operationId: retrieveApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys/{apiKeyId}\n\
  \  method: patch\n  operationId: updateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{apiKeyId}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/artifacts\n  method: get\n  operationId: listArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts\n  method: post\n  operationId: createArtifact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/artifacts/{artifactId}\n  method: get\n  operationId: retrieveArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts/{artifactId}\n  method: delete\n  operationId: deleteArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/context\n  method: get\n  operationId: retrieveMcpAuthContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing\n  method: get\n  operationId: retrieveBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/usage\n  method: get\n  operationId: listBillingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights\n  method: get\n  operationId: retrieveInsight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights\n  method: patch\n  operationId: updateInsight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/insights/members\n  method: get\n  operationId: listInsightMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/repositories\n  method: get\n  operationId: listInsightRepositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations\n  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations\n  method: post\n  operationId: createIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/sync\n  method: post\n  operationId: syncIntegrations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/sync/status\n  method: get\n  operationId: retrieveIntegrationSyncStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/providers\n  method: get\n  operationId: listIntegrationProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/triggers\n  method: get\n  operationId: listIntegrationTriggers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/providers/snyk/organizations\n  method: post\n  operationId: discoverSnykOrganizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}\n  method: get\n  operationId: retrieveIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/{integrationId}\n  method: patch\n  operationId: updateIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}\n  method: delete\n  operationId: deleteIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}/authorize\n  method: post\n  operationId: authorizeIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}/test\n  method: post\n  operationId: testIntegration\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}/sync\n  method: post\n  operationId: syncIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/{integrationId}/rate-limit\n  method: get\n  operationId: retrieveIntegrationRateLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/{integrationId}/sentry-environments\n  method: get\n  operationId: listIntegrationSentryEnvironments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/{integrationId}/slack-channels\n  method: get\n  operationId: listIntegrationSlackChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp-connections\n  method: get\n  operationId: listMcpConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp-connections\n  method: post\n  operationId: createMcpConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/mcp-connections/{mcpConnectionId}\n  method: get\n  operationId: retrieveMcpConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp-connections/{mcpConnectionId}\n  method: patch\n  operationId: updateMcpConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp-connections/{mcpConnectionId}\n  method: delete\n  operationId: deleteMcpConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/mcp-connections/{mcpConnectionId}/authorize\n  method: post\n  operationId: authorizeMcpConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp-connections/{mcpConnectionId}/test\n  method: post\n  operationId: testMcpConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/live\n  method: post\n  operationId: messageLiveTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/live\n  method: get\n  operationId: messageLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{messageId}\n  method: get\n  operationId: retrieveMessage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{messageId}\n  method: patch\n  operationId: updateMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{messageId}\n  method: delete\n  operationId: deleteMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelName}\n  method: patch\n  operationId: updateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/context\n  method: get\n  operationId: retrieveOAuthContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: post\n  operationId: createOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}\n\
  \  method: get\n  operationId: retrieveOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}\n  method: patch\n  operationId: updateOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}\n  method: delete\n  operationId: deleteOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/members\n \
  \ method: get\n  operationId: listOrganizationMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/members\n  method: post\n  operationId: createOrganizationMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/members/{memberId}\n  method: get\n  operationId: retrieveOrganizationMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/members/{memberId}\n  method: patch\n  operationId: updateOrganizationMember\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/members/{memberId}\n  method: delete\n  operationId: deleteOrganizationMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/secrets\n  method: get\n  operationId: listOrganizationSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/secrets\n  method: post\n  operationId: createOrganizationSecret\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/secrets/{secretId}\n  method: get\n  operationId: retrieveOrganizationSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/secrets/{secretId}\n  method: patch\n  operationId: updateOrganizationSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/secrets/{secretId}\n\
  \  method: delete\n  operationId: deleteOrganizationSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/settings\n  method: get\n  operationId: retrieveOrganizationSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/settings\n  method: patch\n  operationId: updateOrganizationSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/settings/validate-credentials\n\
  \  method: post\n  operationId: validateOrganizationCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/subscriptions\n  method: get\n  operationId: retrieveOrganizationSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/subscriptions/reset\n  method: post\n  operationId: resetOrganizationSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n    \
  \  human-in-the-loop: required\n    audit: required\n- path: /v1/projects/defaults\n  method: put\n  operationId: updateProjectDefaults\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}\n\
  \  method: get\n  operationId: retrieveProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/environment-variables\n  method: get\n  operationId: listProjectEnvironmentVariables\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/environment-variables\n  method: post\n  operationId: createProjectEnvironmentVariables\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/environment-variables/{key}\n  method: delete\n  operationId: deleteProjectEnvironmentVariable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/snapshots\n  method:\
  \ get\n  operationId: listProjectSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/snapshots/{snapshotId}\n  method: get\n  operationId: retrieveProjectSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/snapshots/{snapshotId}\n  method: patch\n  operationId: updateProjectSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/snapshots/{snapshotId}\n  method: delete\n  operationId: deleteProjectSnapshot\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/builds\n  method: get\n  operationId: listProjectBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/builds\n  method: post\n  operationId: createProjectBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (44 KB total) ---\n# Full source: https://artifacts.apis.io/tembo/agentic-access/tembo-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/tembo/agentic-access/tembo-agentic-access.yml
summary_line: 152 operations · 75 acting · 3 human-in-the-loop
tags:
- Company
- AI Agents
- Coding Agents
- Developer Tools
- Sandbox
- MCP
- Automation
---
