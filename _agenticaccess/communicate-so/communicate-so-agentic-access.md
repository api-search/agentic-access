---
acting_count: 183
action_class_counts:
  acting: 183
  connected: 87
api_specs:
- filename: communicate-so-account-credentials-api-openapi.yml
  format: yaml
  label: communicate-so Account credentials API
  slug: communicate-so-account-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-account-credentials-api-openapi.yml
- filename: communicate-so-account-preferences-api-openapi.yml
  format: yaml
  label: communicate-so Account preferences API
  slug: communicate-so-account-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-account-preferences-api-openapi.yml
- filename: communicate-so-agents-api-openapi.yml
  format: yaml
  label: communicate-so Agents API
  slug: communicate-so-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-agents-api-openapi.yml
- filename: communicate-so-authentication-api-openapi.yml
  format: yaml
  label: communicate-so Authentication API
  slug: communicate-so-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-authentication-api-openapi.yml
- filename: communicate-so-chat-api-openapi.yml
  format: yaml
  label: communicate-so Chat API
  slug: communicate-so-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-chat-api-openapi.yml
- filename: communicate-so-discovery-api-openapi.yml
  format: yaml
  label: communicate-so Discovery API
  slug: communicate-so-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-discovery-api-openapi.yml
- filename: communicate-so-grill-api-openapi.yml
  format: yaml
  label: communicate-so Grill API
  slug: communicate-so-grill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-grill-api-openapi.yml
- filename: communicate-so-inbox-api-openapi.yml
  format: yaml
  label: communicate-so Inbox API
  slug: communicate-so-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-inbox-api-openapi.yml
- filename: communicate-so-learnings-api-openapi.yml
  format: yaml
  label: communicate-so Learnings API
  slug: communicate-so-learnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-learnings-api-openapi.yml
- filename: communicate-so-notifications-api-openapi.yml
  format: yaml
  label: communicate-so Notifications API
  slug: communicate-so-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-notifications-api-openapi.yml
- filename: communicate-so-sources-api-openapi.yml
  format: yaml
  label: communicate-so Sources API
  slug: communicate-so-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-sources-api-openapi.yml
- filename: communicate-so-teams-api-openapi.yml
  format: yaml
  label: communicate-so Teams API
  slug: communicate-so-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-teams-api-openapi.yml
- filename: communicate-so-workspace-members-api-openapi.yml
  format: yaml
  label: communicate-so Workspace members API
  slug: communicate-so-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-workspace-members-api-openapi.yml
- filename: communicate-so-workspaces-api-openapi.yml
  format: yaml
  label: communicate-so Workspaces API
  slug: communicate-so-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/communicate-so/openapi/communicate-so-workspaces-api-openapi.yml
consequence_counts:
  physical: 23
  read: 87
  safety-critical: 7
  write: 153
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: communicate-so Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /account-credentials/{credentialId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{destinationWorkspaceId}/linked-agents/{grantId}/sources/{sourceId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/grants/{grantId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /workspaces/{workspaceId}/agents/{agentId}/sources/{sourceId}/refresh
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/support/widget-identity/rotate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /workspaces/{workspaceId}/api-keys/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /workspaces/{workspaceId}/api-keys/{keyId}/permanent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agents/{agentId}/chat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfers/{transferId}/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfers/{transferId}/decline
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{destinationWorkspaceId}/linked-conversations/{conversationId}/copilot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{destinationWorkspaceId}/linked-conversations/{conversationId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{destinationWorkspaceId}/linked-conversations/{conversationId}/messages/{messageId}/undo
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/chat
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/grill/rounds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/grill/rounds/{roundId}/questions/{questionId}/draft
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/grill/rounds/{roundId}/questions/{questionId}/regenerate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/grill/rounds/{roundId}/questions/{questionId}/skip
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/support/rules
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/agents/{agentId}/transfer/{transferId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/billing/change
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspaceId}/billing/payment-method
operation_count: 270
overview: 'communicate-so exposes 270 API operations that an AI agent could call, of which 183 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 87 read, 153 write, 23 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: communicate-so
provider_slug: communicate-so
slug: communicate-so-agentic-access
source_filename: communicate-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/communicate-so-account-credentials-api-openapi.yml, openapi/communicate-so-account-preferences-api-openapi.yml,\n  openapi/communicate-so-agents-api-openapi.yml, openapi/communicate-so-authentication-api-openapi.yml,\n  openapi/communicate-so-chat-api-openapi.yml, openapi/communicate-so-discovery-api-openapi.yml,\n  openapi/communicate-so-grill-api-openapi.yml, openapi/communicate-so-inbox-api-openapi.yml,\n  openapi/communicate-so-learnings-api-openapi.yml, openapi/communicate-so-notifications-api-openapi.yml,\n  openapi/communicate-so-sources-api-openapi.yml, openapi/communicate-so-teams-api-openapi.yml,\n  openapi/communicate-so-workspace-members-api-openapi.yml, openapi/communicate-so-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience\
  \ per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 270\n  by_action_class:\n    acting: 183\n    connected: 87\n  by_consequence:\n    write: 153\n    read: 87\n    safety-critical: 7\n    physical: 23\n  human_in_the_loop_required: 7\noperations:\n- path: /account-credentials/bootstrap\n  method: post\n  operationId: bootstrapAccountCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account-credentials\n  method: post\n  operationId: createAccountCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /account-credentials\n  method: get\n  operationId: listAccountCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-credentials/{credentialId}\n  method: patch\n  operationId: editAccountCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account-credentials/{credentialId}\n  method: delete\n  operationId: revokeAccountCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /account-credentials/{credentialId}/rotate\n  method: post\n  operationId: rotateAccountCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/preferences\n  method: get\n  operationId: getAccountPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/preferences\n  method: patch\n  operationId: updateAccountPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /workspaces/{workspaceId}/members/{memberId}/agents\n  method: get\n  operationId: readMemberAgentAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/members/{memberId}/agents\n  method: put\n  operationId: updateMemberAgentAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/analytics/agents/{agentId}\n  method: get\n  operationId: readAgentAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/summary\n\
  \  method: get\n  operationId: readAgentAnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/surface\n  method: get\n  operationId: readAgentAnalyticsSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/reports/{report}\n  method: get\n  operationId: readAgentAnalyticsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/classification/policy\n  method: get\n  operationId: readAgentClassificationPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/classification/policy\n  method: put\n  operationId: setClassificationPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/classification/jobs/{jobId}\n  method: get\n  operationId: readAgentClassificationJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/exports/{artifactId}\n  method: get\n  operationId: readAgentAnalyticsExport\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{requestingWorkspaceId}/agents/{agentId}/analytics/drilldown\n  method: get\n  operationId: readAgentAnalyticsDrilldown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/source-suggestions\n  method: get\n  operationId: readSourceSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/models\n  method: get\n  operationId: listAgentModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents\n  method: get\n  operationId: listWorkspaceAgents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/help-center/articles\n  method: get\n  operationId: listHelpArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/help-center/articles\n  method: post\n  operationId: createHelpArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/help-center/articles/{articleId}\n  method: patch\n  operationId: updateHelpArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/help-center/articles/{articleId}\n  method: delete\n  operationId: deleteHelpArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants\n  method: get\n  operationId: listAgentGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants\n  method: post\n  operationId: createAgentGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}\n  method: get\n  operationId: readAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}\n  method: put\n  operationId: updateAgent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/setup\n  method: get\n  operationId: readAgentSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/logo/fetch\n  method: post\n  operationId: fetchAgentLogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/voice/catalog\n  method: get\n  operationId: readVoiceCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/contacts\n  method: get\n  operationId: listAgentContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/chat\n  method: post\n  operationId: chatWithAgentPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/duplicate\n  method: post\n  operationId: duplicateAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/macros\n  method: get\n  operationId: listAgentMacros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/macros\n  method: post\n  operationId: createAgentMacro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/macros/{macroId}\n  method: patch\n  operationId: updateAgentMacro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/macros/{macroId}\n  method: delete\n  operationId: deleteAgentMacro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/macros/{macroId}/uses\n  method: post\n  operationId: recordAgentMacroUse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules\n\
  \  method: get\n  operationId: listAgentRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules\n  method: post\n  operationId: createAgentRule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/{ruleId}\n  method: patch\n  operationId: updateAgentRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/{ruleId}\n  method: delete\n  operationId: deleteAgentRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/order\n  method: put\n  operationId: reorderAgentRules\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/loop-guard\n  method: put\n  operationId:\
  \ setAgentRuleLoopGuard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/runs\n  method: get\n  operationId: listAgentRuleRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/rules/preview\n  method: post\n  operationId: previewAgentRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/settings\n  method: get\n  operationId: readAgentSupportSettings\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/settings\n  method: put\n  operationId: updateAgentSupportSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/signature\n  method: put\n  operationId: setAgentSupportSignature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/actions\n  method: get\n  operationId:\
  \ listActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/actions\n  method: post\n  operationId: createAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/actions/batch\n  method: post\n  operationId: createActionsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/actions/{actionId}\n\
  \  method: patch\n  operationId: updateAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/actions/{actionId}\n  method: delete\n  operationId: deleteAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations/calendly/oauth/start\n  method: post\n  operationId: startCalendlyAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations/calendly/oauth/complete\n  method: post\n  operationId: completeCalendlyAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations\n  method: post\n  operationId: createIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations\n\
  \  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations/{integrationId}\n  method: patch\n  operationId: updateIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations/{integrationId}\n  method: delete\n  operationId: deleteIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /workspaces/{workspaceId}/agents/{agentId}/integrations/{integrationId}/test\n  method: post\n  operationId: testIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/outbound-campaigns\n  method: get\n  operationId: listOutboundCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/outbound-campaigns\n  method: post\n  operationId: createOutboundCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/outbound-campaigns/{campaignId}/pause\n  method: post\n  operationId: pauseOutboundCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/outbound-campaigns/{campaignId}\n  method: delete\n  operationId: deleteOutboundCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/images/presign\n\
  \  method: post\n  operationId: presignInAppImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/images/confirm\n  method: post\n  operationId: confirmInAppImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app\n  method: post\n  operationId: createInAppCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app\n  method: get\n  operationId: listInAppCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/{nudgeId}\n  method: patch\n  operationId: updateInAppCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/{nudgeId}\n  method: get\n  operationId: getInAppCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/{nudgeId}\n  method: delete\n  operationId: deleteInAppCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/{nudgeId}/analytics\n  method: get\n  operationId: readInAppCampaignAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/in-app/{nudgeId}/duplicate\n  method: post\n  operationId: duplicateInAppCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/deletion/request\n  method: post\n  operationId: requestAgentDeletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/deletion/confirm\n  method: post\n  operationId: confirmAgentDeletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/deletion/cancel\n  method:\
  \ post\n  operationId: cancelAgentDeletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants/{grantId}/permission\n  method: patch\n  operationId: updateAgentGrantPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants/{grantId}/resend\n  method: post\n  operationId: resendAgentGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants/{grantId}/cancel\n  method: post\n  operationId: cancelAgentGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/grants/{grantId}/revoke\n  method: post\n  operationId: revokeAgentGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/transfer/preview\n\
  \  method: get\n  operationId: previewAgentTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/transfer\n  method: post\n  operationId: createAgentTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/transfer/{transferId}/cancel\n  method: post\n  operationId: cancelAgentTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/voice/sessions\n  method: post\n  operationId: startPlaygroundVoiceSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/widget-identity\n  method: get\n  operationId: readWidgetIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/widget-identity\n  method: put\n  operationId: updateWidgetIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/agents/{agentId}/support/widget-identity/rotate\n  method: post\n  operationId: rotateWidgetIdentitySecret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\n\n# --- truncated at 32 KB (92 KB total) ---\n# Full source: https://artifacts.apis.io/communicate-so/agentic-access/communicate-so-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/communicate-so/agentic-access/communicate-so-agentic-access.yml
summary_line: 270 operations · 183 acting · 7 human-in-the-loop
tags:
- Artificial Intelligence
- Customer Service
- Chatbots
- Software-as-a-Service
- Automation
---
